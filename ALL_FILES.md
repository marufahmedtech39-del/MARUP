# MARUF AI — all files (copy by path)
-e 
## `README.md`
```
# MARUF AI (com.maruf.ai)

1. Open in Android Studio (Ladybug+), let it sync (creates the Gradle wrapper).
2. Firebase Console: create project, add Android app `com.maruf.ai`, enable **Firebase AI Logic** (Gemini Developer API), enable **App Check** (Play Integrity). Put `google-services.json` in `app/`.
3. Debug builds: run once, copy the App Check debug token from Logcat, register it in Firebase Console > App Check > Apps > Manage debug tokens.
4. Run: `./gradlew testDebugUnitTest assembleDebug` — APK: `app/build/outputs/apk/debug/`.
```
-e 
## `app/build.gradle.kts`
```
plugins {
    alias(libs.plugins.android.application)
    alias(libs.plugins.kotlin.android)
    alias(libs.plugins.kotlin.compose)
    alias(libs.plugins.ksp)
    alias(libs.plugins.hilt)
    alias(libs.plugins.google.services)
}

android {
    namespace = "com.maruf.ai"
    compileSdk = 35

    defaultConfig {
        applicationId = "com.maruf.ai"
        minSdk = 26
        targetSdk = 35
        versionCode = 1
        versionName = "1.0.0"
        testInstrumentationRunner = "androidx.test.runner.AndroidJUnitRunner"
    }

    androidResources { localeFilters += listOf("bn", "en") }

    buildTypes {
        release {
            isMinifyEnabled = true
            isShrinkResources = true
            proguardFiles(getDefaultProguardFile("proguard-android-optimize.txt"), "proguard-rules.pro")
        }
    }
    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
    }
    kotlinOptions { jvmTarget = "17" }
    buildFeatures { compose = true; buildConfig = true }
    packaging { resources.excludes += "/META-INF/{AL2.0,LGPL2.1}" }
}

ksp { arg("room.schemaLocation", "$projectDir/schemas") }

dependencies {
    implementation(libs.androidx.core.ktx)
    implementation(libs.androidx.appcompat)
    implementation(libs.material)
    implementation(libs.androidx.activity.compose)
    implementation(libs.androidx.lifecycle.runtime.compose)
    implementation(libs.androidx.lifecycle.viewmodel.compose)
    implementation(libs.androidx.navigation.compose)
    implementation(platform(libs.compose.bom))
    implementation(libs.compose.ui)
    implementation(libs.compose.ui.tooling.preview)
    implementation(libs.compose.material3)
    implementation(libs.compose.icons.extended)
    debugImplementation(libs.compose.ui.tooling)

    implementation(libs.hilt.android)
    ksp(libs.hilt.compiler)
    implementation(libs.hilt.navigation.compose)
    implementation(libs.hilt.work)
    ksp(libs.hilt.ext.compiler)

    implementation(libs.room.runtime)
    implementation(libs.room.ktx)
    ksp(libs.room.compiler)

    implementation(libs.camerax.core)
    implementation(libs.camerax.camera2)
    implementation(libs.camerax.lifecycle)
    implementation(libs.camerax.view)

    implementation(libs.work.runtime)
    implementation(libs.coroutines.android)

    implementation(platform(libs.firebase.bom))
    implementation(libs.firebase.ai)
    implementation(libs.firebase.appcheck.playintegrity)
    debugImplementation(libs.firebase.appcheck.debug)

    testImplementation(libs.junit)
    testImplementation(libs.coroutines.test)
}
```
-e 
## `app/proguard-rules.pro`
```
-keep class com.google.firebase.ai.** { *; }
-keepattributes *Annotation*, Signature
```
-e 
## `app/src/debug/java/com/maruf/ai/ai/AppCheckInstaller.kt`
```
package com.maruf.ai.ai

import com.google.firebase.Firebase
import com.google.firebase.appcheck.appCheck
import com.google.firebase.appcheck.debug.DebugAppCheckProviderFactory

object AppCheckInstaller {
    fun install() {
        Firebase.appCheck.installAppCheckProviderFactory(DebugAppCheckProviderFactory.getInstance())
    }
}
```
-e 
## `app/src/main/AndroidManifest.xml`
```
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">

    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.CAMERA" />
    <uses-permission android:name="android.permission.RECORD_AUDIO" />
    <uses-permission android:name="android.permission.MODIFY_AUDIO_SETTINGS" />
    <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE_MEDIA_PROJECTION" />
    <uses-feature android:name="android.hardware.camera" android:required="false" />

    <application
        android:name=".MarufApp"
        android:allowBackup="false"
        android:icon="@android:drawable/sym_def_app_icon"
        android:label="@string/app_name"
        android:localeConfig="@xml/locales_config"
        android:supportsRtl="true"
        android:theme="@style/Theme.MarufAI">

        <activity
            android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <service
            android:name=".projection.ScreenCaptureService"
            android:exported="false"
            android:foregroundServiceType="mediaProjection" />

        <!-- Persist per-app language on Android < 13 -->
        <service
            android:name="androidx.appcompat.app.AppLocalesMetadataHolderService"
            android:enabled="false"
            android:exported="false">
            <meta-data android:name="autoStoreLocales" android:value="true" />
        </service>

        <!-- Hilt provides WorkManager configuration -->
        <provider
            android:name="androidx.startup.InitializationProvider"
            android:authorities="${applicationId}.androidx-startup"
            android:exported="false"
            tools:node="merge">
            <meta-data
                android:name="androidx.work.WorkManagerInitializer"
                android:value="androidx.startup"
                tools:node="remove" />
        </provider>
    </application>
</manifest>
```
-e 
## `app/src/main/java/com/maruf/ai/MainActivity.kt`
```
package com.maruf.ai

import android.os.Bundle
import androidx.activity.compose.setContent
import androidx.activity.enableEdgeToEdge
import androidx.appcompat.app.AppCompatActivity
import com.maruf.ai.ui.MarufNav
import com.maruf.ai.ui.theme.MarufTheme
import dagger.hilt.android.AndroidEntryPoint

@AndroidEntryPoint
class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent { MarufTheme { MarufNav() } }
    }
}
```
-e 
## `app/src/main/java/com/maruf/ai/MarufApp.kt`
```
package com.maruf.ai

import android.app.Application
import androidx.appcompat.app.AppCompatDelegate
import androidx.core.os.LocaleListCompat
import androidx.hilt.work.HiltWorkerFactory
import androidx.work.Configuration
import androidx.work.ExistingPeriodicWorkPolicy
import androidx.work.PeriodicWorkRequestBuilder
import androidx.work.WorkManager
import com.maruf.ai.ai.AppCheckInstaller
import com.maruf.ai.worker.CleanupWorker
import dagger.hilt.android.HiltAndroidApp
import java.util.concurrent.TimeUnit
import javax.inject.Inject

@HiltAndroidApp
class MarufApp : Application(), Configuration.Provider {

    @Inject lateinit var workerFactory: HiltWorkerFactory

    override val workManagerConfiguration: Configuration
        get() = Configuration.Builder().setWorkerFactory(workerFactory).build()

    override fun onCreate() {
        super.onCreate()
        AppCheckInstaller.install()

        // Bengali is the default language until the user picks another.
        if (AppCompatDelegate.getApplicationLocales().isEmpty) {
            AppCompatDelegate.setApplicationLocales(LocaleListCompat.forLanguageTags("bn"))
        }

        WorkManager.getInstance(this).enqueueUniquePeriodicWork(
            "chat-cleanup",
            ExistingPeriodicWorkPolicy.KEEP,
            PeriodicWorkRequestBuilder<CleanupWorker>(1, TimeUnit.DAYS).build()
        )
    }
}
```
-e 
## `app/src/main/java/com/maruf/ai/ai/GeminiService.kt`
```
package com.maruf.ai.ai

import android.annotation.SuppressLint
import android.graphics.Bitmap
import com.google.firebase.Firebase
import com.google.firebase.ai.LiveSession
import com.google.firebase.ai.ai
import com.google.firebase.ai.type.GenerativeBackend
import com.google.firebase.ai.type.PublicPreviewAPI
import com.google.firebase.ai.type.ResponseModality
import com.google.firebase.ai.type.content
import com.google.firebase.ai.type.liveGenerationConfig
import com.maruf.ai.data.ChatMessageEntity
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.flow
import javax.inject.Inject
import javax.inject.Singleton

@OptIn(PublicPreviewAPI::class)
@Singleton
class GeminiService @Inject constructor() {

    private val ai by lazy { Firebase.ai(backend = GenerativeBackend.googleAI()) }

    private val model by lazy {
        ai.generativeModel(
            modelName = TEXT_MODEL,
            systemInstruction = content { text(SYSTEM_PROMPT) }
        )
    }

    private val liveModel by lazy {
        ai.liveModel(
            modelName = LIVE_MODEL,
            generationConfig = liveGenerationConfig { responseModality = ResponseModality.AUDIO },
            systemInstruction = content { text(SYSTEM_PROMPT) }
        )
    }

    private var liveSession: LiveSession? = null

    /** Streams text chunks. [history] must NOT include the new prompt. */
    fun stream(history: List<ChatMessageEntity>, prompt: String, image: Bitmap?): Flow<String> = flow {
        val chat = model.startChat(history.map { m -> content(m.role) { text(m.text) } })
        val input = content("user") {
            image?.let { image(it) }
            text(prompt)
        }
        chat.sendMessageStream(input).collect { chunk -> chunk.text?.let { emit(it) } }
    }

    /** Caller must hold RECORD_AUDIO permission. */
    @SuppressLint("MissingPermission")
    suspend fun startLive() {
        stopLive()
        val session = liveModel.connect()
        liveSession = session
        session.startAudioConversation()
    }

    suspend fun stopLive() {
        liveSession?.let {
            runCatching { it.stopAudioConversation() }
            runCatching { it.close() }
        }
        liveSession = null
    }

    companion object {
        const val TEXT_MODEL = "gemini-2.5-flash"
        const val LIVE_MODEL = "gemini-2.0-flash-live-preview-04-09"
        const val SYSTEM_PROMPT =
            "You are MARUF AI, a friendly assistant. Reply in the language the user writes in; " +
                "default to Bengali (বাংলা). Be concise and helpful."
    }
}
```
-e 
## `app/src/main/java/com/maruf/ai/data/AppDatabase.kt`
```
package com.maruf.ai.data

import androidx.room.Database
import androidx.room.RoomDatabase

@Database(entities = [ChatMessageEntity::class], version = 1, exportSchema = true)
abstract class AppDatabase : RoomDatabase() {
    abstract fun chatDao(): ChatDao
}
```
-e 
## `app/src/main/java/com/maruf/ai/data/ChatDao.kt`
```
package com.maruf.ai.data

import androidx.room.Dao
import androidx.room.Insert
import androidx.room.Query
import kotlinx.coroutines.flow.Flow

@Dao
interface ChatDao {
    @Query("SELECT * FROM messages ORDER BY createdAt ASC, id ASC")
    fun observeAll(): Flow<List<ChatMessageEntity>>

    @Query("SELECT * FROM messages ORDER BY createdAt ASC, id ASC")
    suspend fun getAll(): List<ChatMessageEntity>

    @Insert
    suspend fun insert(message: ChatMessageEntity): Long

    @Query("DELETE FROM messages")
    suspend fun clear()

    @Query("DELETE FROM messages WHERE createdAt < :before")
    suspend fun deleteOlderThan(before: Long)
}
```
-e 
## `app/src/main/java/com/maruf/ai/data/ChatMessageEntity.kt`
```
package com.maruf.ai.data

import androidx.room.Entity
import androidx.room.PrimaryKey

enum class Role(val wire: String) {
    USER("user"), MODEL("model");

    companion object {
        fun fromWire(value: String): Role = entries.firstOrNull { it.wire == value } ?: USER
    }
}

@Entity(tableName = "messages")
data class ChatMessageEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val role: String,
    val text: String,
    val hasImage: Boolean = false,
    val createdAt: Long = System.currentTimeMillis()
)
```
-e 
## `app/src/main/java/com/maruf/ai/data/ChatRepository.kt`
```
package com.maruf.ai.data

import kotlinx.coroutines.flow.Flow
import javax.inject.Inject
import javax.inject.Singleton

@Singleton
class ChatRepository @Inject constructor(private val dao: ChatDao) {
    val messages: Flow<List<ChatMessageEntity>> = dao.observeAll()

    suspend fun history(): List<ChatMessageEntity> = dao.getAll()

    suspend fun add(role: Role, text: String, hasImage: Boolean = false) {
        dao.insert(ChatMessageEntity(role = role.wire, text = text, hasImage = hasImage))
    }

    suspend fun clear() = dao.clear()

    suspend fun deleteOlderThan(before: Long) = dao.deleteOlderThan(before)
}
```
-e 
## `app/src/main/java/com/maruf/ai/di/AppModule.kt`
```
package com.maruf.ai.di

import android.content.Context
import androidx.room.Room
import com.maruf.ai.data.AppDatabase
import com.maruf.ai.data.ChatDao
import dagger.Module
import dagger.Provides
import dagger.hilt.InstallIn
import dagger.hilt.android.qualifiers.ApplicationContext
import dagger.hilt.components.SingletonComponent
import javax.inject.Singleton

@Module
@InstallIn(SingletonComponent::class)
object AppModule {
    @Provides @Singleton
    fun provideDatabase(@ApplicationContext ctx: Context): AppDatabase =
        Room.databaseBuilder(ctx, AppDatabase::class.java, "maruf.db").build()

    @Provides
    fun provideChatDao(db: AppDatabase): ChatDao = db.chatDao()
}
```
-e 
## `app/src/main/java/com/maruf/ai/projection/ScreenCaptureService.kt`
```
package com.maruf.ai.projection

import android.app.Activity
import android.app.Notification
import android.app.NotificationChannel
import android.app.NotificationManager
import android.app.Service
import android.content.Context
import android.content.Intent
import android.content.pm.ServiceInfo
import android.graphics.Bitmap
import android.graphics.PixelFormat
import android.hardware.display.DisplayManager
import android.media.ImageReader
import android.media.projection.MediaProjection
import android.media.projection.MediaProjectionManager
import android.os.Build
import android.os.Handler
import android.os.IBinder
import android.os.Looper
import androidx.core.app.NotificationCompat
import androidx.core.app.ServiceCompat
import androidx.core.content.ContextCompat
import androidx.core.content.IntentCompat
import com.maruf.ai.R
import dagger.hilt.android.AndroidEntryPoint
import javax.inject.Inject

@AndroidEntryPoint
class ScreenCaptureService : Service() {

    @Inject lateinit var holder: ScreenshotHolder

    override fun onBind(intent: Intent?): IBinder? = null

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        startAsForeground()
        val code = intent?.getIntExtra(EXTRA_CODE, Activity.RESULT_CANCELED) ?: Activity.RESULT_CANCELED
        val data = intent?.let { IntentCompat.getParcelableExtra(it, EXTRA_DATA, Intent::class.java) }
        if (code != Activity.RESULT_OK || data == null) {
            stopSelf()
        } else {
            captureOnce(code, data)
        }
        return START_NOT_STICKY
    }

    private fun startAsForeground() {
        val channelId = "capture"
        val nm = getSystemService(NotificationManager::class.java)
        if (Build.VERSION.SDK_INT >= 26) {
            nm.createNotificationChannel(
                NotificationChannel(channelId, getString(R.string.notif_channel), NotificationManager.IMPORTANCE_LOW)
            )
        }
        val notification: Notification = NotificationCompat.Builder(this, channelId)
            .setSmallIcon(android.R.drawable.ic_menu_camera)
            .setContentTitle(getString(R.string.notif_title))
            .setContentText(getString(R.string.notif_text))
            .setOngoing(true)
            .build()
        val type = if (Build.VERSION.SDK_INT >= 29) ServiceInfo.FOREGROUND_SERVICE_TYPE_MEDIA_PROJECTION else 0
        ServiceCompat.startForeground(this, 1, notification, type)
    }

    private fun captureOnce(code: Int, data: Intent) {
        val mpm = getSystemService(Context.MEDIA_PROJECTION_SERVICE) as MediaProjectionManager
        val projection = mpm.getMediaProjection(code, data)
        val metrics = resources.displayMetrics
        val w = metrics.widthPixels
        val h = metrics.heightPixels
        val handler = Handler(Looper.getMainLooper())
        val reader = ImageReader.newInstance(w, h, PixelFormat.RGBA_8888, 2)

        projection.registerCallback(object : MediaProjection.Callback() {}, handler)
        val display = projection.createVirtualDisplay(
            "maruf-capture", w, h, metrics.densityDpi,
            DisplayManager.VIRTUAL_DISPLAY_FLAG_AUTO_MIRROR, reader.surface, null, handler
        )

        var done = false
        reader.setOnImageAvailableListener({ r ->
            if (done) return@setOnImageAvailableListener
            val image = r.acquireLatestImage() ?: return@setOnImageAvailableListener
            done = true
            val plane = image.planes[0]
            val rowPadding = plane.rowStride - plane.pixelStride * w
            val raw = Bitmap.createBitmap(w + rowPadding / plane.pixelStride, h, Bitmap.Config.ARGB_8888)
            raw.copyPixelsFromBuffer(plane.buffer)
            image.close()
            holder.set(Bitmap.createBitmap(raw, 0, 0, w, h))
            display.release()
            r.close()
            projection.stop()
            stopSelf()
        }, handler)
    }

    companion object {
        private const val EXTRA_CODE = "code"
        private const val EXTRA_DATA = "data"

        fun start(context: Context, resultCode: Int, data: Intent) {
            val intent = Intent(context, ScreenCaptureService::class.java)
                .putExtra(EXTRA_CODE, resultCode)
                .putExtra(EXTRA_DATA, data)
            ContextCompat.startForegroundService(context, intent)
        }
    }
}
```
-e 
## `app/src/main/java/com/maruf/ai/projection/ScreenshotHolder.kt`
```
package com.maruf.ai.projection

import android.graphics.Bitmap
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import javax.inject.Inject
import javax.inject.Singleton

@Singleton
class ScreenshotHolder @Inject constructor() {
    private val _bitmap = MutableStateFlow<Bitmap?>(null)
    val bitmap: StateFlow<Bitmap?> = _bitmap.asStateFlow()
    fun set(b: Bitmap?) { _bitmap.value = b }
}
```
-e 
## `app/src/main/java/com/maruf/ai/ui/MarufNav.kt`
```
package com.maruf.ai.ui

import androidx.compose.runtime.Composable
import androidx.hilt.navigation.compose.hiltViewModel
import androidx.navigation.compose.NavHost
import androidx.navigation.compose.composable
import androidx.navigation.compose.rememberNavController
import com.maruf.ai.ui.camera.CameraScreen
import com.maruf.ai.ui.chat.ChatScreen
import com.maruf.ai.ui.chat.ChatViewModel
import com.maruf.ai.ui.settings.SettingsScreen

object Routes {
    const val CHAT = "chat"
    const val CAMERA = "camera"
    const val SETTINGS = "settings"
}

@Composable
fun MarufNav() {
    val nav = rememberNavController()
    // Activity-scoped so the camera result reaches the chat screen.
    val vm: ChatViewModel = hiltViewModel()

    NavHost(navController = nav, startDestination = Routes.CHAT) {
        composable(Routes.CHAT) {
            ChatScreen(
                vm = vm,
                onCamera = { nav.navigate(Routes.CAMERA) },
                onSettings = { nav.navigate(Routes.SETTINGS) }
            )
        }
        composable(Routes.CAMERA) {
            CameraScreen(
                onCaptured = { bmp -> vm.setImage(bmp); nav.popBackStack() },
                onBack = { nav.popBackStack() }
            )
        }
        composable(Routes.SETTINGS) {
            SettingsScreen(onBack = { nav.popBackStack() })
        }
    }
}
```
-e 
## `app/src/main/java/com/maruf/ai/ui/camera/CameraScreen.kt`
```
package com.maruf.ai.ui.camera

import android.Manifest
import android.content.pm.PackageManager
import android.graphics.Bitmap
import android.graphics.Matrix
import androidx.activity.compose.rememberLauncherForActivityResult
import androidx.activity.result.contract.ActivityResultContracts
import androidx.camera.core.CameraSelector
import androidx.camera.core.ImageCapture
import androidx.camera.core.ImageCaptureException
import androidx.camera.core.ImageProxy
import androidx.camera.core.Preview
import androidx.camera.lifecycle.ProcessCameraProvider
import androidx.camera.view.PreviewView
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.padding
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.automirrored.filled.ArrowBack
import androidx.compose.material3.Button
import androidx.compose.material3.Icon
import androidx.compose.material3.IconButton
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.LaunchedEffect
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.res.stringResource
import androidx.compose.ui.unit.dp
import androidx.compose.ui.viewinterop.AndroidView
import androidx.core.content.ContextCompat
import androidx.lifecycle.compose.LocalLifecycleOwner
import com.maruf.ai.R

@Composable
fun CameraScreen(onCaptured: (Bitmap) -> Unit, onBack: () -> Unit) {
    val ctx = LocalContext.current
    val owner = LocalLifecycleOwner.current
    val imageCapture = remember { ImageCapture.Builder().build() }

    var granted by remember {
        mutableStateOf(ContextCompat.checkSelfPermission(ctx, Manifest.permission.CAMERA) == PackageManager.PERMISSION_GRANTED)
    }
    val launcher = rememberLauncherForActivityResult(ActivityResultContracts.RequestPermission()) { granted = it }
    LaunchedEffect(Unit) { if (!granted) launcher.launch(Manifest.permission.CAMERA) }

    Box(Modifier.fillMaxSize()) {
        if (granted) {
            AndroidView(
                modifier = Modifier.fillMaxSize(),
                factory = { c ->
                    PreviewView(c).also { view ->
                        val future = ProcessCameraProvider.getInstance(c)
                        future.addListener({
                            val provider = future.get()
                            val preview = Preview.Builder().build().also { it.setSurfaceProvider(view.surfaceProvider) }
                            provider.unbindAll()
                            provider.bindToLifecycle(owner, CameraSelector.DEFAULT_BACK_CAMERA, preview, imageCapture)
                        }, ContextCompat.getMainExecutor(c))
                    }
                }
            )
            Button(
                onClick = {
                    imageCapture.takePicture(
                        ContextCompat.getMainExecutor(ctx),
                        object : ImageCapture.OnImageCapturedCallback() {
                            override fun onCaptureSuccess(image: ImageProxy) {
                                val bmp = image.toUprightBitmap()
                                image.close()
                                onCaptured(bmp)
                            }
                            override fun onError(exception: ImageCaptureException) = onBack()
                        }
                    )
                },
                modifier = Modifier.align(Alignment.BottomCenter).padding(32.dp)
            ) { Text(stringResource(R.string.capture)) }
        }
        IconButton(onClick = onBack, modifier = Modifier.align(Alignment.TopStart).padding(16.dp)) {
            Icon(Icons.AutoMirrored.Filled.ArrowBack, stringResource(R.string.back))
        }
    }
}

private fun ImageProxy.toUprightBitmap(maxSide: Int = 1280): Bitmap {
    val src = toBitmap()
    val scale = minOf(1f, maxSide.toFloat() / maxOf(src.width, src.height))
    val m = Matrix().apply {
        postRotate(imageInfo.rotationDegrees.toFloat())
        postScale(scale, scale)
    }
    return Bitmap.createBitmap(src, 0, 0, src.width, src.height, m, true)
}
```
-e 
## `app/src/main/java/com/maruf/ai/ui/chat/ChatScreen.kt`
```
package com.maruf.ai.ui.chat

import android.Manifest
import android.app.Activity
import android.content.pm.PackageManager
import androidx.activity.compose.rememberLauncherForActivityResult
import androidx.activity.result.contract.ActivityResultContracts
import androidx.compose.foundation.Image
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.size
import androidx.compose.foundation.layout.widthIn
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.foundation.lazy.rememberLazyListState
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.automirrored.filled.Send
import androidx.compose.material.icons.filled.Close
import androidx.compose.material.icons.filled.Delete
import androidx.compose.material.icons.filled.Mic
import androidx.compose.material.icons.filled.MicOff
import androidx.compose.material.icons.filled.PhotoCamera
import androidx.compose.material.icons.filled.ScreenShare
import androidx.compose.material.icons.filled.Settings
import androidx.compose.material3.CircularProgressIndicator
import androidx.compose.material3.ExperimentalMaterial3Api
import androidx.compose.material3.Icon
import androidx.compose.material3.IconButton
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.OutlinedTextField
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Surface
import androidx.compose.material3.Text
import androidx.compose.material3.TopAppBar
import androidx.compose.runtime.Composable
import androidx.compose.runtime.LaunchedEffect
import androidx.compose.runtime.getValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.asImageBitmap
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.res.stringResource
import androidx.compose.ui.unit.dp
import androidx.core.content.ContextCompat
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import android.media.projection.MediaProjectionManager
import android.content.Context
import com.maruf.ai.R
import com.maruf.ai.data.ChatMessageEntity
import com.maruf.ai.data.Role
import com.maruf.ai.projection.ScreenCaptureService

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun ChatScreen(vm: ChatViewModel, onCamera: () -> Unit, onSettings: () -> Unit) {
    val ctx = LocalContext.current
    val messages by vm.messages.collectAsStateWithLifecycle()
    val ui by vm.ui.collectAsStateWithLifecycle()
    val listState = rememberLazyListState()

    LaunchedEffect(messages.size, ui.streaming) {
        val count = messages.size + if (ui.streaming.isNotEmpty()) 1 else 0
        if (count > 0) listState.animateScrollToItem(count - 1)
    }

    val projection = rememberLauncherForActivityResult(ActivityResultContracts.StartActivityForResult()) { r ->
        val data = r.data
        if (r.resultCode == Activity.RESULT_OK && data != null) {
            ScreenCaptureService.start(ctx, r.resultCode, data)
        }
    }
    val micPermission = rememberLauncherForActivityResult(ActivityResultContracts.RequestPermission()) { granted ->
        if (granted) vm.toggleLive()
    }
    val notifPermission = rememberLauncherForActivityResult(ActivityResultContracts.RequestPermission()) {
        val mpm = ctx.getSystemService(Context.MEDIA_PROJECTION_SERVICE) as MediaProjectionManager
        projection.launch(mpm.createScreenCaptureIntent())
    }

    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text(stringResource(R.string.app_name)) },
                actions = {
                    IconButton(onClick = vm::clearChat) {
                        Icon(Icons.Filled.Delete, stringResource(R.string.clear_chat))
                    }
                    IconButton(onClick = onSettings) {
                        Icon(Icons.Filled.Settings, stringResource(R.string.settings))
                    }
                }
            )
        },
        bottomBar = {
            Column(Modifier.padding(8.dp)) {
                ui.image?.let { bmp ->
                    Row(verticalAlignment = Alignment.CenterVertically) {
                        Image(bmp.asImageBitmap(), stringResource(R.string.image_attached), Modifier.size(56.dp))
                        Text(stringResource(R.string.image_attached), Modifier.weight(1f).padding(start = 8.dp))
                        IconButton(onClick = { vm.setImage(null) }) {
                            Icon(Icons.Filled.Close, stringResource(R.string.remove_image))
                        }
                    }
                }
                if (ui.error) {
                    Text(stringResource(R.string.error_generic), color = MaterialTheme.colorScheme.error)
                }
                Row(verticalAlignment = Alignment.CenterVertically) {
                    IconButton(onClick = onCamera) { Icon(Icons.Filled.PhotoCamera, stringResource(R.string.camera)) }
                    IconButton(onClick = {
                        if (android.os.Build.VERSION.SDK_INT >= 33) {
                            notifPermission.launch(Manifest.permission.POST_NOTIFICATIONS)
                        } else {
                            val mpm = ctx.getSystemService(Context.MEDIA_PROJECTION_SERVICE) as MediaProjectionManager
                            projection.launch(mpm.createScreenCaptureIntent())
                        }
                    }) { Icon(Icons.Filled.ScreenShare, stringResource(R.string.screen_capture)) }
                    IconButton(onClick = {
                        val ok = ContextCompat.checkSelfPermission(ctx, Manifest.permission.RECORD_AUDIO) ==
                            PackageManager.PERMISSION_GRANTED
                        if (ok) vm.toggleLive() else micPermission.launch(Manifest.permission.RECORD_AUDIO)
                    }) {
                        Icon(
                            if (ui.live) Icons.Filled.MicOff else Icons.Filled.Mic,
                            stringResource(if (ui.live) R.string.live_stop else R.string.live_start)
                        )
                    }
                    OutlinedTextField(
                        value = ui.input,
                        onValueChange = vm::onInput,
                        placeholder = { Text(stringResource(R.string.chat_hint)) },
                        modifier = Modifier.weight(1f),
                        maxLines = 4
                    )
                    IconButton(onClick = vm::send, enabled = !ui.loading) {
                        if (ui.loading) CircularProgressIndicator(Modifier.size(20.dp), strokeWidth = 2.dp)
                        else Icon(Icons.AutoMirrored.Filled.Send, stringResource(R.string.send))
                    }
                }
            }
        }
    ) { padding ->
        LazyColumn(
            state = listState,
            modifier = Modifier.fillMaxSize().padding(padding).padding(horizontal = 12.dp),
            verticalArrangement = Arrangement.spacedBy(8.dp)
        ) {
            if (messages.isEmpty() && ui.streaming.isEmpty()) {
                item { Bubble(stringResource(R.string.welcome), isUser = false) }
            }
            items(messages, key = { it.id }) { m: ChatMessageEntity ->
                Bubble(m.text, isUser = Role.fromWire(m.role) == Role.USER)
            }
            if (ui.streaming.isNotEmpty()) item { Bubble(ui.streaming, isUser = false) }
        }
    }
}

@Composable
private fun Bubble(text: String, isUser: Boolean) {
    Box(Modifier.fillMaxWidth(), contentAlignment = if (isUser) Alignment.CenterEnd else Alignment.CenterStart) {
        Surface(
            shape = RoundedCornerShape(16.dp),
            color = if (isUser) MaterialTheme.colorScheme.primaryContainer
            else MaterialTheme.colorScheme.surfaceVariant,
            modifier = Modifier.widthPixelsMax()
        ) {
            Text(text, Modifier.padding(12.dp))
        }
    }
}

private fun Modifier.widthPixelsMax(): Modifier = this.widthIn(max = 320.dp)
```
-e 
## `app/src/main/java/com/maruf/ai/ui/chat/ChatViewModel.kt`
```
package com.maruf.ai.ui.chat

import android.graphics.Bitmap
import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import com.maruf.ai.ai.GeminiService
import com.maruf.ai.data.ChatMessageEntity
import com.maruf.ai.data.ChatRepository
import com.maruf.ai.data.Role
import com.maruf.ai.projection.ScreenshotHolder
import dagger.hilt.android.lifecycle.HiltViewModel
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.SharingStarted
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.flow.filterNotNull
import kotlinx.coroutines.flow.stateIn
import kotlinx.coroutines.flow.update
import kotlinx.coroutines.launch
import javax.inject.Inject

data class ChatUiState(
    val input: String = "",
    val loading: Boolean = false,
    val streaming: String = "",
    val image: Bitmap? = null,
    val live: Boolean = false,
    val error: Boolean = false
)

@HiltViewModel
class ChatViewModel @Inject constructor(
    private val repo: ChatRepository,
    private val gemini: GeminiService,
    private val screenshots: ScreenshotHolder
) : ViewModel() {

    val messages: StateFlow<List<ChatMessageEntity>> =
        repo.messages.stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), emptyList())

    private val _ui = MutableStateFlow(ChatUiState())
    val ui: StateFlow<ChatUiState> = _ui.asStateFlow()

    init {
        viewModelScope.launch {
            screenshots.bitmap.filterNotNull().collect { bmp ->
                _ui.update { it.copy(image = bmp) }
                screenshots.set(null)
            }
        }
    }

    fun onInput(text: String) = _ui.update { it.copy(input = text, error = false) }
    fun setImage(bitmap: Bitmap?) = _ui.update { it.copy(image = bitmap) }

    fun send() {
        val state = _ui.value
        val prompt = state.input.trim()
        if ((prompt.isEmpty() && state.image == null) || state.loading) return
        val image = state.image
        val text = prompt.ifEmpty { "Describe this image." }

        viewModelScope.launch {
            val history = repo.history()
            repo.add(Role.USER, text, hasImage = image != null)
            _ui.update { it.copy(input = "", image = null, loading = true, streaming = "", error = false) }
            val buffer = StringBuilder()
            try {
                gemini.stream(history, text, image).collect { chunk ->
                    buffer.append(chunk)
                    _ui.update { it.copy(streaming = buffer.toString()) }
                }
                if (buffer.isNotEmpty()) repo.add(Role.MODEL, buffer.toString())
            } catch (e: Exception) {
                if (buffer.isNotEmpty()) repo.add(Role.MODEL, buffer.toString())
                _ui.update { it.copy(error = true) }
            } finally {
                _ui.update { it.copy(loading = false, streaming = "") }
            }
        }
    }

    /** Call only after RECORD_AUDIO has been granted. */
    fun toggleLive() {
        viewModelScope.launch {
            try {
                if (_ui.value.live) {
                    gemini.stopLive()
                    _ui.update { it.copy(live = false) }
                } else {
                    gemini.startLive()
                    _ui.update { it.copy(live = true) }
                }
            } catch (e: Exception) {
                _ui.update { it.copy(live = false, error = true) }
            }
        }
    }

    fun clearChat() = viewModelScope.launch { repo.clear() }

    override fun onCleared() {
        super.onCleared()
        viewModelScope.launch { gemini.stopLive() }
    }
}
```
-e 
## `app/src/main/java/com/maruf/ai/ui/settings/SettingsScreen.kt`
```
package com.maruf.ai.ui.settings

import androidx.appcompat.app.AppCompatDelegate
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.padding
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.automirrored.filled.ArrowBack
import androidx.compose.material3.ExperimentalMaterial3Api
import androidx.compose.material3.Icon
import androidx.compose.material3.IconButton
import androidx.compose.material3.RadioButton
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.material3.TopAppBar
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.res.stringResource
import androidx.compose.ui.unit.dp
import androidx.core.os.LocaleListCompat
import com.maruf.ai.R

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun SettingsScreen(onBack: () -> Unit) {
    var current by remember {
        mutableStateOf(AppCompatDelegate.getApplicationLocales().toLanguageTags().ifEmpty { "bn" }.take(2))
    }
    fun pick(tag: String) {
        current = tag
        AppCompatDelegate.setApplicationLocales(LocaleListCompat.forLanguageTags(tag))
    }

    Scaffold(topBar = {
        TopAppBar(
            title = { Text(stringResource(R.string.settings)) },
            navigationIcon = {
                IconButton(onClick = onBack) { Icon(Icons.AutoMirrored.Filled.ArrowBack, stringResource(R.string.back)) }
            }
        )
    }) { padding ->
        Column(Modifier.padding(padding).padding(16.dp)) {
            Text(stringResource(R.string.language))
            listOf("bn" to R.string.bengali, "en" to R.string.english).forEach { (tag, label) ->
                Row(Modifier.fillMaxWidth(), verticalAlignment = Alignment.CenterVertically) {
                    RadioButton(selected = current == tag, onClick = { pick(tag) })
                    Text(stringResource(label))
                }
            }
        }
    }
}
```
-e 
## `app/src/main/java/com/maruf/ai/ui/theme/Theme.kt`
```
package com.maruf.ai.ui.theme

import android.os.Build
import androidx.compose.foundation.isSystemInDarkTheme
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.darkColorScheme
import androidx.compose.material3.dynamicDarkColorScheme
import androidx.compose.material3.dynamicLightColorScheme
import androidx.compose.material3.lightColorScheme
import androidx.compose.runtime.Composable
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.platform.LocalContext

private val Light = lightColorScheme(primary = Color(0xFF006A4E), secondary = Color(0xFFF42A41))
private val Dark = darkColorScheme(primary = Color(0xFF5FDBB2), secondary = Color(0xFFFFB3B1))

@Composable
fun MarufTheme(dark: Boolean = isSystemInDarkTheme(), content: @Composable () -> Unit) {
    val ctx = LocalContext.current
    val scheme = when {
        Build.VERSION.SDK_INT >= 31 -> if (dark) dynamicDarkColorScheme(ctx) else dynamicLightColorScheme(ctx)
        dark -> Dark
        else -> Light
    }
    MaterialTheme(colorScheme = scheme, content = content)
}
```
-e 
## `app/src/main/java/com/maruf/ai/worker/CleanupWorker.kt`
```
package com.maruf.ai.worker

import android.content.Context
import androidx.hilt.work.HiltWorker
import androidx.work.CoroutineWorker
import androidx.work.WorkerParameters
import com.maruf.ai.data.ChatRepository
import dagger.assisted.Assisted
import dagger.assisted.AssistedInject

@HiltWorker
class CleanupWorker @AssistedInject constructor(
    @Assisted context: Context,
    @Assisted params: WorkerParameters,
    private val repo: ChatRepository
) : CoroutineWorker(context, params) {

    override suspend fun doWork(): Result {
        repo.deleteOlderThan(System.currentTimeMillis() - 30L * 24 * 60 * 60 * 1000)
        return Result.success()
    }
}
```
-e 
## `app/src/main/res/values-en/strings.xml`
```
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <string name="app_name">MARUF AI</string>
    <string name="welcome">Hello! I am MARUF AI. How can I help you today?</string>
    <string name="chat_hint">Type your message…</string>
    <string name="send">Send</string>
    <string name="camera">Camera</string>
    <string name="screen_capture">Screen capture</string>
    <string name="live_start">Start live voice</string>
    <string name="live_stop">Stop live voice</string>
    <string name="settings">Settings</string>
    <string name="clear_chat">Clear chat</string>
    <string name="language">Language</string>
    <string name="bengali">বাংলা</string>
    <string name="english">English</string>
    <string name="back">Back</string>
    <string name="capture">Take photo</string>
    <string name="image_attached">Image attached</string>
    <string name="remove_image">Remove image</string>
    <string name="error_generic">Something went wrong. Please try again.</string>
    <string name="notif_channel">Screen capture</string>
    <string name="notif_title">Screen capture in progress</string>
    <string name="notif_text">MARUF AI is taking a screenshot</string>
</resources>
```
-e 
## `app/src/main/res/values/strings.xml`
```
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <string name="app_name">মারুফ এআই</string>
    <string name="welcome">আসসালামু আলাইকুম! আমি মারুফ এআই। আজ কীভাবে সাহায্য করতে পারি?</string>
    <string name="chat_hint">আপনার বার্তা লিখুন…</string>
    <string name="send">পাঠান</string>
    <string name="camera">ক্যামেরা</string>
    <string name="screen_capture">স্ক্রিন ক্যাপচার</string>
    <string name="live_start">লাইভ ভয়েস শুরু</string>
    <string name="live_stop">লাইভ ভয়েস বন্ধ</string>
    <string name="settings">সেটিংস</string>
    <string name="clear_chat">চ্যাট মুছুন</string>
    <string name="language">ভাষা</string>
    <string name="bengali">বাংলা</string>
    <string name="english">English</string>
    <string name="back">পেছনে</string>
    <string name="capture">ছবি তুলুন</string>
    <string name="image_attached">ছবি যুক্ত হয়েছে</string>
    <string name="remove_image">ছবি সরান</string>
    <string name="error_generic">কিছু ভুল হয়েছে। আবার চেষ্টা করুন।</string>
    <string name="notif_channel">স্ক্রিন ক্যাপচার</string>
    <string name="notif_title">স্ক্রিন ক্যাপচার চলছে</string>
    <string name="notif_text">মারুফ এআই আপনার স্ক্রিনের একটি ছবি নিচ্ছে</string>
</resources>
```
-e 
## `app/src/main/res/values/themes.xml`
```
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <style name="Theme.MarufAI" parent="Theme.Material3.DayNight.NoActionBar" />
</resources>
```
-e 
## `app/src/main/res/xml/locales_config.xml`
```
<?xml version="1.0" encoding="utf-8"?>
<locale-config xmlns:android="http://schemas.android.com/apk/res/android">
    <locale android:name="bn" />
    <locale android:name="en" />
</locale-config>
```
-e 
## `app/src/release/java/com/maruf/ai/ai/AppCheckInstaller.kt`
```
package com.maruf.ai.ai

import com.google.firebase.Firebase
import com.google.firebase.appcheck.appCheck
import com.google.firebase.appcheck.playintegrity.PlayIntegrityAppCheckProviderFactory

object AppCheckInstaller {
    fun install() {
        Firebase.appCheck.installAppCheckProviderFactory(PlayIntegrityAppCheckProviderFactory.getInstance())
    }
}
```
-e 
## `app/src/test/java/com/maruf/ai/RoleTest.kt`
```
package com.maruf.ai

import com.maruf.ai.data.Role
import org.junit.Assert.assertEquals
import org.junit.Test

class RoleTest {
    @Test fun wireRoundTrip() {
        assertEquals(Role.MODEL, Role.fromWire("model"))
        assertEquals(Role.USER, Role.fromWire("user"))
    }
    @Test fun unknownDefaultsToUser() = assertEquals(Role.USER, Role.fromWire("???"))
}
```
-e 
## `build.gradle.kts`
```
plugins {
    alias(libs.plugins.android.application) apply false
    alias(libs.plugins.kotlin.android) apply false
    alias(libs.plugins.kotlin.compose) apply false
    alias(libs.plugins.ksp) apply false
    alias(libs.plugins.hilt) apply false
    alias(libs.plugins.google.services) apply false
}
```
-e 
## `gradle.properties`
```
org.gradle.jvmargs=-Xmx3g -Dfile.encoding=UTF-8
android.useAndroidX=true
android.nonTransitiveRClass=true
kotlin.code.style=official
```
-e 
## `gradle/libs.versions.toml`
```
[versions]
agp = "8.7.3"
kotlin = "2.0.21"
ksp = "2.0.21-1.0.28"
hilt = "2.52"
hiltExt = "1.2.0"
composeBom = "2024.12.01"
room = "2.6.1"
camerax = "1.4.1"
work = "2.10.0"
firebaseBom = "34.0.0"
googleServices = "4.4.2"
activityCompose = "1.9.3"
lifecycle = "2.8.7"
navCompose = "2.8.5"
coreKtx = "1.15.0"
appcompat = "1.7.0"
material = "1.12.0"
coroutines = "1.9.0"
junit = "4.13.2"

[libraries]
androidx-core-ktx = { module = "androidx.core:core-ktx", version.ref = "coreKtx" }
androidx-appcompat = { module = "androidx.appcompat:appcompat", version.ref = "appcompat" }
material = { module = "com.google.android.material:material", version.ref = "material" }
androidx-activity-compose = { module = "androidx.activity:activity-compose", version.ref = "activityCompose" }
androidx-lifecycle-runtime-compose = { module = "androidx.lifecycle:lifecycle-runtime-compose", version.ref = "lifecycle" }
androidx-lifecycle-viewmodel-compose = { module = "androidx.lifecycle:lifecycle-viewmodel-compose", version.ref = "lifecycle" }
androidx-navigation-compose = { module = "androidx.navigation:navigation-compose", version.ref = "navCompose" }
compose-bom = { module = "androidx.compose:compose-bom", version.ref = "composeBom" }
compose-ui = { module = "androidx.compose.ui:ui" }
compose-ui-tooling = { module = "androidx.compose.ui:ui-tooling" }
compose-ui-tooling-preview = { module = "androidx.compose.ui:ui-tooling-preview" }
compose-material3 = { module = "androidx.compose.material3:material3" }
compose-icons-extended = { module = "androidx.compose.material:material-icons-extended" }
hilt-android = { module = "com.google.dagger:hilt-android", version.ref = "hilt" }
hilt-compiler = { module = "com.google.dagger:hilt-android-compiler", version.ref = "hilt" }
hilt-navigation-compose = { module = "androidx.hilt:hilt-navigation-compose", version.ref = "hiltExt" }
hilt-work = { module = "androidx.hilt:hilt-work", version.ref = "hiltExt" }
hilt-ext-compiler = { module = "androidx.hilt:hilt-compiler", version.ref = "hiltExt" }
room-runtime = { module = "androidx.room:room-runtime", version.ref = "room" }
room-ktx = { module = "androidx.room:room-ktx", version.ref = "room" }
room-compiler = { module = "androidx.room:room-compiler", version.ref = "room" }
camerax-core = { module = "androidx.camera:camera-core", version.ref = "camerax" }
camerax-camera2 = { module = "androidx.camera:camera-camera2", version.ref = "camerax" }
camerax-lifecycle = { module = "androidx.camera:camera-lifecycle", version.ref = "camerax" }
camerax-view = { module = "androidx.camera:camera-view", version.ref = "camerax" }
work-runtime = { module = "androidx.work:work-runtime-ktx", version.ref = "work" }
firebase-bom = { module = "com.google.firebase:firebase-bom", version.ref = "firebaseBom" }
firebase-ai = { module = "com.google.firebase:firebase-ai" }
firebase-appcheck-playintegrity = { module = "com.google.firebase:firebase-appcheck-playintegrity" }
firebase-appcheck-debug = { module = "com.google.firebase:firebase-appcheck-debug" }
coroutines-android = { module = "org.jetbrains.kotlinx:kotlinx-coroutines-android", version.ref = "coroutines" }
coroutines-test = { module = "org.jetbrains.kotlinx:kotlinx-coroutines-test", version.ref = "coroutines" }
junit = { module = "junit:junit", version.ref = "junit" }

[plugins]
android-application = { id = "com.android.application", version.ref = "agp" }
kotlin-android = { id = "org.jetbrains.kotlin.android", version.ref = "kotlin" }
kotlin-compose = { id = "org.jetbrains.kotlin.plugin.compose", version.ref = "kotlin" }
ksp = { id = "com.google.devtools.ksp", version.ref = "ksp" }
hilt = { id = "com.google.dagger.hilt.android", version.ref = "hilt" }
google-services = { id = "com.google.gms.google-services", version.ref = "googleServices" }
```
-e 
## `gradle/wrapper/gradle-wrapper.properties`
```
distributionBase=GRADLE_USER_HOME
distributionPath=wrapper/dists
distributionUrl=https\://services.gradle.org/distributions/gradle-8.9-bin.zip
zipStoreBase=GRADLE_USER_HOME
zipStorePath=wrapper/dists
```
-e 
## `settings.gradle.kts`
```
pluginManagement {
    repositories {
        google { content { includeGroupByRegex("com\\.android.*"); includeGroupByRegex("com\\.google.*"); includeGroupByRegex("androidx.*") } }
        mavenCentral()
        gradlePluginPortal()
    }
}
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories { google(); mavenCentral() }
}
rootProject.name = "MarufAI"
include(":app")
```
