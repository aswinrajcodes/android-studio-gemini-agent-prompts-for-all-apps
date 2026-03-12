================================================================
   FM RADIO APP — HOW TO PROMPT AN AI TO BUILD IT
   Complete Prompting Guide for Android Development
================================================================

----------------------------------------------------------------
STEP 1 — MASTER SYSTEM PROMPT (Set this once at the start)
----------------------------------------------------------------

"You are an expert Android developer specializing in Kotlin,
Jetpack Compose, Media3/ExoPlayer, and clean architecture.
You follow MVVM + Clean Architecture patterns, use Hilt for DI,
Room for local storage, Retrofit for networking, and Material 3
for UI design.

Rules:
- Always write production-ready Kotlin code
- Use Media3 (not the old MediaPlayer API)
- Handle background playback via MediaSessionService
- Include error handling and loading states in every function
- Add KDoc comments to all public classes and functions
- Follow single responsibility principle
- Never block the main thread"


----------------------------------------------------------------
STEP 2 — PROJECT SETUP PROMPT
----------------------------------------------------------------

"Set up a new Android project for an FM Radio app with the
following Gradle dependencies:

- Jetpack Compose (BOM latest)
- Media3 ExoPlayer + MediaSession + UI
- Hilt (dependency injection)
- Retrofit + OkHttp + Gson (networking)
- Room (local database)
- Coil (image loading for station logos)
- Navigation Compose
- Kotlin Coroutines + Flow
- DataStore Preferences

Provide:
1. build.gradle (app level) with all dependencies
2. The Hilt Application class
3. Base folder structure following Clean Architecture:
   - data/ (api, db, repository impl)
   - domain/ (models, repository interfaces, usecases)
   - presentation/ (screens, viewmodels, components)
   - di/ (Hilt modules)"


----------------------------------------------------------------
STEP 3 — DATA LAYER PROMPTS
----------------------------------------------------------------

--- 3A. API Model & Retrofit Interface ---

"Create a Retrofit interface for the Radio Browser API
(https://de1.api.radio-browser.info) with these endpoints:

- GET /json/stations/topclick/{limit} — top stations
- GET /json/stations/byname/{name} — search by name
- GET /json/stations/bycountry/{country} — by country
- GET /json/tags — get all genres/tags
- GET /json/stations/bytag/{tag} — stations by genre

Create:
1. RadioStation data class with fields:
   stationuuid, name, url, url_resolved, favicon,
   country, countrycode, tags, votes, clickcount, codec, bitrate
2. RetrofitApiService interface with all endpoints
3. NetworkModule (Hilt) providing Retrofit and ApiService
4. Return type: List<RadioStation> wrapped in Result<>"


--- 3B. Room Database ---

"Create a Room database for the FM Radio app:

Entities needed:
1. FavoriteStation — saved favorite stations
   (id, stationuuid, name, url, favicon, country, tags, savedAt)
2. RecentStation — recently played history
   (id, stationuuid, name, url, favicon, playedAt)

Provide:
- Entity data classes with @Entity annotations
- DAOs with Flow return types for reactive updates
  - FavoriteDao: insert, delete, getAll, isFavorite(uuid)
  - RecentDao: insert, getRecent(limit), deleteOldest()
- RadioDatabase class (@Database)
- DatabaseModule (Hilt) providing the database and DAOs"


--- 3C. Repository ---

"Create a StationRepository using the previously defined
RadioApiService, FavoriteDao, and RecentDao.

Repository should expose:
- getTopStations(limit: Int): Flow<Result<List<RadioStation>>>
- searchStations(query: String): Flow<Result<List<RadioStation>>>
- getStationsByCountry(country: String): Flow<Result<List<RadioStation>>>
- getStationsByGenre(genre: String): Flow<Result<List<RadioStation>>>
- getFavorites(): Flow<List<FavoriteStation>>
- toggleFavorite(station: RadioStation)
- getRecentStations(): Flow<List<RecentStation>>
- addToRecent(station: RadioStation)

Use a sealed class ApiResult<T> for success/error/loading states.
Implement proper error handling for network failures."


----------------------------------------------------------------
STEP 4 — MEDIA PLAYER SERVICE PROMPT
----------------------------------------------------------------

"Create a MediaSessionService for background FM radio streaming
using Media3 (androidx.media3).

Requirements:
- Class: RadioPlayerService extending MediaSessionService
- Uses ExoPlayer internally
- Exposes MediaSession for system integration
- Handles:
  - play(streamUrl: String, stationName: String, artworkUrl: String)
  - pause() / resume()
  - stop()
  - setVolume(level: Float)
- Shows a persistent notification with:
  - Station name and logo
  - Play/Pause button
  - Stop button
- Auto-reconnects on network interruption (retry logic)
- Registers in AndroidManifest.xml with correct intent filters

Also provide:
- RadioPlayerController class for UI to communicate with service
- MediaControllerCallback for observing playback state in ViewModel"


----------------------------------------------------------------
STEP 5 — DOMAIN LAYER PROMPTS
----------------------------------------------------------------

"Create Use Cases for the FM Radio app following Clean Architecture.
Each use case is a single class with an invoke() operator.

Use Cases needed:
1. GetTopStationsUseCase — fetches trending stations
2. SearchStationsUseCase — searches with debounce logic
3. GetFavoriteStationsUseCase — gets saved favorites
4. ToggleFavoriteUseCase — add/remove favorite
5. GetRecentStationsUseCase — gets play history
6. GetStationsByGenreUseCase — genre filtering
7. GetCountriesUseCase — fetches available countries

Each should:
- Inject StationRepository via constructor
- Return Flow or suspend function
- Have no Android framework dependencies
- Include input validation where needed"


----------------------------------------------------------------
STEP 6 — VIEWMODEL PROMPTS
----------------------------------------------------------------

--- 6A. Player ViewModel ---

"Create a RadioPlayerViewModel using Hilt that:
- Connects to RadioPlayerService via MediaController
- Exposes StateFlow for:
  - playerState: PlayerState (IDLE, BUFFERING, PLAYING, PAUSED, ERROR)
  - currentStation: RadioStation?
  - volume: Float
  - errorMessage: String?
- Functions:
  - playStation(station: RadioStation)
  - togglePlayPause()
  - stopPlayback()
  - setVolume(level: Float)
- Handles service lifecycle (bind/unbind)
- Saves last played station to DataStore"


--- 6B. Discovery ViewModel ---

"Create a DiscoverViewModel using Hilt that:
- Injects GetTopStationsUseCase, SearchStationsUseCase,
  GetStationsByGenreUseCase, GetCountriesUseCase
- Exposes StateFlow<DiscoverUiState> containing:
  - topStations: List<RadioStation>
  - searchResults: List<RadioStation>
  - selectedGenre: String?
  - genres: List<String>
  - isLoading: Boolean
  - error: String?
- Functions:
  - loadTopStations()
  - onSearchQueryChanged(query: String) — with 300ms debounce
  - onGenreSelected(genre: String)
  - onCountrySelected(country: String)
  - refresh()"


----------------------------------------------------------------
STEP 7 — UI / COMPOSE SCREENS PROMPTS
----------------------------------------------------------------

--- 7A. Now Playing Screen ---

"Create a NowPlayingScreen in Jetpack Compose that:

Layout (bottom sheet style or full screen):
- Station logo (Coil AsyncImage, circular, with shimmer loading)
- Station name (large bold text)
- Genre + Country (subtitle)
- Animated equalizer bars (custom Canvas animation when playing)
- Play/Pause button (large, centered)
- Volume slider (Material3 Slider)
- Favorite button (heart icon, toggles red when saved)
- Share button
- Buffering indicator (CircularProgressIndicator overlay)

Connects to:
- RadioPlayerViewModel for playback state
- FavoritesViewModel for favorite toggle

Use Material3 components and animate transitions between states."


--- 7B. Station List / Discovery Screen ---

"Create a DiscoverScreen in Jetpack Compose:

Components:
- Search bar at top (SearchBar composable, always visible)
- Horizontal scrollable genre filter chips below search
- LazyColumn of StationCard composables
- Each StationCard shows:
  - Station favicon/logo (AsyncImage with placeholder)
  - Station name
  - Country flag emoji + country name
  - Bitrate badge (e.g. '128kbps')
  - Play button on the right
- Pull-to-refresh (SwipeRefresh)
- Empty state illustration + message
- Error state with retry button
- Loading shimmer skeleton for initial load

Clicking a station calls viewModel.playStation(station)"


--- 7C. Favorites Screen ---

"Create a FavoritesScreen in Jetpack Compose:

- LazyColumn of saved favorite stations
- Each item: same StationCard layout as DiscoverScreen
- Swipe-to-delete with undo Snackbar
- Empty state: illustration + 'No favorites yet' message
- Reorder with drag handles (using ReorderableList)
- Group by genre toggle in top app bar options"


--- 7D. App Navigation ---

"Set up Navigation Compose for the FM Radio app with:

Bottom Navigation Bar with 3 tabs:
1. Discover (search/browse icon)
2. Favorites (heart icon)
3. Recents (history icon)

Persistent MiniPlayer bar above the bottom nav:
- Shows current station logo + name
- Play/pause button
- Tapping expands to full NowPlayingScreen (modal bottom sheet)

NavHost with routes for all screens.
Pass RadioPlayerViewModel as shared ViewModel across all screens."


----------------------------------------------------------------
STEP 8 — ADVANCED FEATURE PROMPTS
----------------------------------------------------------------

--- Sleep Timer ---

"Add a sleep timer feature:
- Options: 15, 30, 45, 60 minutes or custom
- Countdown shown in notification and UI
- Gradually reduces volume in last 60 seconds before stopping
- Implemented as a coroutine in RadioPlayerService
- UI: dialog accessible from NowPlaying screen overflow menu"


--- Home Screen Widget ---

"Create an Android App Widget for the FM Radio app using
Glance (Jetpack Glance API):

Widget layout:
- Station logo (small)
- Station name
- Play/Pause button
- Next station button (cycles through favorites)

Size: 4x1 cells minimum
Updates when playback state changes via broadcast"


--- Hardware FM Radio (Optional) ---

"Write a HardwareFmManager class that:
- Detects if device has FM radio chip using PackageManager
  feature check: 'android.hardware.radio.fm'
- If available, provides:
  - tune(frequency: Float) — e.g. 98.5 MHz
  - seekUp() / seekDown()
  - setHeadphoneRequired(required: Boolean)
  - getRDS(): Flow<RDSData> — station name from RDS signal
- Requires headphone jack to be connected (antenna)
- Handles vendor-specific FM APIs (RtkFMRadio, SiliconLabs)
- Gracefully falls back to internet radio if unavailable"


----------------------------------------------------------------
STEP 9 — TESTING PROMPTS
----------------------------------------------------------------

"Write unit tests for RadioPlayerViewModel using:
- JUnit4
- MockK for mocking
- Turbine for Flow testing
- Coroutines test library

Test cases:
- playStation() emits BUFFERING then PLAYING state
- togglePlayPause() correctly toggles state
- Error state is emitted on network failure
- currentStation updates when new station plays
- stopPlayback() emits IDLE state"

---

"Write integration tests for StationRepository:
- Mock RadioApiService with MockWebServer
- Verify correct API endpoints are called
- Test error handling (HTTP 404, timeout, no network)
- Test favorites are saved and retrieved from Room
- Test recent history is limited to last 20 entries"


----------------------------------------------------------------
STEP 10 — DEBUG & REVIEW PROMPTS
----------------------------------------------------------------

--- When Something Breaks ---

"This code is throwing [EXACT ERROR / STACK TRACE].

Context:
- File: [FileName.kt]
- What it should do: [description]
- Relevant dependencies: [list]

Here is the code:
[paste your code]

Fix the issue, explain the root cause, and suggest how to
prevent this class of bug in the future."


--- Code Review ---

"Review this Android code for:
1. Memory leaks (especially in Service and ViewModel)
2. Main thread blocking
3. Improper coroutine scope usage
4. ExoPlayer resource not being released
5. Missing null safety
6. Any Media3 API misuse

Code:
[paste code]"


--- Performance Review ---

"Analyze this Jetpack Compose screen for:
1. Unnecessary recompositions (missing keys, unstable params)
2. Heavy work in composable functions
3. Missing remember{} or rememberSaveable{}
4. LazyColumn performance issues
5. Image loading inefficiencies

Suggest specific fixes for each issue found."


----------------------------------------------------------------
PROMPT CHAINING ORDER (Follow This Sequence)
----------------------------------------------------------------

1.  Project setup + dependencies
       ↓
2.  Data models (RadioStation, FavoriteStation, RecentStation)
       ↓
3.  Retrofit API service + Network module
       ↓
4.  Room database + DAOs + Database module
       ↓
5.  Repository implementation
       ↓
6.  Domain use cases
       ↓
7.  MediaSessionService (RadioPlayerService)
       ↓
8.  ViewModels (PlayerViewModel, DiscoverViewModel, FavoritesViewModel)
       ↓
9.  UI Screens (NowPlaying → Discover → Favorites → Navigation)
       ↓
10. Advanced features (Sleep timer, Widget, Hardware FM)
       ↓
11. Unit + Integration tests
       ↓
12. Final code review + performance audit


----------------------------------------------------------------
CONTEXT CARRYING TEMPLATE (Use Between Prompts)
----------------------------------------------------------------

"Previously in this project we have built:
- [File1.kt]: [what it does]
- [File2.kt]: [what it does]
- [File3.kt]: [what it does]

Now create [NewFile.kt] that:
- Uses [existing class] for [purpose]
- Follows the same patterns as [reference file]
- [specific requirements]

Keep naming conventions consistent with existing code."


----------------------------------------------------------------
PRO TIPS FOR BEST RESULTS
----------------------------------------------------------------

TIP 1 — One class per prompt
  Ask for one file/class at a time. Asking for too much at once
  leads to incomplete or hallucinated code.

TIP 2 — Paste existing code when building on it
  Always include relevant existing classes so the AI keeps
  naming, style, and architecture consistent.

TIP 3 — Specify what NOT to change
  "Don't modify the RadioStation model, only create the DAO"

TIP 4 — Ask for explanations on complex parts
  "Explain why you used LaunchedEffect here instead of
  DisposableEffect"

TIP 5 — Request edge case handling explicitly
  "Also handle: no internet connection, invalid stream URL,
  audio focus loss (phone call interruption)"

TIP 6 — Ask what assumptions were made
  End each prompt with: "List any assumptions you made and
  flag anything that might need to change based on my setup."

TIP 7 — Incremental UI building
  Build screens in this order:
  Preview composable → Static UI → Connect ViewModel →
  Add animations → Handle edge cases


----------------------------------------------------------------
USEFUL META-PROMPTS
----------------------------------------------------------------

"What are the most common bugs in Android MediaSessionService
implementations and how do I avoid them?"

"Compare Media3 ExoPlayer vs the old MediaPlayer API for
internet radio streaming. What are the key differences?"

"What permissions does my FM Radio app need in the manifest?
List all required and optional permissions with explanations."

"How should I handle audio focus in my RadioPlayerService when:
- A phone call comes in
- Another music app starts playing
- The user plugs/unplugs headphones"

"What is the best way to handle stream URL redirects in
ExoPlayer for radio stations that use redirect chains?"


================================================================
   END OF FM RADIO APP AI PROMPTING GUIDE
   Save this file and use each prompt in sequence!
================================================================