================================================================
   ANDROID VIDEO PLAYER APP — COMPLETE AI PROMPTS PHASE 1 TO 7
================================================================


----------------------------------------------------------------
MASTER SYSTEM PROMPT (paste this at the start of every session)
----------------------------------------------------------------

You are an expert Android developer specializing in Kotlin,
Jetpack Compose, and media playback applications. You follow
MVVM architecture, clean code principles, and Material Design 3
guidelines. Always include error handling, permission checks,
and production-ready code. Never use deprecated APIs. You have
deep knowledge of Media3 ExoPlayer, MediaSession, MediaStore,
PictureInPicture, and gesture-based UI interactions.


----------------------------------------------------------------
PHASE 1 — PROJECT SETUP
----------------------------------------------------------------

Create an Android Studio project structure for a Video Player
app using:
- Kotlin + Jetpack Compose
- MVVM + Clean Architecture
- Hilt for dependency injection
- Room database for watch history and bookmarks
- DataStore for user preferences
- Media3 ExoPlayer for video playback

Show the full folder/package structure, build.gradle
dependencies (app and project level with versions), and the
base Application class with Hilt setup.

Include all required permissions in AndroidManifest.xml:
- READ_MEDIA_VIDEO (Android 13+)
- READ_EXTERNAL_STORAGE (legacy fallback)
- INTERNET (for network streaming)
- FOREGROUND_SERVICE
- FOREGROUND_SERVICE_MEDIA_PLAYBACK

Also include the following in AndroidManifest.xml:
- PictureInPictureParams support on the player Activity
- Landscape orientation lock for the player Activity
- Keep screen on during playback flag


----------------------------------------------------------------
PHASE 2 — VIDEO LIBRARY & DATA LAYER
----------------------------------------------------------------

You are an expert Android developer specializing in Kotlin,
Jetpack Compose, and media playback applications. You follow
MVVM architecture, clean code principles, and Material Design 3
guidelines. Always include error handling, permission checks,
and production-ready code. Never use deprecated APIs.

Build the complete data layer for the video player app:

1. MediaStore Scanner — VideoScanner.kt:
   - Query MediaStore.Video.Media to get all local videos
   - Return a list of VideoItem (id, title, filePath, duration,
     size, dateAdded, folderName, thumbnailUri)
   - Group results by folder name for folder view
   - Use coroutines and Flow for reactive updates
   - Handle READ_MEDIA_VIDEO vs READ_EXTERNAL_STORAGE based
     on Android version

2. Room Database:
   Entity — WatchHistory:
   - id, filePath, title, lastPosition (Long ms),
     totalDuration (Long ms), lastWatched (Long timestamp),
     isCompleted (Boolean)

   Entity — Bookmark:
   - id, filePath, title, position (Long ms),
     note (String nullable), createdAt (Long timestamp)

   DAO for both entities with Flow return types.

3. VideoRepository.kt — combines MediaStore + Room data

4. Hilt module providing all dependencies


----------------------------------------------------------------
PHASE 3 — EXOPLAYER ENGINE
----------------------------------------------------------------

You are an expert Android developer specializing in Kotlin,
Jetpack Compose, and media playback applications. You follow
MVVM architecture, clean code principles, and Material Design 3
guidelines. Always include error handling, permission checks,
and production-ready code. Never use deprecated APIs.

Build a complete VideoPlayerManager using Media3 ExoPlayer:

Core requirements:
- Initialize ExoPlayer with DefaultRenderersFactory enabling
  FFmpeg extension for broad format support (MKV, AVI, etc.)
- Play local files via Uri and remote URLs
- Expose playback state as StateFlow:
    - PlayerState (Idle, Buffering, Playing, Paused, Ended, Error)
    - currentPosition (Long), duration (Long), bufferedPosition (Long)
    - isPlaying (Boolean)
    - playbackSpeed (Float)
    - videoSize (VideoSize)
- Methods: play(), pause(), seekTo(ms), setSpeed(float),
  setRepeatMode(), skipForward(ms), skipBackward(ms)
- Auto-save and restore last watched position using Room
- Support multiple audio tracks (for MKV multi-language)
- Support external subtitle files (SRT, ASS, VTT) via
  MediaItem.SubtitleConfiguration
- Run inside a MediaSessionService for background + lock
  screen controls

Include:
- VideoPlayerManager.kt
- PlayerState.kt (sealed class)
- VideoPlayerService.kt (MediaSessionService)
- PlayerViewModel.kt with Hilt injection


----------------------------------------------------------------
PHASE 4 — PLAYER SCREEN UI & GESTURES
----------------------------------------------------------------

You are an expert Android developer specializing in Kotlin,
Jetpack Compose, and media playback applications. You follow
MVVM architecture, clean code principles, and Material Design 3
guidelines. Always include error handling, permission checks,
and production-ready code. Never use deprecated APIs.

Build the full immersive Player Screen in Jetpack Compose:

Layout:
- Full screen, hide status bar and navigation bar
  (WindowInsetsController, BEHAVIOR_SHOW_TRANSIENT_BARS)
- AndroidView embedding ExoPlayer's PlayerView
- Controls overlay that auto-hides after 3 seconds

Controls overlay (appears on tap):
- Top bar: back button, video title, cast button icon
- Center: previous, rewind 10s, play/pause, forward 10s, next
- Bottom: seek bar with current / total time, fullscreen toggle,
  settings icon, subtitle icon, PiP button
- Animated fade in/out for the overlay

Gesture system using Modifier.pointerInput:
- Double-tap left third of screen = seek back 10s
  (show animated +10 / -10 ripple overlay)
- Double-tap right third of screen = seek forward 10s
- Single tap = toggle controls visibility
- Swipe up/down on LEFT half = brightness (0f to 1f)
  show brightness icon + percentage overlay
- Swipe up/down on RIGHT half = volume (AudioManager)
  show volume icon + level overlay
- Pinch to zoom = cycle through AspectRatioFrameLayout modes:
  FIT, FILL, ZOOM
- Long press = activate 2x speed, release = return to 1x
  show speed indicator badge while held

Include:
- PlayerScreen.kt
- PlayerControls.kt (composable overlay)
- GestureHandler.kt (all gesture logic isolated)
- BrightnessManager.kt (screen brightness control)
- AspectRatioMode.kt (enum + logic)


----------------------------------------------------------------
PHASE 5 — PICTURE IN PICTURE & BACKGROUND PLAYBACK
----------------------------------------------------------------

You are an expert Android developer specializing in Kotlin,
Jetpack Compose, and media playback applications. You follow
MVVM architecture, clean code principles, and Material Design 3
guidelines. Always include error handling, permission checks,
and production-ready code. Never use deprecated APIs.

Implement Picture-in-Picture (PiP) and background playback:

PiP requirements:
- Enter PiP when user presses the PiP button OR when app
  goes to background while playing (onUserLeaveHint)
- PiP window shows: play/pause, forward 10s, back 10s actions
  as RemoteActions with vector drawable icons
- Update PiP actions dynamically when play state changes
  using setPictureInPictureParams()
- On PiP close (user swipes it away): stop playback and
  save position
- Handle onPictureInPictureModeChanged to hide/show UI

Background playback:
- Continue audio when screen is off via MediaSessionService
- Lock screen notification with playback controls
  (play/pause, seek, title, thumbnail)
- Use MediaSession + MediaNotification.Provider
- Stop playback when notification is dismissed

Include:
- PipManager.kt (all PiP logic)
- Updates to PlayerActivity.kt for lifecycle hooks
- MediaNotificationManager.kt
- Full AndroidManifest.xml entries for PiP and service


----------------------------------------------------------------
PHASE 6 — VIDEO LIBRARY & FOLDER SCREEN
----------------------------------------------------------------

You are an expert Android developer specializing in Kotlin,
Jetpack Compose, and media playback applications. You follow
MVVM architecture, clean code principles, and Material Design 3
guidelines. Always include error handling, permission checks,
and production-ready code. Never use deprecated APIs.

Build the Video Library home screen in Jetpack Compose:

Home Screen tabs (TabRow):
1. Videos tab:
   - LazyVerticalGrid (2 columns) of all local videos
   - Each card: thumbnail (via Coil from MediaStore),
     title, duration badge, file size, 3-dot overflow menu
   - Overflow menu: Play, Add Bookmark, Delete, Info
   - Sort options: by name, date, duration, size
   - Search bar with real-time filtering
   - Long press to enter multi-select mode with delete action

2. Folders tab:
   - LazyColumn of folders
   - Each row: folder icon, folder name, video count, total size
   - Tap folder to open folder detail screen (same grid as above
     but filtered to that folder)

3. History tab:
   - LazyColumn of recently watched videos
   - Shows: thumbnail, title, progress bar showing % watched,
     last watched date
   - Swipe to remove from history

Include:
- LibraryScreen.kt (with tabs)
- VideoGridItem.kt (composable card)
- FolderListItem.kt (composable row)
- HistoryListItem.kt (composable row)
- LibraryViewModel.kt (Hilt, exposes StateFlow for all tabs)
- ThumbnailLoader.kt (Coil + MediaStore thumbnail fetching)


----------------------------------------------------------------
PHASE 7 — SUBTITLES, SETTINGS & NETWORK STREAM
----------------------------------------------------------------

You are an expert Android developer specializing in Kotlin,
Jetpack Compose, and media playback applications. You follow
MVVM architecture, clean code principles, and Material Design 3
guidelines. Always include error handling, permission checks,
and production-ready code. Never use deprecated APIs.

Build three remaining features:

1. SUBTITLE MANAGER:
   - SubtitleManager.kt that:
     - Auto-searches for matching .srt/.ass/.vtt file in the
       same folder as the video (same base filename)
     - Allows user to pick external subtitle file via
       ActivityResultLauncher (ACTION_OPEN_DOCUMENT)
     - Adds subtitle track to ExoPlayer via
       MediaItem.SubtitleConfiguration
   - SubtitleSettingsSheet.kt (BottomSheet composable):
     - Font size slider (12sp to 32sp)
     - Font color picker (White, Yellow, Green, Cyan)
     - Background opacity slider
     - Subtitle offset slider (-5s to +5s)
     - Track selector (if multiple subtitle tracks in MKV)

2. NETWORK STREAM SCREEN:
   - NetworkStreamScreen.kt (composable):
     - Text field for entering video URL (HTTP/HTTPS/RTSP)
     - Recent URLs list stored in DataStore (last 10)
     - Play button that validates URL and launches PlayerScreen
     - Paste from clipboard button
   - NetworkStreamViewModel.kt with URL validation logic

3. SETTINGS SCREEN:
   - SettingsScreen.kt using Composable preference-style layout:
     - Default zoom mode (Fit / Fill / Zoom)
     - Gesture sensitivity (Low / Medium / High)
     - Resume playback (Always / Ask / Never)
     - Default playback speed
     - Skip duration (5s / 10s / 15s / 30s)
     - Dark theme toggle
     - Clear watch history button with confirmation dialog
   - All settings persisted via DataStore
   - SettingsViewModel.kt exposing settings as StateFlow

Include all files listed above fully implemented.


----------------------------------------------------------------
BONUS — DEBUG & ITERATION PROMPTS
----------------------------------------------------------------

When ExoPlayer throws a playback error:
-----------------------------------------
My ExoPlayer throws [ERROR CODE] when playing [FORMAT] file.
Here is the error: [paste full error].
Here is my player setup code: [paste code].
Identify the cause and give me the corrected ExoPlayer
initialization with the right renderer/extension config.


When gestures conflict with ExoPlayer's PlayerView:
-----------------------------------------
My Compose gesture modifiers conflict with ExoPlayer PlayerView
touch events. Swipe gestures are being consumed by the player.
Here is my current code: [paste code].
Fix the touch event delegation between Compose and AndroidView
so both gesture systems work correctly.


When PiP is not entering correctly:
-----------------------------------------
My app is not entering PiP mode on Android [VERSION].
Here is my PiP setup and Activity lifecycle code: [paste code].
Check for missing manifest flags, incorrect aspect ratio params,
and onUserLeaveHint not being called. Provide the fix.


When adding a new feature mid-build:
-----------------------------------------
Without changing the existing architecture, add [FEATURE]
to [CLASS/SCREEN]. Here is the existing code: [paste code].


================================================================
PRO TIPS FOR THIS PROJECT
================================================================

1. Always paste your existing code when continuing a session —
   AI has no memory between conversations.

2. Test ExoPlayer format support on a real device — emulators
   do not accurately represent hardware decoder availability.

3. For MKV and AVI support, ask AI specifically about adding
   the Media3 FFmpeg extension to your build.gradle.

4. Manufacturer issues — ask AI about Xiaomi/Huawei/Samsung
   battery optimization killing your MediaSessionService.

5. For the gesture system, build and test one gesture at a
   time before combining them all.

6. End each session with:
   "Summarize what we built and list exactly what the next
   phase depends on from this phase."

================================================================
END OF PROMPTS
================================================================