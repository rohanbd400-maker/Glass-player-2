<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <uses-permission android:name="android.permission.READ_MEDIA_VIDEO" />
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"
        android:maxSdkVersion="32" />
    <uses-permission android:name="android.permission.INTERNET" />

    <application
        android:name=".NexaApp"
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher"
        android:supportsRtl="true"
        android:theme="@style/Theme.NexaPlayer">

        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:configChanges="orientation|screenSize|smallestScreenSize|screenLayout|keyboardHidden|uiMode"
            android:supportsPictureInPicture="true"
            android:launchMode="singleTask"
            android:theme="@style/Theme.NexaPlayer">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
            <intent-filter>
                <action android:name="android.intent.action.VIEW" />
                <category android:name="android.intent.category.DEFAULT" />
                <category android:name="android.intent.category.BROWSABLE" />
                <data android:scheme="content" android:mimeType="video/*" />
                <data android:scheme="file" android:mimeType="video/*" />
            </intent-filter>
        </activity>
    </application>
</manifest><resources>
    <string name="app_name">Nexa Player</string>
</resources><resources>
    <style name="Theme.NexaPlayer" parent="android:Theme.Material.NoActionBar">
        <item name="android:windowBackground">@android:color/black</item>
        <item name="android:statusBarColor">@android:color/transparent</item>
        <item name="android:navigationBarColor">@android:color/transparent</item>
        <item name="android:windowLightStatusBar">false</item>
        <item name="android:windowLayoutInDisplayCutoutMode">shortEdges</item>
    </style>
</resources><vector xmlns:android="http://schemas.android.com/apk/res/android"
    android:width="108dp" android:height="108dp"
    android:viewportWidth="108" android:viewportHeight="108">
    <path android:fillColor="#FFFFFF"
        android:pathData="M44,36 L76,54 L44,72 Z"/>
</vector><vector xmlns:android="http://schemas.android.com/apk/res/android"
    android:width="108dp" android:height="108dp"
    android:viewportWidth="108" android:viewportHeight="108">
    <path android:fillColor="#0A0A0A" android:pathData="M0,0h108v108h-108z"/>
</vector><?xml version="1.0" encoding="utf-8"?>
<adaptive-icon xmlns:android="http://schemas.android.com/apk/res/android">
    <background android:drawable="@drawable/ic_launcher_background"/>
    <foreground android:drawable="@drawable/ic_launcher_foreground"/>
</adaptive-icon>package com.nexa.player

import android.app.Application
import com.nexa.player.data.PlaybackHistory
import com.nexa.player.data.SettingsStore
import com.nexa.player.data.VideoRepository

class NexaApp : Application() {
    lateinit var settingsStore: SettingsStore
        private set
    lateinit var repository: VideoRepository
        private set
    lateinit var history: PlaybackHistory
        private set

    override fun onCreate() {
        super.onCreate()
        settingsStore = SettingsStore(this)
        repository = VideoRepository(this)
        history = PlaybackHistory(this)
    }
}package com.nexa.player.data

import android.net.Uri

data class Video(
    val id: Long,
    val uri: Uri,
    val title: String,
    val duration: Long,
    val size: Long,
    val dateAdded: Long,
    val folder: String,
    val displayName: String,
    val mimeType: String
)package com.nexa.player.data

import android.content.ContentUris
import android.content.Context
import android.net.Uri
import android.provider.MediaStore
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.withContext

class VideoRepository(private val context: Context) {

    suspend fun loadVideos(): List<Video> = withContext(Dispatchers.IO) {
        val result = mutableListOf<Video>()
        val projection = arrayOf(
            MediaStore.Video.Media._ID,
            MediaStore.Video.Media.DISPLAY_NAME,
            MediaStore.Video.Media.TITLE,
            MediaStore.Video.Media.DURATION,
            MediaStore.Video.Media.SIZE,
            MediaStore.Video.Media.DATE_ADDED,
            MediaStore.Video.Media.BUCKET_DISPLAY_NAME,
            MediaStore.Video.Media.MIME_TYPE
        )
        val collection = MediaStore.Video.Media.EXTERNAL_CONTENT_URI
        val sort = "${MediaStore.Video.Media.DATE_ADDED} DESC"
        context.contentResolver.query(collection, projection, null, null, sort)?.use { cursor ->
            val idIdx = cursor.getColumnIndexOrThrow(MediaStore.Video.Media._ID)
            val nameIdx = cursor.getColumnIndexOrThrow(MediaStore.Video.Media.DISPLAY_NAME)
            val titleIdx = cursor.getColumnIndexOrThrow(MediaStore.Video.Media.TITLE)
            val durIdx = cursor.getColumnIndexOrThrow(MediaStore.Video.Media.DURATION)
            val sizeIdx = cursor.getColumnIndexOrThrow(MediaStore.Video.Media.SIZE)
            val dateIdx = cursor.getColumnIndexOrThrow(MediaStore.Video.Media.DATE_ADDED)
            val bucketIdx = cursor.getColumnIndexOrThrow(MediaStore.Video.Media.BUCKET_DISPLAY_NAME)
            val mimeIdx = cursor.getColumnIndexOrThrow(MediaStore.Video.Media.MIME_TYPE)

            while (cursor.moveToNext()) {
                val id = cursor.getLong(idIdx)
                val uri = ContentUris.withAppendedId(collection, id)
                result.add(
                    Video(
                        id = id,
                        uri = uri,
                        title = cursor.getString(titleIdx) ?: "Unknown",
                        duration = cursor.getLong(durIdx),
                        size = cursor.getLong(sizeIdx),
                        dateAdded = cursor.getLong(dateIdx) * 1000L,
                        folder = cursor.getString(bucketIdx) ?: "Unknown",
                        displayName = cursor.getString(nameIdx) ?: "Unknown",
                        mimeType = cursor.getString(mimeIdx) ?: "video/*"
                    )
                )
            }
        }
        result
    }
}package com.nexa.player.data

import android.content.Context
import android.content.SharedPreferences
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import org.json.JSONArray
import org.json.JSONObject

data class HistoryEntry(
    val id: Long,
    val uri: String,
    val title: String,
    val position: Long,
    val duration: Long,
    val lastWatched: Long
)

class PlaybackHistory(context: Context) {
    private val prefs: SharedPreferences =
        context.getSharedPreferences("nexa_history", Context.MODE_PRIVATE)
    private val _entries = MutableStateFlow<List<HistoryEntry>>(emptyList())
    val entries: StateFlow<List<HistoryEntry>> = _entries

    init { load() }

    private fun load() {
        val raw = prefs.getString("entries", "[]") ?: "[]"
        val arr = JSONArray(raw)
        val list = mutableListOf<HistoryEntry>()
        for (i in 0 until arr.length()) {
            val o = arr.getJSONObject(i)
            list.add(
                HistoryEntry(
                    id = o.getLong("id"),
                    uri = o.getString("uri"),
                    title = o.getString("title"),
                    position = o.getLong("position"),
                    duration = o.getLong("duration"),
                    lastWatched = o.getLong("lastWatched")
                )
            )
        }
        _entries.value = list.sortedByDescending { it.lastWatched }
    }

    private fun save(list: List<HistoryEntry>) {
        val arr = JSONArray()
        list.forEach { e ->
            val o = JSONObject()
            o.put("id", e.id)
            o.put("uri", e.uri)
            o.put("title", e.title)
            o.put("position", e.position)
            o.put("duration", e.duration)
            o.put("lastWatched", e.lastWatched)
            arr.put(o)
        }
        prefs.edit().putString("entries", arr.toString()).apply()
        _entries.value = list.sortedByDescending { it.lastWatched }
    }

    fun record(id: Long, uri: String, title: String, position: Long, duration: Long) {
        val current = _entries.value.toMutableList()
        current.removeAll { it.id == id }
        current.add(
            HistoryEntry(id, uri, title, position, duration, System.currentTimeMillis())
        )
        if (current.size > 200) {
            save(current.sortedByDescending { it.lastWatched }.take(200))
        } else {
            save(current)
        }
    }

    fun getPosition(id: Long): Long =
        _entries.value.firstOrNull { it.id == id }?.position ?: 0L

    fun clear() = save(emptyList())

    fun remove(id: Long) = save(_entries.value.filterNot { it.id == id })
}package com.nexa.player.data

import android.content.Context
import androidx.datastore.preferences.core.booleanPreferencesKey
import androidx.datastore.preferences.core.edit
import androidx.datastore.preferences.core.floatPreferencesKey
import androidx.datastore.preferences.core.intPreferencesKey
import androidx.datastore.preferences.core.stringPreferencesKey
import androidx.datastore.preferences.preferencesDataStore
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.map

private val Context.dataStore by preferencesDataStore(name = "nexa_settings")

enum class UiStyle { NOTHING, GLASS }
enum class ThemeMode { LIGHT, DARK, SYSTEM }

class SettingsStore(private val context: Context) {
    private val KEY_STYLE = stringPreferencesKey("ui_style")
    private val KEY_THEME = stringPreferencesKey("theme_mode")
    private val KEY_GRID = booleanPreferencesKey("grid_view")
    private val KEY_SORT = stringPreferencesKey("sort_order")
    private val KEY_SPEED = floatPreferencesKey("default_speed")
    private val KEY_SEEK = intPreferencesKey("seek_interval")
    private val KEY_GESTURES = booleanPreferencesKey("gestures")
    private val KEY_REMEMBER = booleanPreferencesKey("remember_position")
    private val KEY_ROTATION = stringPreferencesKey("rotation_pref")

    val uiStyle: Flow<UiStyle> = context.dataStore.data.map {
        runCatching { UiStyle.valueOf(it[KEY_STYLE] ?: UiStyle.NOTHING.name) }
            .getOrDefault(UiStyle.NOTHING)
    }
    val themeMode: Flow<ThemeMode> = context.dataStore.data.map {
        runCatching { ThemeMode.valueOf(it[KEY_THEME] ?: ThemeMode.SYSTEM.name) }
            .getOrDefault(ThemeMode.SYSTEM)
    }
    val gridView: Flow<Boolean> = context.dataStore.data.map { it[KEY_GRID] ?: true }
    val sortOrder: Flow<String> = context.dataStore.data.map { it[KEY_SORT] ?: "date_desc" }
    val defaultSpeed: Flow<Float> = context.dataStore.data.map { it[KEY_SPEED] ?: 1.0f }
    val seekInterval: Flow<Int> = context.dataStore.data.map { it[KEY_SEEK] ?: 10 }
    val gesturesEnabled: Flow<Boolean> = context.dataStore.data.map { it[KEY_GESTURES] ?: true }
    val rememberPosition: Flow<Boolean> = context.dataStore.data.map { it[KEY_REMEMBER] ?: true }
    val rotationPreference: Flow<String> = context.dataStore.data.map { it[KEY_ROTATION] ?: "auto" }

    suspend fun setUiStyle(v: UiStyle) = context.dataStore.edit { it[KEY_STYLE] = v.name }
    suspend fun setThemeMode(v: ThemeMode) = context.dataStore.edit { it[KEY_THEME] = v.name }
    suspend fun setGridView(v: Boolean) = context.dataStore.edit { it[KEY_GRID] = v }
    suspend fun setSortOrder(v: String) = context.dataStore.edit { it[KEY_SORT] = v }
    suspend fun setDefaultSpeed(v: Float) = context.dataStore.edit { it[KEY_SPEED] = v }
    suspend fun setSeekInterval(v: Int) = context.dataStore.edit { it[KEY_SEEK] = v }
    suspend fun setGesturesEnabled(v: Boolean) = context.dataStore.edit { it[KEY_GESTURES] = v }
    suspend fun setRememberPosition(v: Boolean) = context.dataStore.edit { it[KEY_REMEMBER] = v }
    suspend fun setRotationPreference(v: String) = context.dataStore.edit { it[KEY_ROTATION] = v }
}package com.nexa.player.ui.theme

import androidx.compose.foundation.isSystemInDarkTheme
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Typography
import androidx.compose.material3.darkColorScheme
import androidx.compose.material3.lightColorScheme
import androidx.compose.runtime.Composable
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.text.TextStyle
import androidx.compose.ui.text.font.FontFamily
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.sp
import com.nexa.player.data.ThemeMode
import com.nexa.player.data.UiStyle

object NexaColors {
    val Black = Color(0xFF0A0A0A)
    val White = Color(0xFFFFFFFF)
    val SurfaceDark = Color(0xFF141414)
    val SurfaceLight = Color(0xFFF5F5F5)
    val AccentRed = Color(0xFFE53935)
    val TextDim = Color(0xFF8A8A8A)
    val GlassBorder = Color(0x22FFFFFF)
    val GlassFill = Color(0x18FFFFFF)
}

private val DarkScheme = darkColorScheme(
    primary = NexaColors.White,
    onPrimary = NexaColors.Black,
    background = NexaColors.Black,
    onBackground = NexaColors.White,
    surface = NexaColors.SurfaceDark,
    onSurface = NexaColors.White,
    surfaceVariant = Color(0xFF1C1C1C),
    onSurfaceVariant = NexaColors.TextDim
)

private val LightScheme = lightColorScheme(
    primary = NexaColors.Black,
    onPrimary = NexaColors.White,
    background = NexaColors.White,
    onBackground = NexaColors.Black,
    surface = NexaColors.SurfaceLight,
    onSurface = NexaColors.Black,
    surfaceVariant = Color(0xFFE8E8E8),
    onSurfaceVariant = Color(0xFF5A5A5A)
)

private val NexaTypography = Typography(
    titleLarge = TextStyle(
        fontFamily = FontFamily.Monospace,
        fontWeight = FontWeight.Medium,
        fontSize = 22.sp,
        letterSpacing = 2.sp
    ),
    titleMedium = TextStyle(
        fontFamily = FontFamily.Monospace,
        fontWeight = FontWeight.Medium,
        fontSize = 16.sp,
        letterSpacing = 1.sp
    ),
    bodyMedium = TextStyle(
        fontFamily = FontFamily.Default,
        fontSize = 14.sp
    ),
    labelSmall = TextStyle(
        fontFamily = FontFamily.Monospace,
        fontSize = 11.sp,
        letterSpacing = 1.sp
    )
)

@Composable
fun NexaTheme(
    themeMode: ThemeMode,
    uiStyle: UiStyle,
    content: @Composable () -> Unit
) {
    val dark = when (themeMode) {
        ThemeMode.LIGHT -> false
        ThemeMode.DARK -> true
        ThemeMode.SYSTEM -> isSystemInDarkTheme()
    }
    MaterialTheme(
        colorScheme = if (dark) DarkScheme else LightScheme,
        typography = NexaTypography,
        content = content
    )
}package com.nexa.player.ui

import android.app.Application
import androidx.lifecycle.AndroidViewModel
import androidx.lifecycle.viewModelScope
import com.nexa.player.NexaApp
import com.nexa.player.data.Video
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.launch

class AppViewModel(app: Application) : AndroidViewModel(app) {
    private val nexa: NexaApp = app as NexaApp
    private val _videos = MutableStateFlow<List<Video>>(emptyList())
    val videos: StateFlow<List<Video>> = _videos

    private val _loading = MutableStateFlow(false)
    val loading: StateFlow<Boolean> = _loading

    val settings = nexa.settingsStore
    val history = nexa.history

    fun refresh() {
        viewModelScope.launch {
            _loading.value = true
            _videos.value = nexa.repository.loadVideos()
            _loading.value = false
        }
    }
}package com.nexa.player.ui

import androidx.compose.animation.core.animateDpAsState
import androidx.compose.animation.core.spring
import androidx.compose.foundation.background
import androidx.compose.foundation.border
import androidx.compose.foundation.gestures.detectHorizontalDragGestures
import androidx.compose.foundation.gestures.detectTapGestures
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.outlined.*
import androidx.compose.material3.Icon
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Text
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.draw.shadow
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.graphics.vector.ImageVector
import androidx.compose.ui.input.pointer.pointerInput
import androidx.compose.ui.platform.LocalDensity
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import com.nexa.player.data.UiStyle
import com.nexa.player.ui.theme.NexaColors
import kotlin.math.roundToInt

enum class NavTab(val label: String, val icon: ImageVector) {
    HOME("Home", Icons.Outlined.Home),
    FOLDERS("Folders", Icons.Outlined.Folder),
    HISTORY("History", Icons.Outlined.History),
    SETTINGS("Settings", Icons.Outlined.Settings)
}

@Composable
fun GlassNavigationBar(
    selected: NavTab,
    onSelect: (NavTab) -> Unit,
    uiStyle: UiStyle,
    modifier: Modifier = Modifier
) {
    val tabs = NavTab.values()
    val glass = uiStyle == UiStyle.GLASS

    BoxWithConstraints(
        modifier = modifier
            .padding(horizontal = 16.dp, vertical = 10.dp)
            .fillMaxWidth()
            .height(66.dp)
            .shadow(if (glass) 12.dp else 4.dp, RoundedCornerShape(33.dp), clip = false)
            .clip(RoundedCornerShape(33.dp))
            .background(
                if (glass) Color(0xCC1A1A1A)
                else MaterialTheme.colorScheme.surface
            )
            .then(
                if (glass) Modifier.border(1.dp, NexaColors.GlassBorder, RoundedCornerShape(33.dp))
                else Modifier.border(1.dp, MaterialTheme.colorScheme.surfaceVariant, RoundedCornerShape(33.dp))
            )
    ) {
        val widthPx = with(LocalDensity.current) { maxWidth.toPx() }
        val tabWidthDp = maxWidth / tabs.size
        val indicatorOffset by animateDpAsState(
            targetValue = tabWidthDp * selected.ordinal,
            animationSpec = spring(dampingRatio = 0.75f, stiffness = 500f),
            label = "indicator"
        )

        // Sliding indicator
        Box(
            modifier = Modifier
                .offset(x = indicatorOffset)
                .padding(6.dp)
                .width(tabWidthDp - 12.dp)
                .fillMaxHeight()
                .clip(RoundedCornerShape(27.dp))
                .background(
                    if (glass) Color(0x33FFFFFF)
                    else MaterialTheme.colorScheme.primary.copy(alpha = 0.08f)
                )
        )

        Row(
            modifier = Modifier
                .fillMaxSize()
                .pointerInput(Unit) {
                    detectHorizontalDragGestures { _, _ -> }
                }
                .pointerInput(Unit) {
                    detectTapGestures { offset ->
                        val idx = ((offset.x / widthPx) * tabs.size)
                            .toInt().coerceIn(0, tabs.size - 1)
                        onSelect(tabs[idx])
                    }
                },
            verticalAlignment = Alignment.CenterVertically
        ) {
            tabs.forEach { tab ->
                val active = tab == selected
                Column(
                    modifier = Modifier
                        .weight(1f)
                        .fillMaxHeight(),
                    horizontalAlignment = Alignment.CenterHorizontally,
                    verticalArrangement = Arrangement.Center
                ) {
                    Icon(
                        imageVector = tab.icon,
                        contentDescription = tab.label,
                        tint = if (active) MaterialTheme.colorScheme.onSurface
                        else MaterialTheme.colorScheme.onSurfaceVariant,
                        modifier = Modifier.size(22.dp)
                    )
                    Spacer(Modifier.height(2.dp))
                    Text(
                        text = tab.label,
                        fontSize = 10.sp,
                        color = if (active) MaterialTheme.colorScheme.onSurface
                        else MaterialTheme.colorScheme.onSurfaceVariant,
                        style = MaterialTheme.typography.labelSmall
                    )
                }
            }
        }
    }
}package com.nexa.player.ui

import androidx.compose.foundation.background
import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.grid.GridCells
import androidx.compose.foundation.lazy.grid.LazyVerticalGrid
import androidx.compose.foundation.lazy.grid.items
import androidx.compose.foundation.lazy.items
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.outlined.GridView
import androidx.compose.material.icons.outlined.Refresh
import androidx.compose.material.icons.outlined.Search
import androidx.compose.material.icons.outlined.ViewList
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.layout.ContentScale
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.style.TextOverflow
import androidx.compose.ui.unit.dp
import coil.compose.AsyncImage
import com.nexa.player.data.UiStyle
import com.nexa.player.data.Video
import com.nexa.player.ui.theme.NexaColors

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun HomeScreen(
    videos: List<Video>,
    gridView: Boolean,
    uiStyle: UiStyle,
    history: Map<Long, Long>,
    onVideoClick: (Video) -> Unit,
    onToggleView: () -> Unit,
    onRefresh: () -> Unit
) {
    var query by remember { mutableStateOf("") }
    var searchActive by remember { mutableStateOf(false) }

    val filtered = remember(videos, query) {
        if (query.isBlank()) videos
        else videos.filter { it.title.contains(query, ignoreCase = true) }
    }

    Column(modifier = Modifier.fillMaxSize().background(MaterialTheme.colorScheme.background)) {
        // Header
        Row(
            modifier = Modifier
                .fillMaxWidth()
                .padding(horizontal = 20.dp, vertical = 16.dp),
            verticalAlignment = Alignment.CenterVertically
        ) {
            if (searchActive) {
                OutlinedTextField(
                    value = query,
                    onValueChange = { query = it },
                    placeholder = { Text("Search videos", style = MaterialTheme.typography.bodyMedium) },
                    singleLine = true,
                    modifier = Modifier.weight(1f),
                    colors = OutlinedTextFieldDefaults.colors(
                        focusedBorderColor = MaterialTheme.colorScheme.primary,
                        unfocusedBorderColor = MaterialTheme.colorScheme.surfaceVariant
                    )
                )
                IconButton(onClick = { searchActive = false; query = "" }) {
                    Icon(Icons.Outlined.Search, contentDescription = "Close search")
                }
            } else {
                Column(modifier = Modifier.weight(1f)) {
                    Text(
                        text = "NEXA",
                        style = MaterialTheme.typography.titleLarge,
                        color = MaterialTheme.colorScheme.onBackground,
                        fontWeight = FontWeight.Bold
                    )
                    Text(
                        text = "${videos.size} videos",
                        style = MaterialTheme.typography.labelSmall,
                        color = MaterialTheme.colorScheme.onSurfaceVariant
                    )
                }
                IconButton(onClick = { searchActive = true }) {
                    Icon(Icons.Outlined.Search, contentDescription = "Search",
                        tint = MaterialTheme.colorScheme.onBackground)
                }
                IconButton(onClick = onToggleView) {
                    Icon(
                        if (gridView) Icons.Outlined.ViewList else Icons.Outlined.GridView,
                        contentDescription = "Toggle view",
                        tint = MaterialTheme.colorScheme.onBackground
                    )
                }
                IconButton(onClick = onRefresh) {
                    Icon(Icons.Outlined.Refresh, contentDescription = "Refresh",
                        tint = MaterialTheme.colorScheme.onBackground)
                }
            }
        }

        if (filtered.isEmpty()) {
            Box(Modifier.fillMaxSize(), contentAlignment = Alignment.Center) {
                Text(
                    "No videos found",
                    style = MaterialTheme.typography.bodyMedium,
                    color = MaterialTheme.colorScheme.onSurfaceVariant
                )
            }
        } else if (gridView) {
            LazyVerticalGrid(
                columns = GridCells.Fixed(2),
                contentPadding = PaddingValues(horizontal = 16.dp, bottom = 100.dp),
                horizontalArrangement = Arrangement.spacedBy(12.dp),
                verticalArrangement = Arrangement.spacedBy(12.dp),
                modifier = Modifier.fillMaxSize()
            ) {
                items(filtered, key = { it.id }) { video ->
                    VideoGridCard(video, history[video.id], onVideoClick)
                }
            }
        } else {
            LazyColumn(
                contentPadding = PaddingValues(horizontal = 16.dp, bottom = 100.dp),
                verticalArrangement = Arrangement.spacedBy(10.dp),
                modifier = Modifier.fillMaxSize()
            ) {
                items(filtered, key = { it.id }) { video ->
                    VideoListCard(video, history[video.id], onVideoClick)
                }
            }
        }
    }
}

@Composable
private fun VideoGridCard(video: Video, progress: Long?, onClick: (Video) -> Unit) {
    Column(
        modifier = Modifier
            .clip(RoundedCornerShape(14.dp))
            .background(MaterialTheme.colorScheme.surface)
            .clickable { onClick(video) }
    ) {
        Box {
            AsyncImage(
                model = video.uri,
                contentDescription = video.title,
                contentScale = ContentScale.Crop,
                modifier = Modifier
                    .fillMaxWidth()
                    .aspectRatio(16f / 9
