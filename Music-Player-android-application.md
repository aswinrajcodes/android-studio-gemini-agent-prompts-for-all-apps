You are an expert Android developer, audio engineer,
and creative UI/UX designer. Build a complete,
production-ready, visually stunning Music Player
application called "Pulse" in Kotlin using Android
Studio with the following specifications:

CONCEPT:
Pulse transforms music listening from a passive
background activity into a living, breathing, emotional
experience. The app visually responds to every beat,
understands the user's mood and time of day, generates
intelligent playlists using AI, and grows smarter about
taste over time. Every screen should feel alive, warm,
and deeply personal — like the music is painting the
world around you as it plays.

SCREENS:

1. DISCOVERY HOME SCREEN
   - Top greeting card that changes by time of day:
     · 5am-11am: "Good Morning — your wake up mix"
     · 11am-2pm: "Afternoon boost — energy up"
     · 2pm-6pm: "Focus time — deep concentration mix"
     · 6pm-9pm: "Evening unwind — calm your day"
     · 9pm-12am: "Night mode — late night deep listen"
     · 12am-5am: "Still awake — midnight sessions"
     · Greeting card has blurred album art background
       from most recently played song
     · Tap greeting card to instantly play suggested mix
   - Mood Selector horizontal scroll below greeting:
     · 8 mood chips with emoji and gradient colors:
       😊 Happy — warm yellow gradient
       😌 Calm — soft blue gradient
       ⚡ Energetic — electric orange gradient
       😢 Melancholy — deep purple gradient
       🎯 Focus — clean green gradient
       🌙 Sleep — midnight navy gradient
       💪 Workout — bold red gradient
       🎉 Party — rainbow gradient
     · Tap mood chip to instantly generate and play
       AI curated playlist for that mood
     · Selected mood chip expands with glow animation
   - Recently Played section:
     · Horizontal scroll of album art cards
     · Each card: album art, title, artist
     · Long press for quick actions
   - Top Artists section:
     · Horizontal scroll of circular artist avatars
       with auto generated colorful initials
     · Tap artist to see all their songs
   - AI Generated Playlists section:
     · Vertical list of smart playlist cards
     · Each card has gradient background and icon:
       "Your Monday Morning Mix"
       "Songs You Haven't Heard in 30 Days"
       "Hidden Gems in Your Library"
       "Most Played This Month"
       "Discover Your Decade" based on birth year
       "Late Night Deep Cuts"
     · Tap to open and play playlist
     · Refresh button regenerates all AI playlists
   - Mini player bar always visible at bottom
     when music is playing

2. NOW PLAYING UNIVERSE SCREEN
   - Full screen immersive experience
   - Background layer: dynamic fluid simulation
     · Palette API extracts 3 dominant colors from
       album art on every track change
     · Fluid simulation morphs between extracted colors
     · Simulation responds to audio frequency data:
       Bass frequencies cause large slow waves
       Mid frequencies cause medium ripples
       Treble frequencies cause fast small sparks
     · Implemented using OpenGL ES 2.0 fragment shader
     · Fluid simulation runs at 60fps on GL thread
   - Center layer: floating album art orb
     · Album art displayed as circular bitmap
     · Outer glow ring pulses with detected beat:
       Ring scales from 1.0x to 1.15x on beat hit
       Returns to 1.0x with spring animation
     · Orb slowly rotates 360 degrees over 30 seconds
       using continuous rotation animator
     · Shadow depth beneath orb for 3D effect
     · Tap orb to toggle lyrics overlay
   - Beat detection layer:
     · Android Visualizer API captures audio FFT data
     · Beat detected when bass band energy exceeds
       rolling average by threshold factor of 1.5
     · On beat detection: shockwave ring expands from
       orb center and fades out over 400ms
       Multiple rings can be active simultaneously
     · Particle system: 20 particles emit from orb
       on strong beats traveling outward and fading
   - Lyrics overlay layer when enabled:
     · Current lyric line: large centered white text
       with soft drop shadow
     · Previous line: 60% opacity above
     · Next line: 60% opacity below
     · Lines smoothly cross fade on lyric change
     · Background darkens slightly when lyrics showing
   - Bottom control strip:
     · Song title scrolling marquee if text overflows
     · Artist name below title
     · Waveform progress bar:
       Shows audio waveform visualization of full song
       Playback position indicator scrubs along waveform
       Tap anywhere on waveform to seek
     · Time elapsed left, time remaining right
     · Controls row: Previous, Play/Pause, Next
       with large touch targets and haptic feedback
     · Secondary controls: Shuffle, Repeat, Heart,
       Queue, Equalizer shortcut icons
     · Heart button: tap triggers particle explosion
       animation in extracted album art colors
   - Swipe album art left to skip to next track
   - Swipe album art right to go to previous track
   - Swipe down to minimize to mini player
   - Pinch on background to change visual style:
     · Fluid, Particles, Waveform, Spectrum, Minimal

3. MINI PLAYER BAR
   - Persistent bar at bottom of all non-player screens
   - Height: 64dp with 8dp corner radius
   - Background: blurred frosted glass effect with
     dominant color from current album art tinted
   - Left: small circular album art thumbnail
   - Center: song title and artist in two lines
   - Right: Previous, Play/Pause, Next compact buttons
   - Progress line at very bottom of bar showing
     playback position as thin colored strip
   - Tap anywhere on bar to expand to full player
   - Swipe up to expand to full player
   - Swipe left to skip to next track
   - Swipe right to go to previous track

4. LIBRARY SCREEN
   - Top tab bar: Songs, Albums, Artists,
     Playlists, Folders, Genres
   - SONGS TAB:
     · Search bar at top with real time filtering
     · Sort selector: A-Z, Z-A, Recently Added,
       Most Played, Duration, File Size
     · Alphabetical index sidebar for fast scroll
     · Each song item:
       - Album art thumbnail 48dp rounded
       - Song title bold
       - Artist name and album name secondary
       - Duration right aligned
       - Heart icon filled if favourited
       - Now playing indicator: animated bars icon
         if this song is currently playing
     · Long press song context menu:
       Play Next, Add to Queue, Add to Playlist,
       Go to Album, Go to Artist, Share, Info,
       Set as Ringtone, Delete from Device
   - ALBUMS TAB:
     · Responsive grid: 2 columns portrait,
       4 columns landscape
     · Each album card: album art with rounded corners
       album title, artist name, track count, year
     · Tap album to open album detail screen:
       - Large album art header with blur parallax
       - Album info: artist, year, track count,
         total duration, genre
       - Track listing with track numbers
       - Play All and Shuffle buttons
       - Add all to playlist option
   - ARTISTS TAB:
     · List of all artists sorted alphabetically
     · Each artist: circular avatar with initials,
       artist name, album count, song count
     · Tap artist to open artist detail screen:
       - Artist name header with dominant color
       - Albums grid for this artist
       - All songs list for this artist
       - Play All and Shuffle All buttons
   - PLAYLISTS TAB:
     · Grid of playlist cards
     · Each card: collage of 4 album arts,
       playlist name, song count, total duration
     · Create New Playlist FAB
     · AI Generated playlists marked with sparkle icon
     · Tap playlist to open playlist detail:
       - Play All, Shuffle, Edit, Delete options
       - Song list with drag handle to reorder
       - Swipe song left to remove from playlist
       - Add more songs button
   - FOLDERS TAB:
     · File system tree of music containing folders
     · Each folder: folder icon, path, song count
     · Tap folder to browse songs inside
   - GENRES TAB:
     · Grid of genre cards with gradient backgrounds
     · Extracted from song metadata ID3 tags
     · Tap genre to see all songs in that genre

5. AI MOOD PLAYLIST SCREEN
   - Opens when mood chip tapped on home screen
   - Full screen with selected mood gradient background
   - Mood icon large and centered at top with name
   - Generating animation: pulsing orb while AI works
   - Generation process shown step by step:
     · "Analyzing your library tempo..."
     · "Matching song energy to your mood..."
     · "Weighing your recent favorites..."
     · "Building your perfect playlist..."
   - Generated playlist appears with staggered
     animation, cards sliding in from bottom:
     · Each song card shows:
       - Album art thumbnail
       - Song title and artist
       - BPM badge
       - AI reason chip: "High energy match"
         "You loved this last week"
         "Perfect tempo for this mood"
         "Minor key — matches melancholy"
         "Your top artist this month"
   - Play All button at top with large mood gradient
   - Shuffle Play button alongside
   - Regenerate button for completely fresh selection
   - Save as Playlist button with name input dialog
   - Edit mode: swipe to remove individual songs
   - Add more songs: search to manually add

6. LYRICS SCREEN
   - Full screen dedicated lyrics view
   - Background: heavily blurred album art
   - Dark overlay for text readability
   - Lyrics display:
     · All lines listed vertically
     · Current line: large 22sp bold white centered
       with color matching album art accent
     · Adjacent lines: 16sp 70% opacity white
     · Further lines: 14sp 40% opacity white
     · Smooth scroll animation follows playback
     · Current line has subtle highlight background
   - Tap any lyric line to seek song to that timestamp
   - Manual scroll: pauses auto scroll for 3 seconds
     then resumes following playback position
   - Edit button: opens lyrics editor
     · Line by line editor with timestamp per line
     · Import from text file option
     · Save edited lyrics embedded in audio file
       using ID3 tag writer
   - Source indicator: Embedded, Online, or Manual
   - Share lyrics as image card option

7. EQUALIZER SCREEN
   - Opens as bottom sheet or full screen
   - 10 band EQ with frequencies:
     31Hz, 62Hz, 125Hz, 250Hz, 500Hz,
     1kHz, 2kHz, 4kHz, 8kHz, 16kHz
   - Each band:
     · Vertical draggable slider bar
     · Frequency label below
     · dB value above: range -15dB to +15dB
     · Bar color changes from blue (cut) to
       red (boost) based on value
   - EQ curve visualization:
     · Smooth bezier curve connecting all band values
     · Updates in real time as sliders move
     · Drawn on canvas above slider bars
   - Presets horizontal scroll at top:
     Flat, Bass Boost, Treble Boost, Pop, Rock,
     Jazz, Classical, Electronic, Hip Hop,
     Vocal Boost, Bass Reducer, Custom
   - Selecting preset animates sliders to new values
   - Effects section below EQ:
     · Bass Boost: 0 to 100% intensity slider
     · Virtualizer: 0 to 100% spatial width slider
     · Reverb preset selector:
       None, Small Room, Medium Room, Large Hall,
       Cathedral, Plate, Spring
     · Loudness Enhancer: 0 to 1000mB slider
   - Custom preset management:
     · Save Current as Custom: name input dialog
     · Delete custom preset option
     · Export presets to file
   - Per song EQ memory toggle:
     · When on: remembers EQ setting per song
     · Auto switches EQ when song changes
   - Enable/Disable EQ master toggle at top

8. STATS SCREEN
   - Header: "Your Music DNA" with week/month toggle
   - Total listening time: large display
     "You listened for 14 hours 32 minutes this week"
   - Top 5 Songs card:
     · Ranked list with play count badges
     · Progress bar showing relative play frequency
     · Album art thumbnail per song
   - Top 5 Artists card:
     · Ranked list with total listen time per artist
     · Circular artist avatar with color initials
   - Listening Heatmap:
     · 7 day x 24 hour grid showing listening intensity
     · Color coded from light to dark by duration
     · Shows your peak listening hours visually
   - Mood Breakdown donut chart:
     · Segments per mood category
     · Percentage and hours per mood
     · Animated draw on screen entry
   - BPM Profile card:
     · Average BPM of songs listened to
     · BPM distribution bar chart
     · "You prefer energetic music at 128 BPM average"
   - Genre Breakdown horizontal bar chart:
     · Top 5 genres with percentage bars
     · Color coded per genre
   - Listening Streak:
     · Days in a row with music playback
     · Calendar view showing streak days
     · "7 day streak — keep it going!"
   - Decade Breakdown:
     · Pie chart of music by release decade
     · "You love 90s music — 34% of your listening"
   - Share Stats Card:
     · Generates stylish shareable image of top stats
     · Custom gradient background with stats overlay
     · Share via standard Android share sheet

9. SLEEP TIMER SCREEN
   - Opens as bottom sheet from Now Playing
   - Preset buttons: 15, 30, 45, 60, 90 minutes
   - Custom time picker: minute wheel selector
   - End of current song option toggle
   - Fade out option:
     · Toggle to enable gradual fade
     · Fade duration selector: 30s, 60s, 120s
     · Volume animates from 100% to 0% over
       selected fade duration before stopping
   - Active timer shows countdown in bottom sheet
     and as small badge on Now Playing screen
   - Extend timer: +15 minutes button when active
   - Cancel timer button when active
   - Timer survives app background and device sleep

10. SETTINGS SCREEN
    - Playback section:
      · Crossfade duration: 0 to 12 seconds slider
        with live preview of crossfade effect
      · Gapless playback toggle
      · Audio normalization: Off, Track, Album
      · Playback speed: 0.5x to 2.0x selector
      · Skip silence toggle
      · High quality audio output toggle
      · Bluetooth codec preference:
        Auto, SBC, AAC, aptX, aptX HD, LDAC
    - Library section:
      · Scan for new music manual button
      · Auto scan on app launch toggle
      · Excluded folders list with add/remove
      · Minimum song duration filter: 30s default
      · Show album art from embedded tags toggle
      · Download missing album art toggle
    - Appearance section:
      · Theme: Light, Dark, Auto, AMOLED Black
      · Now Playing visual style:
        Fluid Universe, Classic Art, Minimal,
        Spectrum Bars, Waveform, Particles
      · Accent color picker with 12 color options
      · Album art corner radius slider
      · Font size: Small, Medium, Large
    - Lyrics section:
      · Auto fetch lyrics toggle
      · Lyrics font size slider
      · Lyrics display style: Centered, Left aligned
    - Notifications section:
      · Media notification style: Compact, Expanded
      · Lock screen controls toggle
      · Show album art in notification toggle
    - Advanced section:
      · Audio session ID display for debugging
      · Clear play history option
      · Clear lyrics cache option
      · Export library data to JSON
      · Import library data from JSON
      · Reset all settings option
    - About section with version and credits

NAVIGATION:
- Bottom navigation bar with 5 tabs:
  Home, Library, Search, Stats, Settings
- Now Playing expands from mini player via swipe up
- Mood playlists open as new screen over home
- Lyrics, Equalizer, Sleep Timer as bottom sheets
  or full screens based on context
- Smooth shared element transitions throughout
- Material Design 3 with dynamic color theming

VISUAL DESIGN:
- AMOLED black as primary background color
- Album art colors dynamically theme entire app
  using Palette API on every track change
- Dominant color: primary accent throughout UI
- Vibrant color: highlights and active states
- Muted color: backgrounds and surfaces
- Typography:
  · Display: elegant rounded sans serif for titles
  · Body: clean readable sans serif for lists
  · Mono: fixed width for time and BPM values
- Album art always displayed with rounded corners 16dp
- Glassmorphism effect on mini player and overlays
- Smooth spring animations on all interactions
- Music reactive: UI elements pulse with detected beat
- Skeleton shimmer loading for library and home feed
- Empty states: illustrated with warm encouragement
- Haptic feedback on every play pause skip action
- Ripple effects on all tappable elements

SMART FEATURES:

Beat Detection Engine:
- Android Visualizer API captures 1024 point FFT
- FFT data processed every 50ms on audio thread
- Bass band: sum energy of bins 1-10 (20Hz-200Hz)
- Beat detected when bass energy exceeds:
  rolling 43 frame average multiplied by 1.5
- Beat event fired to UI thread via StateFlow
- UI subscribes to beat events for animations
- Beat sensitivity configurable in settings

Fluid Simulation:
- OpenGL ES 2.0 GLSurfaceView as background layer
- Fragment shader implements Jos Stam fluid simulation
- Velocity field updated on beat events:
  Strong beats inject velocity at random positions
- Color field updated on track change:
  Interpolates between 3 Palette extracted colors
- Simulation runs at 60fps on dedicated GL thread
- Simulation resolution: 128x128 internal grid
  upscaled to full screen with bilinear filtering
- Fallback to Canvas based animation on older devices

Palette Color Extraction:
- On every track change extract album art bitmap
- Palette.from(bitmap).generate() async call
- Extract: dominant, vibrant, darkVibrant,
  lightVibrant, muted, darkMuted swatches
- Apply colors to:
  · Fluid simulation color field
  · Mini player background tint
  · Progress bar color
  · Heart button particle color
  · Mood chip selected state
  · Genre card gradient
- Animate color transitions over 800ms using
  ValueAnimator on all affected UI elements
- Cache palette results per album art in Room

AI Mood Playlist Generation:
- User selects mood from 8 options
- For each song in library extract features:
  · BPM: computed from audio analysis or ID3 tag
  · Key and mode: major or minor from audio analysis
  · Energy: RMS amplitude average of song
  · Genre: from ID3 genre tag
  · Play count: from Room Database
  · Last played date: from Room Database
  · User rating: heart status from Room Database
- Send feature summary to Gemini API with prompt:
  "Given these songs with features [JSON array],
  select the 20 best songs for a [mood] playlist.
  For each selected song explain in under 8 words
  why it matches this mood. Return JSON array of
  song IDs with reasoning strings."
- Parse JSON response and map to Song entities
- Display with reasoning chips per song
- Cache generated playlist in Room for 24 hours

Listening Stats Computation:
- PlayEvent entity recorded to Room on every:
  · Song play start with timestamp
  · Song play end with duration played
  · Skip events with position skipped from
- Stats queries run as Room database aggregations:
  · Total time: SUM of duration_played per period
  · Top songs: COUNT plays GROUP BY song_id
  · Top artists: SUM duration GROUP BY artist_id
  · Heatmap: COUNT plays GROUP BY hour and day
  · BPM average: AVG bpm JOIN songs on play events
  · Mood breakdown: GROUP BY mood_category
- Stats computed on background coroutine dispatcher
- Results cached in StateFlow for instant display

Smart Shuffle Algorithm:
- Standard random shuffle as base
- Weighted by recency: songs not played in 7 days
  get 2x weight in shuffle selection
- Weighted by mood match: if mood selected songs
  matching mood get 3x weight
- Exclude recently played: songs played in last
  30 minutes excluded from shuffle pool
- Artist balance: same artist not repeated within
  5 consecutive shuffle selections
- User can disable smart shuffle for pure random

Auto Library Scanner:
- WorkManager periodic task every 6 hours
- MediaStore query for all audio files on device
- Compare results against Room song database
- Insert new songs found since last scan
- Mark removed songs as unavailable
- Extract metadata: title, artist, album, duration,
  BPM if available, genre, year, track number
- Extract embedded album art and cache to disk
- Notify user of new songs found via notification

TECHNICAL REQUIREMENTS:
- Language: Kotlin
- Architecture: Clean Architecture with Presentation,
  Domain, and Data layers
- ViewModel, LiveData, StateFlow, Kotlin Coroutines
- Audio Playback: ExoPlayer with MediaSession for
  system integration, lock screen, and Android Auto
- Audio Analysis: Android Visualizer API for FFT
  and waveform data for beat detection
- Equalizer: Android AudioEffect, Equalizer,
  BassBoost, Virtualizer, PresetReverb,
  LoudnessEnhancer system audio effects
- Visualization: OpenGL ES 2.0 GLSurfaceView for
  fluid simulation, Canvas for waveform and spectrum
- Colors: Palette API for album art color extraction
- AI: Gemini API for mood playlists, smart insights,
  listening personality analysis
- Media: MediaStore for library scanning,
  MediaMetadataRetriever for tag extraction and
  embedded album art extraction
- Lyrics: ID3 tag reading and writing using
  JAudioTagger library for embedded lyrics
- Database: Room for songs, albums, artists,
  playlists, play events, stats, palette cache,
  lyrics cache, AI playlist cache, settings
- Background: WorkManager for library scanning,
  AI playlist pre-generation, stats computation
- Service: MediaBrowserServiceCompat as foreground
  service for background playback with persistent
  notification and media controls
- Notification: MediaStyle notification with
  album art, track info, and playback controls
- Dependency Injection: Hilt
- Min SDK: 26, Target SDK: 34

PERMISSIONS REQUIRED:
- READ_MEDIA_AUDIO (SDK 33+)
- READ_EXTERNAL_STORAGE (SDK 26-32)
- READ_MEDIA_IMAGES (for album art)
- FOREGROUND_SERVICE
- FOREGROUND_SERVICE_MEDIA_PLAYBACK
- WAKE_LOCK (keep CPU awake during playback)
- RECEIVE_BOOT_COMPLETED (restart service after boot)
- MODIFY_AUDIO_SETTINGS (for equalizer)
- POST_NOTIFICATIONS
- INTERNET (for Gemini API)
- VIBRATE

GENERATE ALL FILES INCLUDING:
- MainActivity.kt as single activity host
- All Fragment files for every screen
- All ViewModel and Repository classes
- Use Cases for Clean Architecture domain layer
- Room Database with all DAOs and Entity classes:
  SongEntity, AlbumEntity, ArtistEntity,
  PlaylistEntity, PlaylistSongCrossRef,
  PlayEventEntity, LyricsEntity, PaletteEntity,
  AIPlaylistEntity, SettingsEntity
- MediaStore scanner repository class
- MediaMetadataRetriever wrapper class
- ExoPlayer manager class with queue management
- MediaBrowserServiceCompat playback service
- MediaSession callback handler class
- Android Visualizer wrapper class with
  FFT processing and beat detection algorithm
- Beat detector class with rolling average logic
- OpenGL ES fluid simulation renderer class
  with complete fragment and vertex shaders
- Particle system renderer class using Canvas
- Waveform renderer class using Canvas
- Spectrum bars renderer class using Canvas
- Palette extractor and cache manager class
- Gemini API service for mood playlists and insights
- Smart shuffle algorithm class
- Listening stats aggregator class
- BPM analyzer class using audio beat detection
- Sleep timer manager class with fade out handler
- Lyrics parser class for ID3 LRC format
- JAudioTagger wrapper for reading and writing
  lyrics and metadata to audio files
- Android AudioEffect equalizer manager class
- WorkManager Workers for library scan,
  AI playlist generation, stats computation
- Custom Views:
  FluidSimulationView using GLSurfaceView,
  BeatOrbView, WaveformProgressBar,
  SpectrumBarsView, ParticleEmitterView,
  AlbumArtOrbView, LyricsScrollView,
  MoodChipView, StatDonutChart,
  ListeningHeatmapView, EQCurveView,
  EQSliderView, MiniPlayerBar
- RecyclerView Adapters with DiffUtil for all lists
- ItemTouchHelper for playlist reorder drag
- Notification builder with MediaStyle
- Lock screen controls handler
- AndroidManifest.xml with all permissions,
  service declarations, and boot receiver
- All XML layout files with Material Design 3
- Navigation graph with all destinations
- Gradle build files with all dependencies
- colors.xml, themes.xml, strings.xml, dimens.xml
- Proguard rules for ExoPlayer, JAudioTagger,
  ML Kit, and Gemini API

EDGE CASES TO HANDLE:
- No audio files on device — warm illustrated
  empty state with instructions to add music
- Audio permission denied — clear rationale screen
  with direct settings link for permission grant
- Corrupt audio file — skip in library scan with
  error logged, never crash on playback attempt
- Missing album art — generate colorful gradient
  placeholder using artist name hash for color
- Very large library 50000+ songs — paginate all
  lists using Paging 3 for smooth performance
- Audio focus interruption — phone call pauses music
  with auto resume after call ends via AudioFocus
- Bluetooth device disconnected during playback —
  pause music immediately, notify user, resume
  option shown in notification
- Headphone unplugged during playback — pause
  immediately following Android audio becoming noisy
  broadcast standard behavior
- ExoPlayer error on file — skip to next song
  automatically after showing brief error snackbar
- Visualizer permission on some devices — gracefully
  fall back to non-reactive animation mode
- OpenGL ES not supported — fall back to Canvas
  based fluid animation using interpolated colors
- Sleep timer expires during song — respect fade out
  setting and stop cleanly at end of fade
- App killed by system — MediaBrowserService
  maintains playback state and resumes correctly
- Equalizer not supported on device — hide EQ
  screen entry point with tooltip explanation
- JAudioTagger write failure on read only storage —
  store lyrics in Room database as fallback
- AI playlist generation timeout — show partial
  results with retry option for remaining songs
- Very short songs under 10 seconds — exclude from
  stats computation to avoid skewing averages
- Android Auto integration — ensure MediaSession
  exposes correct metadata and browse tree structure

Follow clean architecture principles, add meaningful
comments throughout all files, ensure the app
compiles and runs without errors on Android SDK 26
and above, and deliver a product that makes music
feel alive — a deeply personal, emotionally
intelligent, visually extraordinary experience that
users will open just to watch and feel, not only
to listen.