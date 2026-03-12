You are an expert Android developer, sensor fusion
engineer, and UI/UX designer. Build a complete,
production-ready, visually stunning Compass
application called "True North" in Kotlin using
Android Studio with the following specifications:

CONCEPT:
True North transforms the compass from a plain
needle into a complete situational awareness tool.
It combines magnetic compass, augmented reality,
waypoint navigation, astronomy, clinometer, and
coordinate tools into one cohesive premium
experience. The app should feel like a precision
instrument — reliable, beautiful, and deeply
informative. Every reading should feel trustworthy
and every interaction should feel crafted with
care for the person navigating the world.

SCREENS:

1. MAIN COMPASS SCREEN
   - Full screen immersive compass experience
   - COMPASS ROSE custom Canvas View:
     · Outer fixed bezel ring:
       - Degree markings every 1 degree: small tick
       - Degree markings every 5 degrees: medium tick
       - Degree markings every 10 degrees: large tick
         with number label
       - Cardinal points N S E W:
         Large bold letters at 0 90 180 270 degrees
         N rendered in accent red color
         S E W rendered in white
       - Intercardinal NE NW SE SW: medium size
       - Secondary intercardinal NNE ENE ESE SSE
         SSW WSW WNW NNW: small size labels
     · Inner compass rose plate rotates with device:
       - Rose plate counter-rotates to bearing
       - So north always points to true north
       - Rose artwork: 16 point traditional design
         with alternating filled and outline points
       - Rose rendered in warm gold and white tones
     · Compass needle rendered on top of rose:
       - North tip: elongated diamond shape
         filled with glowing red gradient
         Pulse animation: scale 1.0 to 1.05 to 1.0
         every 2 seconds on north tip only
       - South tip: elongated diamond shape
         filled with deep navy blue gradient
       - Needle pivot: circular jewel in center
         with subtle reflection highlight
       - Needle physics simulation:
         Angular velocity and damping system
         New bearing target set on sensor update
         Needle accelerates toward target bearing
         Overshoots slightly then damps to rest
         Damping coefficient configurable in settings
         Update needle position 60 times per second
         using Choreographer for smooth animation
     · Accuracy ring around compass rose perimeter:
       - Continuous ring drawn with Paint strokeWidth
       - Color interpolated based on sensor accuracy:
         HIGH accuracy: vivid green #00C853
         MEDIUM accuracy: amber #FFB300
         LOW accuracy: red #D50000
         Ring animates color transition smoothly
       - Accuracy level text shown below compass
   - CENTER BEARING DISPLAY:
     · Current bearing degrees: large 48sp bold font
       monospace for stable non-shifting display
     · Cardinal direction name below: 24sp medium
       Full word: North, Northeast, East etc
     · Updates smoothly as bearing changes
     · Tap to copy bearing to clipboard
   - DECLINATION INDICATOR:
     · Small info card below bearing display
     · Shows: "Magnetic declination: 3.2° E"
     · Calculated from current GPS coordinates
       using World Magnetic Model WMM algorithm
     · Tap card to toggle between True and Magnetic
     · True North mode: bearing corrected by
       declination value automatically
     · Magnetic North mode: raw sensor reading
     · Mode badge shown prominently: TRUE / MAG
   - HORIZON LEVEL INDICATOR:
     · Horizontal bar at bottom of compass
     · Bubble moves left/right based on device tilt
     · Bubble turns green when within 2 degrees level
     · Tilt angle shown in degrees beside bubble
     · Turns red with warning if tilt over 15 degrees
       "Tilt device level for accurate reading"
   - BEARING LOCK FEATURE:
     · Lock button: crosshair icon in top right
     · Tap to lock current bearing as target:
       - Locked bearing shown as fixed red marker
         on compass rose that does not rotate
       - Current bearing shown as moving blue marker
       - Arc between markers shows degrees to turn
       - Direction text: "Turn 23° right"
       - Distance indicator if waypoint set
     · Haptic pattern when aligned within 2 degrees:
       Three short rapid pulses
     · Sound ping option when lock aligned
     · Unlock by tapping lock button again
   - INTERFERENCE WARNING:
     · Monitor sensor accuracy from SensorManager
     · If SENSOR_STATUS_UNRELIABLE detected:
       Show red banner: "Magnetic interference nearby
       Move away from metal objects or electronics"
       Compass rose desaturates to indicate unreliable
     · Calibration prompt button appears:
       "Tap to calibrate — move in figure-8 pattern"
   - QUICK ACTION BUTTONS ring around compass:
     · AR View button: opens AR overlay screen
     · Waypoint button: opens waypoint navigation
     · Sun button: opens sun and moon screen
     · Map button: opens map screen
     · All buttons arranged in arc below compass

2. AR NAVIGATION OVERLAY SCREEN
   - CameraX preview as full screen background
   - ARCore session for world tracking
   - HORIZON BEARING ARC:
     · Horizontal strip at top 15% of screen
     · Shows continuous 120 degree bearing arc
       centered on current device heading
     · Degree markers every 5 degrees
     · Cardinal letters N E S W at positions
     · Current heading highlighted: bright white
       larger text with vertical line indicator
     · Smooth panning as device rotates
   - CARDINAL DIRECTION LABELS in AR space:
     · N S E W NE NW SE SW labels anchored to
       real world directions using ARCore anchors
     · Labels appear to float in world space
     · Fade in when direction enters camera view
     · Distance from camera: 50 virtual meters
     · Labels: frosted glass pill with direction text
   - NEARBY POI LABELS:
     · Query Google Places API for POIs within 1km
     · For each POI compute screen position:
       Convert GPS coordinate to bearing and elevation
       Project onto camera screen using ARCore pose
     · POI label shows:
       - Place name
       - Category icon
       - Distance: "340m" or "1.2km"
       - Direction arrow if off screen
     · Labels rendered as frosted glass cards
     · Tap POI label to show detail bottom sheet:
       Full name, category, rating, open status,
       address, Navigate button
     · Maximum 10 POI labels shown simultaneously
     · Closest POIs prioritized when more than 10
   - ALTITUDE INDICATOR right edge vertical bar:
     · Current elevation from GPS altitude
     · Elevation in meters or feet per settings
     · Rate of change: arrow up/down if moving
     · Sea level reference line marked
   - DISTANCE RINGS on ground plane:
     · ARCore plane detection for ground
     · Concentric rings at 100m 500m 1km
     · Rings rendered as AR overlays on ground
     · Ring radius labels at east point of each ring
   - SUN AND MOON POSITION:
     · Sun position computed from SunCalc algorithm
       azimuth and elevation for current time/location
     · Sun icon rendered at correct position in sky
     · Glow effect appropriate to time of day:
       Golden warm glow during golden hour
       White bright glow at solar noon
       Orange large glow near horizon at sunset
     · Moon icon shown at night with phase shape
     · Tap sun/moon icon for time and position data
   - HUD OVERLAY elements:
     · Top left: current bearing degrees
     · Top right: current GPS coordinates
     · Bottom left: altitude
     · Bottom right: accuracy indicator dot

3. WAYPOINT NAVIGATION SCREEN
   - SPLIT VIEW layout:
     · Top half: large directional navigation display
     · Bottom half: waypoint list
   - NAVIGATION DISPLAY top half:
     · Large directional arrow:
       Rotates to point toward active waypoint
       Relative to current device heading
       Arrow style: bold filled with glow effect
       Smooth rotation following compass bearing
     · Distance to waypoint: large text
       Updates every GPS reading
       Format: "234 m" under 1km "1.8 km" over
     · Bearing to waypoint in degrees
     · Estimated time: walking 5km/h or driving
       Toggle between walk and drive mode
     · Arrival detection: when within 15 meters
       Show "You have arrived!" with haptic burst
   - ADD WAYPOINT options:
     · Current location button: saves here now
     · Map picker button: opens mini map to tap
     · Coordinate input: manual lat/lon entry
     · Search button: Google Places search
     · Recent locations quick list
   - WAYPOINT LIST bottom half:
     · Each waypoint card shows:
       - Custom icon and color indicator
       - Waypoint name
       - Distance from current location
       - Bearing in degrees
       - Coordinates in selected format
       - Created date
     · Tap waypoint: activates navigation to it
     · Long press: edit name, icon, color, delete
     · Swipe left: delete with undo
     · Sort by: Distance, Name, Date Created
   - WAYPOINT CATEGORIES with icons:
     🏕️ Camp, 🚗 Vehicle, 🏠 Home, 🎯 Target,
     ⛰️ Summit, 🌊 Water, ⚠️ Hazard, ⭐ Custom
   - BREADCRUMB TRAIL:
     · Toggle recording on/off with trail button
     · When recording: GPS position saved every
       10 seconds to Room Database as TrackPoint
     · Mini map in corner shows trail so far
     · Total distance counter updates live
     · Return to start: reverses breadcrumbs
       Shows bearing and distance back to start

4. MAP SCREEN
   - Full screen Google Maps SDK integration
   - MAP DISPLAY:
     · Current location: pulsing blue dot with
       accuracy radius circle
     · Heading indicator: blue cone from location dot
       showing current device direction
     · Saved waypoints: colored pins per category
       Tap pin to show waypoint name and distance
     · Breadcrumb trail: dotted polyline in amber
     · Grid overlay: coordinate grid lines toggle
   - MAP ORIENTATION toggle:
     · North Up: map fixed with north at top
     · Heading Up: map rotates with device heading
       Smooth rotation following compass bearing
     · Transition animation between modes
   - MAP TYPE selector chips:
     Standard, Satellite, Terrain, Dark, Hybrid
   - LAYER TOGGLES in top bar overflow:
     · POI labels toggle
     · Waypoints toggle
     · Breadcrumb trail toggle
     · Coordinate grid toggle
     · Contour lines toggle if terrain map
   - COORDINATE DISPLAY bottom card:
     · Current latitude and longitude
     · Format cycles through on tap:
       Decimal, DMS, MGRS, UTM, Plus Code
     · Copy coordinates button
     · Share location button
   - OFFLINE MAP CACHING:
     · Download current viewport button
     · Shows estimated download size
     · Cached area shown with blue tint overlay
     · Cache manager in settings: view/delete
   - SEARCH bar at top:
     · Search for places and coordinates
     · Results shown as temporary pins on map
     · Tap result to save as waypoint

5. SUN AND MOON SCREEN
   - Date selector at top: default today
     Tap to change date for future/past astronomy
   - LOCATION display: city name from GPS
   - SUN SECTION card:
     · Sun icon with golden rays
     · Sunrise time and compass direction bearing
     · Sunset time and compass direction bearing
     · Solar noon time and maximum altitude degrees
     · Day length: hours and minutes
     · Current sun elevation angle if daytime
     · Current sun azimuth bearing if daytime
     · Golden hour morning: start and end time
     · Golden hour evening: start and end time
     · Blue hour morning: start and end time
     · Blue hour evening: start and end time
     · Civil twilight: start and end times
     · Nautical twilight: start and end times
     · Astronomical twilight: start and end times
     · UV index: peak value and peak time
   - MOON SECTION card:
     · Moon phase illustration: accurate SVG shape
       showing illuminated portion for current phase
     · Phase name: New, Waxing Crescent, First Quarter
       Waxing Gibbous, Full, Waning Gibbous,
       Last Quarter, Waning Crescent
     · Illumination percentage
     · Moonrise time and compass direction
     · Moonset time and compass direction
     · Current moon elevation if above horizon
     · Current moon azimuth bearing
     · Next full moon date and days remaining
     · Next new moon date and days remaining
   - SUN ARC COMPASS VISUALIZATION:
     · Custom Canvas View showing compass rose
     · Sun arc drawn as bezier curve across sky
       from sunrise bearing through solar noon
       to sunset bearing
     · Current sun position marked as golden dot
       on the arc
     · Sunrise marker: orange sunrise icon
     · Sunset marker: orange sunset icon
     · Solar noon marker: yellow sun at peak
     · Golden hour zones: amber shading on arc
     · Moon arc drawn in silver if above horizon
     · All bearings labeled in degrees
   - ANNUAL CALENDAR:
     · Month by month calendar view
     · Each day shows sunrise and sunset time
     · Day length bar per day colored amber
     · Solstice days highlighted: longest/shortest
     · Equinox days highlighted: equal day/night
     · Tap any day for full sun/moon data that day
   - DAY LENGTH CHART:
     · Line chart showing day length all 365 days
     · X axis: months, Y axis: hours of daylight
     · Current day marked with vertical line
     · Solstice peaks and equinox crossings labeled

6. CLINOMETER SCREEN
   - Full screen tilt measurement tool
   - PRIMARY ANGLE DISPLAY:
     · Large degree value center screen
     · Updates 30 times per second from accelerometer
     · ± symbol shows positive uphill negative downhill
   - GRADIENT DISPLAY:
     · Percentage gradient below degree display
     · Formula: tan(angle) × 100 = gradient%
     · Ratio display: "1 in X" format also shown
   - VISUAL INCLINOMETER:
     · Long horizontal tube shape with bubble
     · Bubble moves along tube based on tilt angle
     · Center zone marked: ±2 degree tolerance
     · Bubble color: green in center, red when outside
     · Degree scale marked along tube
   - TILT MODE SELECTOR:
     · Forward/Back tilt: pitch axis measurement
     · Side tilt: roll axis measurement
     · Both axes: shows two perpendicular readings
       with 2D bubble level display
   - USE CASE CARDS scrollable:
     · Road Grade: shows % and standard grade label
       0-5%: Gentle, 5-10%: Moderate, 10%+: Steep
     · Roof Pitch: shows X:12 pitch format
     · Ski Slope: Green, Blue, Red, Black ratings
       based on angle thresholds
     · Sun Panel Angle: optimal angle for location
     · Photography: leveling guide for horizon shots
   - ANGLE LOCK:
     · Lock current angle as reference value
     · Shows difference from locked reference
     · Useful for matching angles precisely
   - CALIBRATION:
     · Place on known flat surface button
     · Saves offset correction to settings
     · Reset calibration option

7. COORDINATE TOOLS SCREEN
   - CURRENT LOCATION section at top:
     · Large coordinates display
     · Format selector tabs:
       DD: 13.082700° N, 80.270700° E
       DMS: 13°04'57.7"N 80°16'14.5"E
       DDM: 13°04.962'N 80°16.242'E
       MGRS: 44QKE 12345 67890
       UTM: 44Q 712345 1445678
       Plus Code: 7J4VXMH5+72
     · Copy button for each format
     · Share button opens share sheet
     · Accuracy indicator: ±Xm
   - COORDINATE CONVERTER section:
     · Input field accepts any coordinate format
     · Auto detects format on paste
     · Converts and shows all 6 formats simultaneously
     · Validate coordinates: shows error if invalid
     · Map preview: small map showing pin at location
     · Navigate to these coordinates button
   - DISTANCE CALCULATOR section:
     · Point A: tap to set to current location
       or enter coordinates manually
     · Point B: enter destination coordinates
     · RESULTS:
       - Great circle distance: most accurate
       - Bearing from A to B in degrees
       - Bearing from B to A in degrees
       - Midpoint coordinates shown
       - Midpoint map pin shown
     · Multiple waypoint distance:
       Add chain of points
       Shows segment distances and total distance
   - COORDINATE HISTORY:
     · Last 20 coordinates viewed or entered
     · Tap to restore any previous coordinate
     · Save to waypoints option per history item

8. TRACK HISTORY SCREEN
   - LIST of all recorded tracks:
     · Each track card shows:
       - Track name: auto "Track DD/MM/YYYY HH:MM"
         or custom user name
       - Mini map thumbnail showing track shape
       - Date and time started
       - Total duration
       - Total distance with unit
       - Elevation gain and loss
       - Start and end point names from reverse
         geocoding
       - Color coded by distance: short/medium/long
     · Tap track: opens full map view of track
     · Long press: rename, export, delete
     · Swipe left: delete with undo
   - TRACK DETAIL SCREEN:
     · Full map showing track polyline
     · Elevation profile chart below map:
       - Line chart of altitude vs distance
       - Highest and lowest points marked
       - Current selection point on both map
         and chart linked together
     · Statistics panel:
       Start and end time, total duration
       Total distance, average speed
       Max speed, min/max/avg altitude
       Elevation gain, elevation loss
     · Export as GPX button
     · Share as GPX or image button
   - STATISTICS SUMMARY at top of list:
     · Total distance tracked all time
     · Total time tracked all time
     · Number of tracks recorded
     · Average track distance
     · Most common heading direction
     · Farthest single track distance

9. SETTINGS SCREEN
   - COMPASS section:
     · Default mode: True North or Magnetic North
     · Manual declination override toggle and value
     · Compass damping: Fast 0.3, Medium 0.6,
       Smooth 0.9 damping coefficient selector
     · Haptic on cardinal alignment toggle:
       Single pulse when within 5° of N S E W
     · Sound on bearing lock aligned toggle
     · Auto calibration reminder toggle
   - DISPLAY section:
     · Theme: Light, Dark, Auto, AMOLED Black
     · Compass style selector with preview:
       Classic: traditional mariner compass
       Modern: clean geometric minimal design
       Military: USMC LENSATIC style markings
       Nautical: ship compass card style
       Vintage: worn brass antique aesthetic
       Minimal: just needle and bearing number
     · Compass size: Small, Medium, Large, Full
     · Degree ring visibility toggle
     · Secondary cardinal labels toggle
   - UNITS section:
     · Distance: Metric km/m or Imperial mi/ft
     · Coordinates format default selector
     · Speed unit: km/h, mph, m/s, knots
     · Altitude unit: Meters or Feet
     · Bearing format: 0-360° or 0-180° N/S
   - LOCATION section:
     · GPS accuracy mode:
       High Accuracy: GPS + network + sensors
       Battery Saver: network only
       Balanced: GPS + network
     · Location update interval: 1s 5s 10s
     · Background location for track recording
     · Location history retention days
   - AR section:
     · POI categories multi-select:
       Restaurants, Cafes, Shops, Parks,
       Museums, Hotels, Transport, All
     · Maximum AR label distance: 500m 1km 2km
     · AR label size: Small Medium Large
     · Show distance on labels toggle
     · Show altitude on HUD toggle
   - TRACK RECORDING section:
     · Auto start recording on app open toggle
     · Recording interval: 5s 10s 30s 60s
     · Minimum distance filter: 5m 10m 20m
       Only record point if moved this distance
     · Track retention period: 30 90 365 days
     · Auto name tracks toggle
   - CALIBRATION section:
     · Compass calibration guide with animation
       showing figure-8 movement instructions
     · Clinometer calibration flat surface guide
     · Sensor status diagnostic screen showing
       all sensor values and accuracy in real time
   - ABOUT section with version and sensor info

NAVIGATION:
- Bottom navigation bar with 6 tabs:
  Compass, AR, Navigate, Map, Sun/Moon, Tools
- Tools tab contains: Clinometer, Coordinates,
  Track History accessible via nested navigation
- Settings via gear icon in top bar on Compass tab
- All screens support back navigation
- Compass bearing always visible in status area
  of non-compass screens as persistent indicator
- Material Design 3 throughout

VISUAL DESIGN:
- AMOLED black primary background for all screens
- Accent colors: warm amber gold for compass elements
  Electric blue for navigation and waypoints
  Soft green for accuracy and level indicators
  Deep red for north needle and alerts
- Compass rose: detailed traditional design
  rendered entirely in Canvas with Path API
  Gold and white color scheme on dark background
- Typography:
  · Bearing display: monospace font for stability
  · Labels: clean sans serif for readability
  · Coordinates: monospace for alignment
- All compass animations run at 60fps using
  Choreographer never using Handler delays
- Instrument aesthetic: every screen feels like
  a precision navigation instrument panel
- Subtle vignette on compass screen edges
- Star field background option for night mode
- Frosted glass effect on AR overlay labels
- All cards: subtle border glow matching accent
- Loading states: compass needle spinning animation
- Empty states: compass illustration with guidance

SENSOR FUSION ENGINE:
- Fuse three sensors for stable compass bearing:
  · TYPE_MAGNETIC_FIELD: raw magnetometer data
  · TYPE_ACCELEROMETER: gravity vector for tilt
  · TYPE_GYROSCOPE: rotation rate for smoothing
- Rotation matrix computation:
  SensorManager.getRotationMatrix(R, I,
    accelerometerReading, magnetometerReading)
  SensorManager.getOrientation(R, orientation)
  azimuth = orientation[0] in radians
  Convert to degrees: azimuth * 180 / PI
  Normalize to 0-360 range
- Low pass filter on magnetometer and accelerometer:
  filteredValue = alpha * newValue +
    (1 - alpha) * filteredValue
  Alpha = 0.1 for smooth stable reading
- Gyroscope integration for rapid movement:
  When gyroscope detects fast rotation
  Use gyroscope integrated angle for immediate
  response, blend back to mag/accel over 500ms
  This prevents lag during fast rotation while
  maintaining accuracy when stationary
- Compass needle physics:
  angularVelocity += (targetBearing - currentBearing)
    * springConstant
  angularVelocity *= dampingCoefficient
  currentBearing += angularVelocity
  Run at 60fps using Choreographer.FrameCallback
- Declination calculation using WMM:
  Implement World Magnetic Model coefficients
  Calculate magnetic declination for any
  latitude, longitude, altitude, and date
  Accurate to within 1 degree worldwide

SUN AND MOON CALCULATIONS:
- Implement SunCalc algorithm in pure Kotlin:
  No external API required — all offline math
  - Julian date from calendar date
  - Solar declination and equation of time
  - Hour angle for sunrise/sunset at latitude
  - Solar azimuth and elevation for any time
  - Solar noon time calculation
  - Golden hour: sun elevation -6° to 6°
  - Blue hour: sun elevation -4° to -8°
  - Civil twilight: sun elevation -6°
  - Nautical twilight: sun elevation -12°
  - Astronomical twilight: sun elevation -18°
- Moon calculations:
  - Moon phase from synodic month position
  - Moonrise and moonset times
  - Moon azimuth and elevation
  - Lunar illumination fraction
  - Next full and new moon dates
- All calculations run on IO dispatcher coroutine
- Results cached in Room for date and location
  Recalculate only when date or location changes

AR OVERLAY IMPLEMENTATION:
- CameraX Preview use case for camera feed
- ARCore session initialized with WORLD_TRACKING
- For each direction label (N NE E SE S SW W NW):
  Create anchor at bearing and distance
  Convert bearing to world space coordinates:
  x = sin(bearing) * distance
  z = -cos(bearing) * distance
  y = 0 (horizon level)
  Create ARCore Anchor at this world position
  Each frame: project anchor to screen coordinates
  using ARCore camera pose and projection matrix
  Render label at computed screen position
- POI label positioning:
  Compute bearing from device to POI using
  Haversine formula for great circle bearing
  Compute elevation angle if altitude available
  Project to screen position same as direction labels
  Cull labels behind camera using dot product test
  Sort by distance: nearest rendered on top
- Smooth label movement: interpolate screen
  position each frame for stable non-jittery labels

WORLD MAGNETIC MODEL:
- Implement WMM2020 coefficients in Kotlin
- Compute declination for given:
  latitude, longitude, altitude, decimal year
- Legendre polynomial computation for WMM
- This enables True North calculation anywhere
  on Earth without internet connection required
- Update model coefficients via app update
  when WMM epoch changes every 5 years

TRACK RECORDING SERVICE:
- Foreground service for background GPS recording
- Persistent notification: "Recording track - X km"
  with pause and stop actions in notification
- FusedLocationProviderClient with HIGH_ACCURACY
- Location callback every 10 seconds minimum
- Filter GPS noise: discard points with accuracy
  worse than 20 meters
- Kalman filter on GPS positions to smooth track:
  Reduces GPS jitter in recorded polyline
- Haversine distance computation between points
- Elevation data from GPS altitude with smoothing
- Save each TrackPoint to Room Database immediately
  No data loss if app killed

TECHNICAL REQUIREMENTS:
- Language: Kotlin
- Architecture: Clean Architecture with Presentation,
  Domain, and Data layers
- ViewModel, LiveData, StateFlow, Kotlin Coroutines
- Sensors: SensorManager for magnetometer,
  accelerometer, gyroscope with sensor fusion
- Location: FusedLocationProviderClient for GPS
- AR: ARCore for world tracking and anchors
- Camera: CameraX for AR camera preview
- Maps: Google Maps SDK with offline tile caching
- Places: Google Places API for POI discovery
- Database: Room for waypoints, tracks, track points,
  sun/moon cache, coordinate history,
  settings, cached map tiles metadata
- Background: WorkManager for periodic tasks,
  Foreground Service for track recording
- Rendering: Canvas and Path API for compass rose,
  sun arc, clinometer, coordinate displays
- Charts: MPAndroidChart for elevation profile,
  day length chart, track statistics
- Declination: Built-in WMM implementation
- Sun/Moon: Built-in SunCalc implementation
- Dependency Injection: Hilt
- Min SDK: 26, Target SDK: 34

PERMISSIONS REQUIRED:
- ACCESS_FINE_LOCATION
- ACCESS_COARSE_LOCATION
- ACCESS_BACKGROUND_LOCATION (track recording)
- CAMERA (AR overlay screen)
- FOREGROUND_SERVICE
- FOREGROUND_SERVICE_LOCATION
- WAKE_LOCK (keep GPS active during tracking)
- RECEIVE_BOOT_COMPLETED (restart tracking service)
- POST_NOTIFICATIONS
- INTERNET (Google Maps, Places, currency)
- VIBRATE

GENERATE ALL FILES INCLUDING:
- MainActivity.kt as single activity host
- All Fragment files for every screen
- All ViewModel and Repository classes
- Use Cases for Clean Architecture domain layer
- Room Database with all DAOs and Entities:
  WaypointEntity, TrackEntity, TrackPointEntity,
  SunMoonCacheEntity, CoordinateHistoryEntity,
  SettingsEntity, OfflineMapEntity
- SensorFusionManager class:
  Magnetometer + accelerometer + gyroscope fusion
  Low pass filter implementation
  Compass needle physics simulation
  Declination correction using WMM
- CompassNeedlePhysics class:
  Spring and damping simulation at 60fps
  Choreographer.FrameCallback implementation
  Angular velocity and position tracking
- WorldMagneticModel class:
  WMM2020 coefficients embedded as constants
  Legendre polynomial computation
  Declination calculation for any location
- SunCalcEngine class:
  Complete sun position algorithm in pure Kotlin
  All twilight calculations
  Golden hour and blue hour computation
  Moon phase and position calculations
- AROverlayRenderer class:
  ARCore session management
  World anchor creation for compass directions
  POI label screen position projection
  Label culling and depth sorting
- CompassRoseView custom Canvas View:
  Full 360 degree rose with all markings
  Smooth rotation animation at 60fps
  Accuracy ring with color interpolation
  Needle physics rendering
  All drawn purely in Canvas with Path API
- HorizonLevelView custom Canvas View:
  Bubble level tube visualization
  Tilt angle computation from accelerometer
- SunArcCompassView custom Canvas View:
  Compass rose with sun arc overlay
  Bezier curve for sun path
  Animated sun position dot
- ElevationProfileView custom Canvas View:
  Elevation vs distance chart for tracks
  Interactive touch point selection
- ClinoMeterView custom Canvas View:
  Inclinometer tube with bubble
  Dual axis 2D bubble level display
- TrackRecordingService foreground service:
  FusedLocationProviderClient integration
  Kalman filter for GPS smoothing
  Room Database writes per TrackPoint
  Notification with pause and stop actions
- KalmanFilter class for GPS noise reduction
- HaversineCalculator class:
  Great circle distance computation
  Bearing between two coordinates
  Midpoint calculation
  Coordinate format converters:
  DD, DMS, DDM, MGRS, UTM, Plus Code
- WaypointRepository class
- TrackRepository class with GPX export
- GPXExporter class generating valid GPX XML
- GooglePlacesRepository for POI data
- CoordinateConverter class all 6 formats
- CompassStyleRenderer class:
  6 different compass visual styles
  Classic, Modern, Military, Nautical,
  Vintage, Minimal implementations
- RecyclerView Adapters with DiffUtil for:
  Waypoint list, Track history list,
  Coordinate history list, POI list
- AndroidManifest.xml with all permissions,
  service declarations, boot receiver,
  ARCore required declaration
- All XML layout files with Material Design 3
- Navigation graph with all destinations
- Gradle build files with all dependencies:
  ARCore, Google Maps SDK, Google Places,
  FusedLocation, Room, Hilt, CameraX,
  MPAndroidChart, Coroutines
- colors.xml, themes.xml, strings.xml, dimens.xml
- Proguard rules for ARCore and Google Maps

EDGE CASES TO HANDLE:
- No magnetometer sensor on device:
  Show clear message "Compass requires magnetometer"
  Disable compass screen gracefully
  Keep all other features functional
- No gyroscope sensor:
  Fall back to magnetometer and accelerometer only
  Slightly increase low pass filter alpha for stability
  Note reduced responsiveness to user
- Magnetic interference detected:
  Show prominent warning banner immediately
  Desaturate compass rose to indicate unreliable
  Provide calibration instructions immediately
- GPS unavailable indoors:
  Fall back to network location with accuracy note
  Show "Low accuracy location" badge prominently
  Disable features requiring high accuracy GPS
- ARCore not supported on device:
  Hide AR tab from navigation bar gracefully
  Show explanation if user finds AR entry point
- Google Play Services unavailable:
  Fall back to OpenStreetMap for map display
  Disable Google Places POI in AR mode
  Show message about limited functionality
- Background location permission denied:
  Disable track recording feature
  Show explanation why permission is needed
  Offer to open settings for permission grant
- Very high magnetic declination locations:
  Handle extreme values near magnetic poles
  Warn user that compass less reliable near poles
  Cap declination display at ±90 degrees
- Device in landscape orientation:
  Compass rose recenters and resizes properly
  All custom Canvas views handle any aspect ratio
  Navigation elements repositioned appropriately
- Track recording app killed by system:
  WorkManager restarts foreground service
  Track continues from last saved point
  No gap shown in track with note if gap exists
- Exported GPX import into third party apps:
  Validate GPX XML against schema before export
  Include all required GPX metadata fields
  Test compatibility with common GPX apps
- Very long tracks 100km+:
  Paginate track points loading with Paging 3
  Subsample points for map display above zoom
  Full resolution only in elevation profile view
- WMM model expired after 2025:
  Detect expired model date on launch
  Show warning that declination may be less accurate
  Prompt user to update app for new WMM epoch
- Sun/moon calculation at extreme latitudes:
  Handle polar day: sun never sets above Arctic Circle
  Handle polar night: sun never rises
  Show appropriate message for midnight sun
  Handle undefined sunrise/sunset gracefully
- Coordinate conversion edge cases:
  Handle antimeridian crossing 180° longitude
  Handle poles at exactly 90° latitude
  Handle MGRS grid zone exceptions near poles
- Low battery during track recording:
  Reduce GPS update frequency below 15% battery
  Show notification: "Track recording saving battery"
  Never stop recording without user action

Follow clean architecture principles, add meaningful
comments throughout all files, ensure the app
compiles and runs without errors on Android SDK 26
and above, and deliver a product that feels like
the most precise, beautiful, and comprehensive
navigation instrument ever built for Android —
one that earns the complete trust of its user
whether they are hiking a mountain, sailing a
boat, photographing a sunset, or simply trying
to find their way home.