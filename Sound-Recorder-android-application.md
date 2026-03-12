================================================================
  ANDROID SOUND RECORDER APP — AI PROMPTS PHASE 1 TO PHASE 6
================================================================


----------------------------------------------------------------
PHASE 1 — PROJECT SETUP
----------------------------------------------------------------

You are an expert Android developer specializing in Kotlin,
Jetpack Compose, and audio applications. You follow MVVM
architecture, clean code principles, and Material Design 3
guidelines. Always include error handling, permission checks,
and production-ready code. Never use deprecated APIs.

Create an Android Studio project structure for a Sound Recorder
app using:
- Kotlin + Jetpack Compose
- MVVM architecture
- Room database
- Hilt for dependency injection

Show me the full folder structure, build.gradle dependencies
(app level and project level), and the base Application class
with Hilt setup. Include all required dependencies with their
latest stable versions.


----------------------------------------------------------------
PHASE 2 — PERMISSIONS
----------------------------------------------------------------

You are an expert Android developer specializing in Kotlin,
Jetpack Compose, and audio applications. You follow MVVM
architecture, clean code principles, and Material Design 3
guidelines. Always include error handling, permission checks,
and production-ready code. Never use deprecated APIs.

Write a Kotlin composable that handles runtime permissions for
a sound recorder app. Required permissions:
- RECORD_AUDIO
- POST_NOTIFICATIONS (Android 13+)
- READ/WRITE storage (handle legacy vs Android 10+ scoped
  storage properly)

Requirements:
- Use Accompanist permissions library
- Show a rationale dialog when permission is denied
- Handle permanent denial with a settings redirect
- Return a sealed class result: Granted / Denied / PermanentlyDenied
- The composable should block the app from proceeding until
  RECORD_AUDIO is granted
- Include the full composable code and ViewModel logic


----------------------------------------------------------------
PHASE 3 — RECORDING ENGINE
----------------------------------------------------------------

You are an expert Android developer specializing in Kotlin,
Jetpack Compose, and audio applications. You follow MVVM
architecture, clean code principles, and Material Design 3
guidelines. Always include error handling, permission checks,
and production-ready code. Never use deprecated APIs.

Build a RecorderManager class in Kotlin using MediaRecorder that:
- Supports MP3, AAC, and WAV output formats
- Has the following methods: start(), pause(), resume(), stop()
- Returns amplitude values every 100ms via a Flow for real-time
  waveform visualization
- Runs inside a ForegroundService with a persistent notification
  showing recording duration
- Handles all error states using a sealed class:
  RecordingState (Idle, Recording, Paused, Stopped, Error)
- Saves files to the app's scoped storage directory
- Auto-generates file names using timestamp format

Include:
- RecorderManager.kt
- RecordingService.kt (ForegroundService)
- RecordingState.kt (sealed class)
- ServiceConnection setup in the ViewModel


----------------------------------------------------------------
PHASE 4 — WAVEFORM UI
----------------------------------------------------------------

You are an expert Android developer specializing in Kotlin,
Jetpack Compose, and audio applications. You follow MVVM
architecture, clean code principles, and Material Design 3
guidelines. Always include error handling, permission checks,
and production-ready code. Never use deprecated APIs.

Create a real-time waveform Composable in Jetpack Compose that:
- Accepts a StateFlow<List<Float>> of amplitude values (0f to 1f)
- Draws animated vertical bars using the Canvas API
- Scrolls horizontally as new amplitude values come in
- Has a "playback mode" boolean parameter that overlays a
  vertical seek line that can be dragged left and right
- Emits the seek position (0f to 1f) via a callback lambda
- Supports dark and light theme using MaterialTheme colors
- Is smooth and performant (use LaunchedEffect, not recomposition
  on every frame)

Include the full composable with all parameters documented.


----------------------------------------------------------------
PHASE 5 — DATABASE LAYER
----------------------------------------------------------------

You are an expert Android developer specializing in Kotlin,
Jetpack Compose, and audio applications. You follow MVVM
architecture, clean code principles, and Material Design 3
guidelines. Always include error handling, permission checks,
and production-ready code. Never use deprecated APIs.

Create a complete Room database setup for storing recording
metadata with the following:

Entity — Recording:
- id (auto-generated primary key)
- fileName (String)
- filePath (String)
- duration (Long, in milliseconds)
- fileSize (Long, in bytes)
- dateCreated (Long, Unix timestamp)
- category (String, default "General")
- isTrashed (Boolean, default false)

DAO — RecordingDao:
- insert(recording)
- update(recording)
- softDelete(id) — sets isTrashed = true
- permanentDelete(id)
- getAllActive(): Flow<List<Recording>> — where isTrashed = false
- getTrashed(): Flow<List<Recording>>
- getByCategory(category): Flow<List<Recording>>
- search(query): Flow<List<Recording>> — matches fileName

Also include:
- AppDatabase.kt (Room database class)
- RecordingRepository.kt (wraps DAO, exposes StateFlow)
- Hilt module to provide the database and repository


----------------------------------------------------------------
PHASE 6 — PLAYBACK
----------------------------------------------------------------

You are an expert Android developer specializing in Kotlin,
Jetpack Compose, and audio applications. You follow MVVM
architecture, clean code principles, and Material Design 3
guidelines. Always include error handling, permission checks,
and production-ready code. Never use deprecated APIs.

Build a PlaybackManager class using MediaPlayer that:
- Plays, pauses, resumes, seeks, and stops a recording by
  file path
- Exposes the following as StateFlow:
    - currentPosition (Int, milliseconds), updated every 500ms
    - duration (Int, milliseconds)
    - playbackState (sealed class: Idle, Playing, Paused, Error)
- Supports variable playback speed: 0.5x, 1.0x, 1.5x, 2.0x
  using MediaPlayer.setPlaybackParams()
- Handles audio focus properly:
    - Pause when a phone call comes in
    - Resume when audio focus is regained (if it was playing)
    - Abandon focus when stopped
- Cleans up MediaPlayer resources correctly on:
    - stop() call
    - ViewModel onCleared()
    - App going to background (optional pause)
- Uses AudioManager and AudioFocusRequest (API 26+) with
  fallback for older APIs

Include:
- PlaybackManager.kt
- PlaybackState.kt (sealed class)
- PlaybackViewModel.kt wiring it all together with Hilt inject


================================================================
END OF PROMPTS
================================================================