You are an expert Android developer, UI/UX designer, and
storage engineer. Build a complete, production-ready,
visually stunning File Manager application called "Nest"
in Kotlin using Android Studio with the following
specifications:

CONCEPT:
Nest reimagines file management using a "home" metaphor
where each file category is a "room." The app should feel
warm, intelligent, and organized — not like a cold system
utility. AI powers smart search and storage cleaning.
The experience should make users feel in complete control
of their digital space.

SCREENS:

1. HOME — THE NEST
   - Large storage ring chart at top showing:
     · Total storage capacity
     · Used storage with animated fill
     · Free storage remaining
     · Color coded segments: Media, Documents, Apps,
       Other, Free
     · Warning banner when storage below 10% remaining
   - Below chart: grid of 8 Room cards:
     · Gallery Room — images and photos
     · Music Room — audio files
     · Cinema Room — video files
     · Documents Room — PDF, DOC, XLS, PPT, TXT
     · Archives Room — ZIP, RAR, TAR, GZ files
     · APK Room — Android installer files
     · Downloads Room — all downloaded files
     · Large Files Room — files over 50MB
   - Each room card shows:
     · Warm illustrated room icon
     · Room name
     · Storage used with mini progress bar
     · File count
     · Last modified date
     · 3 recent file thumbnails or icons
   - Smart Clean banner at bottom:
     · "X GB of clutter found — Clean Now"
     · Tap to go to Smart Clean screen
   - FAB to manually browse all raw folders

2. FILE BROWSER SCREEN (Inside a Room)
   - Breadcrumb navigation bar at top showing current path
   - Toggle between grid view and list view
   - Sort options: Name, Size, Date Modified, File Type
   - Filter chip bar: filter by specific file extensions
   - Search bar within current folder
   - File/folder items show:
     · Thumbnail for images and videos
     · Format icon for documents and archives
     · File name, size, date modified
     · Duration for audio and video files
   - Gestures:
     · Right swipe on file — quick share sheet
     · Left swipe on file — quick delete with undo snackbar
     · Long press — enter multi-select mode
   - Multi-select mode:
     · Checkbox appears on each item
     · Bottom action bar appears with:
       Move, Copy, Delete, Share, Compress, Add to Safe
     · Select All option in top bar
   - Empty folder — friendly illustrated empty state
   - Folder creation via top bar plus button

3. FILE PREVIEW SCREEN
   - PDF files:
     · Full PDFRenderer based viewer
     · Page number indicator
     · Pinch to zoom on pages
     · Scroll between pages
     · Open with other apps option
   - Image files:
     · Full screen immersive viewer
     · Pinch to zoom, double tap to zoom
     · Swipe to next/previous image in folder
   - Video files:
     · ExoPlayer full screen player
     · Play, pause, seek bar, volume, fullscreen toggle
     · Video title and duration
   - Audio files:
     · Full screen audio player
     · Waveform visualizer animation
     · Play, pause, seek, next, previous
     · Loop and shuffle toggles
   - Text files:
     · Clean text viewer
     · Syntax highlighting for code files
     · Font size adjustment
   - APK files:
     · App name, package name, version extracted
     · App icon extracted and displayed
     · List of permissions the APK requests
     · Install button with system installer handoff
     · Security warning if from unknown source
   - Unsupported files:
     · File name, type, size, date info card
     · Open With button to launch system chooser
   - All viewers: share, rename, move, delete in top bar

4. SMART CLEAN SCREEN
   - Header showing total recoverable space in large text
   - Animated scanning progress when first opened
   - Categorized clutter cards, each showing:
     · Category icon and name
     · Space recoverable
     · File count
     · Expand to preview files before deleting
   - Clutter categories detected:
     · Duplicate Files — exact hash matches grouped
     · Similar Duplicates — near identical files by name
       and size within 5% tolerance
     · Blurry Photos — ML Kit blur detection score
     · Large Files — files over 50MB listed by size
     · WhatsApp Clutter — media in WhatsApp folders,
       status saves, sent files
     · Old Downloads — files in Downloads not opened
       in 90+ days using last access timestamp
     · Empty Folders — folders with zero contents
     · Residual APKs — APK files of already installed apps
   - Each category expandable to show individual files
     with thumbnails, names, and sizes
   - Select All or individually select files to delete
   - Delete Selected button at bottom with confirmation
   - Undo snackbar for 30 seconds after deletion
   - Re-scan button after cleaning

5. RECENTS SCREEN
   - Vertical timeline of recently accessed files
   - Grouped sections: Today, Yesterday, This Week, Older
   - Each item shows:
     · File thumbnail or format icon
     · File name and type
     · Time or date accessed
     · Size
   - Swipe to remove from recents
   - Tap to reopen file in preview
   - Long press for quick actions: Share, Delete, Move

6. BOOKMARKS SCREEN
   - Grid of pinned folder shortcuts
   - Each bookmark card shows:
     · Custom user assigned color tag
     · Custom user assigned name
     · Folder path
     · File count
   - Drag and drop to reorder bookmarks
   - Long press to edit name, color, or delete bookmark
   - Add bookmark via plus FAB — opens folder picker
   - Default bookmarks pre-added:
     Downloads, Documents, DCIM, WhatsApp

7. SEARCH SCREEN
   - Large prominent search bar at top
   - Gemini AI powered natural language search:
     · "Find my resume" — searches Documents for resume
     · "Large videos from last month" — filters by type,
       size, and date automatically
     · "PDFs I downloaded this week" — interprets intent
     · "WhatsApp images from yesterday" — path + date
   - Below search bar: filter chips
     · File Type: Images, Videos, Audio, Docs, Archives
     · Size: Small under 1MB, Medium, Large over 50MB
     · Date: Today, This Week, This Month, This Year
   - Search results in list view with:
     · File thumbnail or icon
     · Full file path shown below name
     · File size and date
   - Recent searches saved and shown before typing
   - Suggested searches: Large Videos, Recent PDFs,
     Duplicate Files, WhatsApp Media

8. HIDDEN SAFE SCREEN
   - Entry via BiometricPrompt or 6 digit PIN
   - Completely invisible from file browser and recents
   - Files stored in encrypted app private directory
   - Same grid/list view as file browser inside safe
   - Move files in from browser via long press context menu
   - Move files back out option inside safe
   - Auto locks when app goes to background
   - Decoy PIN shows empty safe
   - Safe capacity indicator

9. SETTINGS SCREEN
   - Default view preference: Grid or List
   - Show hidden files toggle
   - Confirm before delete toggle
   - Auto clean reminder frequency
   - Safe PIN change
   - Excluded folders from Smart Clean
   - Storage analysis refresh interval
   - Theme: Light, Dark, Auto
   - About and version info

NAVIGATION:
- Bottom navigation bar with 5 tabs:
  Home, Browse, Clean, Recents, Search
- Bookmarks and Safe accessible from Home screen cards
- Settings via top bar gear icon on Home
- Smooth slide transitions between all screens
- Material Design 3 throughout with dynamic color

VISUAL DESIGN:
- Warm cream and deep forest green color palette
- Each room has unique warm illustrated icon
- Rounded corners on all cards — nothing sharp or cold
- Storage ring chart with smooth animated fill on load
- Room cards with subtle gradient backgrounds
- File thumbnails with rounded corners
- Skeleton shimmer loading states
- Smooth spring animations on all interactions
- Empty states with warm friendly illustrations
- Danger actions: red tint confirmation dialogs
- Success actions: green snackbar confirmations

SMART FEATURES:

Storage Ring Chart:
- Query MediaStore and File System for sizes per category
- Animate ring fill on screen entry using ValueAnimator
- Recalculate on every app foreground resume

Room Size Calculation:
- Background WorkManager task calculates each room size
- Runs on app launch and every 6 hours
- Stores results in Room Database for instant display

Smart Clean Detection:
- Duplicate detection: compute MD5 hash of each file
  and group matching hashes as duplicates
- Similar duplicate: group files with same name pattern
  and size within 5% as near duplicates
- Blurry photo detection: ML Kit image quality analysis
  with blur confidence score threshold of 0.7
- Large files: query all files over 50MB sorted by size
- WhatsApp clutter: scan known WhatsApp directory paths
  for media, statuses, and sent folders
- Old downloads: check last modified timestamp of files
  in Downloads folder older than 90 days
- Empty folders: recursive scan for zero-content folders
- Residual APKs: cross reference installed packages via
  PackageManager against APK files found on storage

Gemini Natural Language Search:
- Send user search query to Gemini API
- Request structured JSON response containing:
  file type filter, size range, date range, keywords,
  folder path hints
- Use extracted parameters to query MediaStore and
  File System with matching filters
- Rank results by relevance and recency
- Cache frequent search patterns in Room Database

File Hashing for Duplicates:
- MD5 hash computed in background coroutine per file
- Hashes stored in Room Database after first computation
- Only rehash files whose modified timestamp has changed
- Group files with identical hashes as duplicate sets

TECHNICAL REQUIREMENTS:
- Language: Kotlin
- Architecture: Clean Architecture with Presentation,
  Domain, and Data layers
- ViewModel, LiveData, StateFlow, Kotlin Coroutines
- Database: Room for bookmarks, recents, file hashes,
  room sizes, safe index, search history
- Storage: Storage Access Framework, MediaStore API,
  Java File API for direct filesystem access
- ML: ML Kit Image Labeling for blurry photo detection
- AI: Gemini API for natural language search parsing
- Video/Audio: ExoPlayer for media playback
- PDF: Android PDFRenderer for document viewing
- Security: BiometricPrompt, EncryptedSharedPreferences
  for PIN, EncryptedFile for safe storage
- Background: WorkManager for storage scanning,
  duplicate hashing, room size calculation
- Compression: ZipOutputStream for compress feature
- UI: Material Design 3, ViewBinding, MotionLayout,
  RecyclerView with GridLayoutManager and
  LinearLayoutManager, ItemTouchHelper for swipe gestures
- Dependency Injection: Hilt
- Min SDK: 26, Target SDK: 34

PERMISSIONS REQUIRED:
- READ_EXTERNAL_STORAGE (SDK 26-32)
- READ_MEDIA_IMAGES (SDK 33+)
- READ_MEDIA_VIDEO (SDK 33+)
- READ_MEDIA_AUDIO (SDK 33+)
- WRITE_EXTERNAL_STORAGE (SDK 26-29)
- MANAGE_EXTERNAL_STORAGE (SDK 30+ for full access)
- USE_BIOMETRIC
- USE_FINGERPRINT
- POST_NOTIFICATIONS
- REQUEST_INSTALL_PACKAGES (for APK installer)

GENERATE ALL FILES INCLUDING:
- MainActivity.kt and all Fragment files
- All ViewModel and Repository classes
- Use Cases for Clean Architecture domain layer
- Room Database, all DAOs, all Entity classes
- MediaStore repository for querying all file types
- File System repository for direct folder traversal
- Gemini API service for natural language search
- ML Kit analyzer for blurry photo detection
- MD5 hash computation utility class
- Storage size calculator utility class
- WhatsApp path detector utility class
- File thumbnail generator utility class
- ZIP compression handler class
- BiometricPrompt handler class
- EncryptedFile safe manager class
- WorkManager Worker classes for all background tasks
- Custom Views: StorageRingChart, WaveformVisualizer,
  RoomCard, BreadcrumbNavigation
- RecyclerView Adapters with DiffUtil for all lists
- ItemTouchHelper for swipe left and right gestures
- AndroidManifest.xml with all permissions and providers
- FileProvider configuration in XML resources
- All XML layout files with Material Design 3
- Navigation graph with all destinations
- Gradle build files with all dependencies
- colors.xml, themes.xml, strings.xml, dimens.xml
- Proguard rules for ML Kit, Gemini, and ExoPlayer

EDGE CASES TO HANDLE:
- No storage permission — clear rationale screen with
  direct link to app settings permission page
- MANAGE_EXTERNAL_STORAGE denied — fall back to
  MediaStore only with limited functionality notice
- Extremely large libraries 100000+ files — paginate
  all lists using Paging 3 library
- File deleted externally while app open — refresh
  gracefully without crash
- Corrupted file — skip in scan with silent error log
- ZIP extraction failure — show clear error message
- APK parse failure — show generic APK info card
- Safe PIN forgotten — offer reset with data loss warning
- Storage completely full — disable move and copy,
  show clear storage full error
- Files being actively written — skip in hash computation
  and retry on next scan cycle
- System folders — detect and warn before deletion
- Read only files — disable write actions gracefully

Follow clean architecture principles, add meaningful
comments throughout all files, ensure the app compiles
and runs without errors on Android SDK 26 and above,
and deliver a product that feels premium, intelligent,
and genuinely useful for everyday storage management.