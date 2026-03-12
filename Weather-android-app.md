================================================================
    ANDROID WEATHER APP — COMPLETE AI PROMPTS PHASE 1 TO 7
================================================================


----------------------------------------------------------------
MASTER SYSTEM PROMPT (paste this at the start of every session)
----------------------------------------------------------------

You are an expert Android developer specializing in Kotlin,
Jetpack Compose, and API-driven applications. You follow MVVM
architecture, clean code principles, and Material Design 3
guidelines. Always include error handling, permission checks,
and production-ready code. Never use deprecated APIs. You have
deep knowledge of Retrofit, FusedLocationProviderClient,
WorkManager, Lottie animations, Glance widgets, and dynamic
UI theming based on live data.


----------------------------------------------------------------
PHASE 1 — PROJECT SETUP
----------------------------------------------------------------

Create an Android Studio project structure for a Weather app
using:
- Kotlin + Jetpack Compose
- MVVM + Clean Architecture (data / domain / presentation)
- Hilt for dependency injection
- Retrofit + OkHttp for API networking
- Room database for caching weather data
- DataStore for user preferences
- WorkManager for background weather updates
- Glance API for home screen widgets

Show the full folder/package structure, build.gradle
dependencies (app and project level with all versions pinned),
and the base Application class with Hilt setup.

Include all required permissions in AndroidManifest.xml:
- ACCESS_FINE_LOCATION
- ACCESS_COARSE_LOCATION
- ACCESS_BACKGROUND_LOCATION (Android 10+)
- INTERNET
- POST_NOTIFICATIONS
- RECEIVE_BOOT_COMPLETED

Also include:
- Network security config for HTTP fallback (some weather
  tile servers use HTTP)
- WorkManager initialization in Application class
- Retrofit base URL pointed at Open-Meteo free API:
  https://api.open-meteo.com/v1/


----------------------------------------------------------------
PHASE 2 — LOCATION & DATA LAYER
----------------------------------------------------------------

You are an expert Android developer specializing in Kotlin,
Jetpack Compose, and API-driven applications. You follow MVVM
architecture, clean code principles, and Material Design 3
guidelines. Always include error handling and production-ready
code. Never use deprecated APIs.

Build the complete location and data layer for the Weather app:

1. LOCATION MANAGER — LocationManager.kt:
   - Use FusedLocationProviderClient to get current location
   - Return LocationResult sealed class:
     Success(lat, lon, cityName) / PermissionDenied / Error
   - Use Geocoder to reverse-geocode lat/lon to city name
   - Handle Android 10+ background location separately
   - Expose current location as StateFlow

2. WEATHER API — using Open-Meteo (free, no API key needed):
   - WeatherApiService.kt (Retrofit interface):
     - getCurrentWeather(lat, lon): temperature, feels like,
       humidity, wind speed, wind direction, weather code,
       visibility, pressure, UV index, is_day
     - getHourlyForecast(lat, lon): next 24 hours with
       temperature, precipitation probability, weather code,
       wind speed
     - getDailyForecast(lat, lon): next 7 days with
       temp max/min, precipitation sum, weather code,
       sunrise, sunset, UV index max
     - getAirQuality(lat, lon): PM2.5, PM10, CO, NO2, AQI
   - WeatherApiResponse.kt (all response data classes)
   - WeatherCode mapper: map Open-Meteo WMO weather codes
     to condition strings and Lottie animation asset names

3. ROOM CACHE:
   Entity — CachedWeather:
   - locationKey (String, "lat_lon"), currentWeatherJson,
     hourlyJson, dailyJson, lastUpdated (Long timestamp)

   Entity — SavedCity:
   - id, cityName, lat (Double), lon (Double),
     isCurrentLocation (Boolean), orderIndex (Int)

4. WeatherRepository.kt:
   - Fetch from API, cache to Room, return cached if fresh
     (under 30 minutes old)
   - Expose data as Flow with NetworkResult<T>:
     Loading / Success / Error sealed class

5. Hilt modules providing Retrofit, OkHttp, Room, and repos


----------------------------------------------------------------
PHASE 3 — CURRENT WEATHER & HOME SCREEN
----------------------------------------------------------------

You are an expert Android developer specializing in Kotlin,
Jetpack Compose, and API-driven applications. You follow MVVM
architecture, clean code principles, and Material Design 3
guidelines. Always include error handling and production-ready
code. Never use deprecated APIs.

Build the Home Screen showing current weather in Jetpack Compose:

Dynamic background:
- Background is a vertical gradient that changes based on:
  - Weather condition: sunny (warm orange/yellow),
    cloudy (grey/blue), rainy (dark blue/slate),
    snowy (light blue/white), stormy (dark purple/grey)
  - Time of day: morning (soft orange), afternoon (bright blue),
    evening (amber/purple), night (deep navy/black)
- Animate gradient transition with animateColorAsState when
  condition changes

Hero section (top half):
- City name + country, last updated time
- Large animated Lottie weather icon (150dp)
  mapped from WMO weather code
- Current temperature (display in °C or °F per settings)
- Feels like temperature
- Short condition description ("Partly Cloudy")
- Sunrise arc: a Canvas-drawn arc showing sun position
  between sunrise and sunset times

Metrics row (icon + value cards, horizontal scroll):
- Humidity, Wind (speed + direction arrow), UV Index,
  Visibility, Pressure, Dew Point
- Each card is a glassmorphism-style rounded card

Hourly forecast (horizontal LazyRow):
- Each item: hour, small weather icon, temperature,
  rain probability % with mini bar

Daily forecast (LazyColumn or Column, 7 rows):
- Each row: day name, weather icon, rain %, min/max temp bar

Pull to refresh using rememberPullToRefreshState()

Include:
- HomeScreen.kt
- WeatherHeroSection.kt
- WeatherMetricsRow.kt
- HourlyForecastRow.kt
- DailyForecastList.kt
- WeatherBackground.kt (dynamic gradient logic)
- HomeViewModel.kt (Hilt, StateFlow for all data)
- LottieWeatherIcon.kt (maps weather code to Lottie asset)


----------------------------------------------------------------
PHASE 4 — RADAR MAP & DETAILED FORECAST
----------------------------------------------------------------

You are an expert Android developer specializing in Kotlin,
Jetpack Compose, and API-driven applications. You follow MVVM
architecture, clean code principles, and Material Design 3
guidelines. Always include error handling and production-ready
code. Never use deprecated APIs.

Build two screens:

1. RADAR MAP SCREEN:
   - Embed Google Maps using AndroidView + MapView in Compose
   - Add animated WMS tile overlay for precipitation radar
     using RainViewer API (free):
     https://tilecache.rainviewer.com/v2/radar/{timestamp}/
     256/{z}/{x}/{y}/2/1_1.png
   - Fetch available radar timestamps from RainViewer API
   - Animate through last 12 radar frames with a play/pause
     button and a timeline scrubber at the bottom
   - Show current location marker on map
   - Layer toggle: Precipitation / Clouds / Wind (if available)
   - Map style: dark mode map matching app theme

2. DETAILED DAY FORECAST SCREEN:
   - Opened when user taps a day in the daily forecast list
   - Receives the selected day's data as nav argument
   - Shows full breakdown for that day:
     - Temperature range with a visual bar (min to max)
     - Hourly temperature line chart using MPAndroidChart
       or Compose Canvas path drawing
     - Hourly precipitation probability bar chart
     - Hourly wind speed line
     - Sunrise / sunset times with golden hour window
     - UV index timeline with color-coded risk levels
       (Low=green, Moderate=yellow, High=orange, VHigh=red)
     - Moon phase icon + name for that night

Include:
- RadarMapScreen.kt
- RainViewerManager.kt (fetches timestamps, builds tile URLs)
- DetailedDayScreen.kt
- TemperatureChart.kt (Canvas-drawn line chart)
- PrecipitationChart.kt (Canvas bar chart)
- UVIndexTimeline.kt
- DetailedDayViewModel.kt


----------------------------------------------------------------
PHASE 5 — AIR QUALITY & ASTRONOMY
----------------------------------------------------------------

You are an expert Android developer specializing in Kotlin,
Jetpack Compose, and API-driven applications. You follow MVVM
architecture, clean code principles, and Material Design 3
guidelines. Always include error handling and production-ready
code. Never use deprecated APIs.

Build two feature screens:

1. AIR QUALITY SCREEN:
   - Fetch AQI data from Open-Meteo Air Quality API:
     https://air-quality-api.open-meteo.com/v1/air-quality
   - Display overall AQI as a large arc gauge (Canvas drawn)
     color coded: Good(green), Fair(yellow), Moderate(orange),
     Poor(red), Very Poor(purple), Hazardous(maroon)
   - Individual pollutant cards: PM2.5, PM10, CO, NO2, O3
     each with a mini bar showing level vs safe threshold
   - Health recommendation section based on AQI level:
     "Good: Air quality is satisfactory for outdoor activities"
   - 24-hour AQI forecast as a line chart
   - Sensitive groups warning banner if AQI > Moderate

2. ASTRONOMY SCREEN:
   - Data computed locally using SunCalc algorithm
     (implement in Kotlin, no external API needed) for:
     - Sunrise, sunset, solar noon
     - Golden hour (morning + evening windows)
     - Blue hour (morning + evening windows)
     - Civil / nautical / astronomical twilight times
   - Moon data: phase name, illumination %, moonrise, moonset
   - Visual sun arc: Canvas-drawn horizon arc showing sun
     path across the sky with current position dot
   - Visual moon phase illustration (8 phase icons or
     Canvas-drawn crescent showing exact illumination)
   - Day length and remaining daylight

Include:
- AirQualityScreen.kt
- AQIGauge.kt (Canvas arc gauge composable)
- PollutantCard.kt
- AstronomyScreen.kt
- SunArcCanvas.kt
- MoonPhaseView.kt
- SunCalcEngine.kt (pure Kotlin sun/moon calculations)
- AstronomyViewModel.kt + AirQualityViewModel.kt


----------------------------------------------------------------
PHASE 6 — CITY MANAGER, ALERTS & NOTIFICATIONS
----------------------------------------------------------------

You are an expert Android developer specializing in Kotlin,
Jetpack Compose, and API-driven applications. You follow MVVM
architecture, clean code principles, and Material Design 3
guidelines. Always include error handling and production-ready
code. Never use deprecated APIs.

Build three features:

1. CITY MANAGER SCREEN:
   - List of saved cities using ReorderableLazyColumn
     (drag to reorder with drag handle icon)
   - Each city card: city name, current temp, condition icon,
     local time (timezone-aware)
   - Swipe to delete with undo snackbar
   - Search bar at top using geocoding API to find cities:
     Open-Meteo geocoding: https://geocoding-api.open-meteo.com
   - Search results show city name, country, region — tap to add
   - Current location city always pinned at top (not deletable)
   - Max 10 saved cities
   - Tapping a city navigates to HomeScreen showing that city

2. SEVERE WEATHER ALERTS:
   - Fetch alerts from Open-Meteo or NWS API where available
   - AlertsScreen.kt showing active alerts as expandable cards:
     alert type, severity (color coded), affected area,
     start/end time, full description
   - AlertNotificationWorker.kt (WorkManager, runs every hour):
     checks for new alerts for all saved cities,
     fires a high-priority notification if new alert found
     with city name and alert summary
   - Notification channels: one per severity level
     (Warning = red, Watch = orange, Advisory = yellow)

3. CUSTOM WEATHER ALERTS:
   - CustomAlertScreen.kt: user sets personal thresholds:
     - Temperature above / below X degrees
     - Wind speed above X km/h
     - UV index above X
     - Rain probability above X%
   - CustomAlertWorker.kt checks thresholds on every
     background weather refresh and fires notification

Include:
- CityManagerScreen.kt
- CitySearchBar.kt
- GeocodingRepository.kt
- AlertsScreen.kt
- AlertNotificationWorker.kt
- CustomAlertScreen.kt
- CustomAlertWorker.kt
- CityManagerViewModel.kt + AlertsViewModel.kt


----------------------------------------------------------------
PHASE 7 — WIDGETS, SETTINGS & BACKGROUND REFRESH
----------------------------------------------------------------

You are an expert Android developer specializing in Kotlin,
Jetpack Compose, and API-driven applications. You follow MVVM
architecture, clean code principles, and Material Design 3
guidelines. Always include error handling and production-ready
code. Never use deprecated APIs.

Build three final features:

1. HOME SCREEN WIDGETS using Glance API:
   Small widget (2x2):
   - City name, current temperature, Lottie/vector weather icon,
     condition text, feels like temperature
   - Tap to open app on HomeScreen

   Medium widget (4x2):
   - Everything in small + next 4 hours of hourly forecast
     as a horizontal row with icons and temperatures

   Large widget (4x3):
   - Everything in medium + 3-day daily forecast summary
   - "Last updated" timestamp at bottom

   Lock screen widget (where supported, Android 13+):
   - Temperature + condition icon only

   WeatherWidgetWorker.kt:
   - WorkManager periodic task (every 30 min)
   - Fetches fresh weather for current location
   - Calls GlanceAppWidgetManager.updateAll() after fetch
   - Reschedules on boot via BootReceiver

2. BACKGROUND REFRESH SYSTEM:
   WeatherRefreshWorker.kt (WorkManager):
   - Runs every 30 minutes with network constraint
   - Fetches weather for ALL saved cities
   - Updates Room cache
   - Triggers widget update
   - Fires alert checks (Phase 6)
   - Uses expedited work for foreground-like refresh
   - BootReceiver.kt re-enqueues work after device reboot

3. SETTINGS SCREEN:
   SettingsScreen.kt:
   Units section:
   - Temperature: Celsius / Fahrenheit / Kelvin
   - Wind speed: km/h / mph / m/s / knots
   - Pressure: hPa / inHg / mmHg
   - Precipitation: mm / inches

   Appearance section:
   - Theme: Light / Dark / System default
   - Dynamic color (Material You): on/off
   - Home screen style: Detailed / Minimal / Cards

   Notifications section:
   - Background refresh: every 15min / 30min / 1hr / 3hr / off
   - Severe weather alerts: on/off per severity level
   - Custom alerts: on/off

   Data section:
   - Cache duration setting (15min / 30min / 1hr)
   - Clear cache button
   - Data usage estimate per day

   All preferences via DataStore.
   SettingsViewModel.kt exposing all as StateFlow.
   Changes to units must trigger immediate UI refresh
   across all screens via a UnitsConverter utility class.

Include all files listed above fully implemented.


----------------------------------------------------------------
BONUS — DEBUG & ITERATION PROMPTS
----------------------------------------------------------------

When location permission is denied or unavailable:
-----------------------------------------
My FusedLocationProviderClient is returning null on Android
[VERSION]. Here is my location request code: [paste code].
Check for: missing permission check, incorrect priority setting,
GPS disabled fallback, emulator location not set.
Provide the corrected location request implementation.


When Retrofit API call returns empty or malformed data:
-----------------------------------------
My Retrofit call to Open-Meteo returns [ERROR / empty body].
Here is my API service interface and response data class:
[paste code].
Check for: incorrect parameter names (Open-Meteo uses snake_case
query params), missing @Query annotations, Gson/Moshi mismatch
with JSON field names. Provide the fix.


When WorkManager does not run on schedule:
-----------------------------------------
My WeatherRefreshWorker is not running every 30 minutes on
Android [VERSION] device [MODEL]. Here is my WorkManager
enqueue code: [paste code].
Check for: battery optimization killing worker, incorrect
constraints, missing RECEIVE_BOOT_COMPLETED handling,
manufacturer-specific issues (Xiaomi/Samsung/Huawei doze).
Provide the fix and list manufacturer-specific steps.


When Glance widget does not update:
-----------------------------------------
My Glance weather widget shows stale data after WorkManager
runs. Here is my worker and widget provider code: [paste code].
Check for: missing GlanceAppWidgetManager.updateAll() call,
incorrect widget state management, widget not registered in
manifest. Provide the fix.


When radar map tiles do not load:
-----------------------------------------
My RainViewer WMS tile overlay is not showing on the map.
Here is my tile overlay setup code: [paste code].
Check for: incorrect tile URL format, missing network security
config for HTTP tiles, wrong zoom level range, TileProvider
returning null. Provide the corrected implementation.


When adding a new feature mid-build:
-----------------------------------------
Without changing the existing architecture, add [FEATURE]
to [CLASS/SCREEN]. Here is the existing code: [paste code].


================================================================
PRO TIPS FOR THIS PROJECT
================================================================

1. Always paste your existing code when continuing a session.
   AI has no memory between conversations.

2. Use Open-Meteo for all weather data — it is completely free,
   requires no API key, and covers current, hourly, daily,
   and air quality in one project.

3. For weather animations, ask AI to set up Lottie with the
   free weather animation pack from LottieFiles.com — search
   "weather" and download the JSON files for: sunny, cloudy,
   partly cloudy, rainy, stormy, snowy, foggy, windy.

4. Build and test the dynamic background gradient (Phase 3)
   early — it defines the entire visual feel of the app.

5. For the Canvas-drawn charts (temperature, precipitation,
   UV timeline), ask AI to build each one as a standalone
   composable first, test with mock data, then integrate.

6. Test location on a real device — emulators require manual
   GPS coordinate injection and do not test real-world
   location edge cases.

7. For manufacturer-specific WorkManager issues (Xiaomi,
   Huawei, Samsung), ask AI specifically about:
   "How do I handle background process restrictions on
   [MANUFACTURER] for WorkManager in Android [VERSION]?"

8. End each session with:
   "Summarize what we built and list exactly what the next
   phase depends on from this phase."

================================================================
END OF PROMPTS
================================================================