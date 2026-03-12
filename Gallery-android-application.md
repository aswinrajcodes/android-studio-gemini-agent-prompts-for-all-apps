You are an expert Android developer, UI/UX designer, and
ML engineer. Build a complete, production-ready, visually
stunning Gallery application called "Memoir" in Kotlin
using Android Studio with the following specifications:

CONCEPT:
Memoir transforms a phone gallery from a cold storage grid
into a warm, story-driven experience. Photos are organized
into meaningful moments, places, people, and moods using
AI and ML. The app should feel like a premium, cinematic,
living scrapbook of the user's life — not a utility tool.

SCREENS:

1. HOME — TIMELINE
   - Vertical scrolling timeline of all photos
   - Photos intelligently grouped into "moments" based on
     date, time gaps, and location proximity
   - Each moment has:
     · Auto-generated title e.g. "Beach Trip · June 2024"
     · Auto-extracted mood color from Palette API applied
       as a subtle background gradient per moment card
     · Magazine-style asymmetric photo layout per moment
       (hero photo large, supporting photos small)
     · Location name if available
     · Photo count
   - Sticky "On This Day" card at top of feed showing
     photos from the exact same date in previous years
     with a warm nostalgic visual treatment
   - Smooth infinite scroll with lazy loading
   - FAB to open camera directly

2. MEMORIES SCREEN
   - Horizontally scrollable category chips at top:
     All / Places / People / Seasons / Moods / Events
   - Auto-generated memory albums for each category:
     · Places: grouped by GPS location cluster
       e.g. "Photos in Chennai", "Trip to Mumbai"
     · People: grouped by ML Kit face detection clusters
       e.g. "With Priya", "With Family"
     · Seasons: grouped by date ranges
       e.g. "Monsoon 2024", "Summer 2023"
     · Moods: grouped by ML Kit scene/label detection
       e.g. "Happy Moments", "Calm Days", "Celebrations"
     · Events: auto-detected special occasions
       e.g. "Birthdays", "Outdoor Adventures", "Food"
   - Each memory card shows:
     · Collage thumbnail of top 4 photos
     · Memory title and photo count
     · Mood color accent
   - Tap memory to open Cinematic Slideshow:
     · Full screen Ken Burns effect on each photo
     · Crossfade transitions between photos
     · Auto-generated Gemini AI narration caption per photo
     · Subtle background music option
     · Swipe down to exit

3. PHOTO VIEWER SCREEN
   - Full screen immersive view with hidden system UI
   - Swipe left/right to navigate between photos
   - Pinch to zoom with smooth physics
   - Double tap to zoom in/out
   - Bottom sheet sliding up with photo details:
     · Auto-detected location name from GPS coordinates
     · Formatted date and time
     · Gemini AI generated caption describing the photo
       e.g. "A golden sunset over calm waters"
     · Detected people tags with face thumbnails
     · Personal note field — user can add their own caption
     · Photo metadata: size, resolution, format
   - Top action bar (hidden until tapped):
     · Favourite toggle with animation
     · Share button
     · Edit button
     · Move to vault button
     · Delete button with confirmation
   - Edit Mode (inline):
     · Crop with aspect ratio presets
     · Filters: Warm, Cool, Vivid, Matte, Noir, Fade
     · Adjustments: Brightness, Contrast, Saturation,
       Shadows, Highlights
     · Rotate and flip
     · Save as copy or overwrite original

4. SEARCH SCREEN
   - Large prominent search bar at top
   - Gemini AI powered semantic search:
     · Search by content: "sunset", "food", "beach"
     · Search by people: "with mom", "selfies"
     · Search by place: "Chennai", "home"
     · Search by time: "last summer", "2023", "January"
     · Search by mood: "happy", "calm", "celebrations"
   - Recent searches shown below bar
   - Suggested search chips: Sunsets, Food, Selfies,
     Travel, Family, Pets
   - Results displayed in responsive masonry grid
   - Filter bar: Date Range, Location, People, Type

5. FAVOURITES SCREEN
   - Beautiful masonry grid layout of all starred photos
   - Grouped by auto-detected category with section headers
   - Long press to select multiple and unfavourite
   - Sort by: Date Added, Date Taken, Location

6. HIDDEN VAULT SCREEN
   - Entry requires BiometricPrompt fingerprint or PIN
   - Completely invisible from main gallery and recents
   - Move photos in/out via long press context menu
   - Same masonry grid layout inside vault
   - Auto-lock when app goes to background
   - Decoy PIN option — wrong PIN shows empty vault

7. SETTINGS SCREEN
   - Auto-backup toggle with Google Photos integration
   - Memory generation preferences
   - Face grouping toggle
   - Notification preferences for On This Day
   - Vault PIN change
   - Storage usage stats with visual breakdown
   - Theme toggle: Light / Dark / Auto
   - About section

NAVIGATION:
- Bottom navigation bar with 5 tabs:
  Timeline, Memories, Search, Favourites, Settings
- Shared element transitions on photo open/close
- Full screen photo viewer slides up from grid position
- Material Design 3 with dynamic color theming
- Smooth page transitions throughout

VISUAL DESIGN:
- Dark mode first design with rich deep backgrounds
- Warm amber and soft white accent colors
- Typography: elegant serif for titles, clean sans for body
- Magazine-style asymmetric layouts on timeline
- Generous white/dark space — never cluttered
- Photos always edge-to-edge, never cramped
- Subtle grain texture overlay on memory cards
- Fluid animations on every interaction
- Loading: elegant shimmer skeleton screens
- Empty states: illustrated with warm encouraging messages

SMART FEATURES:

Auto Moment Detection:
- Group photos taken within 1 hour and 1km of each other
  into a single moment using timestamp and GPS metadata
- Generate moment title using location name + date
- Select hero photo as highest quality landscape image

On This Day:
- WorkManager daily task checks for photos matching
  today's date from previous years
- Send warm notification: "3 years ago today..."
- Show at top of timeline with nostalgic amber treatment

AI Captions (Gemini):
- On photo open, send image to Gemini API
- Request a single warm, human, descriptive sentence
- Cache caption in Room Database after first generation
- Show loading shimmer while generating

Semantic Search (Gemini):
- On search query, use Gemini to extract intent and labels
- Match against ML Kit labels stored per photo in Room
- Return ranked results by relevance score

Face Grouping (ML Kit):
- Run face detection on all photos in background
- Cluster similar faces using embedding similarity
- Allow user to name each face cluster
- WorkManager processes new photos automatically

Mood Detection (ML Kit + Palette):
- ML Kit image labeling detects scene type per photo
- Palette API extracts dominant color per photo
- Combine to assign mood tag: Happy, Calm, Adventure etc
- Store mood tags in Room for filtering and grouping

TECHNICAL REQUIREMENTS:
- Language: Kotlin
- Architecture: Clean Architecture — Presentation,
  Domain, Data layers
- ViewModel, LiveData, StateFlow, Coroutines
- Database: Room for captions, notes, favourites,
  vault list, face clusters, mood tags, moment data
- Media: MediaStore API for reading all device photos
- ML: ML Kit Face Detection, Image Labeling,
  Object Detection
- AI: Gemini API for captions and semantic search
- Images: Coil with memory and disk caching
- Video: ExoPlayer for video playback
- Colors: Palette API for mood color extraction
- Background: WorkManager for moment generation,
  face clustering, On This Day notifications
- Security: BiometricPrompt, EncryptedSharedPreferences
  for vault PIN storage
- UI: Material Design 3, ViewBinding, MotionLayout,
  RecyclerView with StaggeredGridLayoutManager
- Dependency Injection: Hilt
- Min SDK: 26, Target SDK: 34

PERMISSIONS REQUIRED:
- READ_MEDIA_IMAGES
- READ_MEDIA_VIDEO
- READ_MEDIA_VISUAL_USER_SELECTED
- ACCESS_MEDIA_LOCATION
- USE_BIOMETRIC
- USE_FINGERPRINT
- POST_NOTIFICATIONS
- CAMERA (for FAB camera shortcut)

GENERATE ALL FILES INCLUDING:
- MainActivity.kt and all Fragment files
- All ViewModel and Repository classes
- Use Cases for Clean Architecture domain layer
- Room Database, all DAOs, all Entity classes
- MediaStore repository for reading device photos
- Gemini API service class with caption and search calls
- ML Kit analyzer classes for face, label, mood detection
- Palette extractor utility class
- Moment generation algorithm class
- WorkManager Worker classes for all background tasks
- BiometricPrompt handler class
- Custom Views: MasonryGridLayout, MomentCardView,
  CircularFaceView, CinematicSlideshowView
- RecyclerView Adapters with DiffUtil for all lists
- AndroidManifest.xml with all permissions
- All XML layout files with Material Design 3
- Navigation graph with shared element transitions
- Gradle build files with all dependencies
- colors.xml, themes.xml, strings.xml, dimens.xml
- Proguard rules for ML Kit and Gemini

EDGE CASES TO HANDLE:
- No photos on device — warm illustrated empty state
- Photos with no GPS — group by time only, no location
- No faces detected — hide people memory category
- Gemini API failure — show placeholder caption gracefully
- Large photo libraries 10000+ — paginate with Paging 3
- Permission denied — clear rationale with settings link
- Vault empty — encouraging message to add private photos
- Low storage — warn before saving edits
- Video files — show play button overlay on thumbnails
- Corrupt or unreadable photo — skip gracefully with log

Follow clean architecture principles, add meaningful
comments throughout all files, ensure the app compiles
and runs without errors on Android SDK 26 and above,
and deliver a product that feels genuinely premium,
emotionally resonant, and delightful to use every day.