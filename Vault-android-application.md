You are an expert Android developer, security engineer,
and UI/UX designer. Build a complete, production-ready,
visually stunning App Lock application called "Vault"
in Kotlin using Android Studio with the following
specifications:

CONCEPT:
Vault creates an intelligent privacy layer over any
installed Android app. It combines multiple lock
methods, smart context-aware auto unlock rules,
silent intruder detection, fake cover screens, and
deep usage analytics into one cohesive security
experience. The app should feel invisible to the
owner — effortlessly stepping aside when the right
person is present — and completely impenetrable or
deceptive to anyone else. Every design decision
prioritizes two things equally: owner convenience
and intruder defeat.

CORE ARCHITECTURE NOTE:
App locking on Android requires AccessibilityService
to detect when a protected app is launched and
display an overlay lock screen. This is the only
reliable method that works across all Android
versions without root. The app must guide users
to enable Accessibility permission with clear
step by step instructions and cannot function
without it. Additionally SYSTEM_ALERT_WINDOW
permission is required for overlay display.

SCREENS:

1. ONBOARDING SCREEN
   - Shown only on first launch
   - Step by step permission setup wizard:
   STEP 1: Welcome
     · App concept explanation with illustration
     · "Your apps your rules" tagline
     · Get Started button
   STEP 2: Accessibility Permission
     · Explain why AccessibilityService is needed:
       "Vault needs Accessibility access to detect
       when protected apps are opened and show the
       lock screen before they load"
     · Step by step visual guide to enable:
       1. Tap Open Settings below
       2. Find Vault in the list
       3. Toggle ON
       4. Tap Allow on the confirmation dialog
     · Open Settings button: direct intent to
       Settings.ACTION_ACCESSIBILITY_SETTINGS
     · Check permission button: verify if granted
     · Cannot continue until permission granted
   STEP 3: Overlay Permission
     · Explain SYSTEM_ALERT_WINDOW need:
       "Vault needs to display the lock screen
       over other apps when they are opened"
     · Open Settings button: direct to
       Settings.ACTION_MANAGE_OVERLAY_PERMISSION
     · Check permission button
   STEP 4: Usage Stats Permission
     · Explain UsageStatsManager need:
       "Vault uses usage statistics to detect
       app launches and provide analytics"
     · Open Settings button
   STEP 5: Set Master PIN
     · Enter 4-8 digit master PIN
     · Confirm PIN entry
     · Optional: set master fingerprint toggle
     · PIN stored in Android KeyStore encrypted
       never in plain text anywhere
   STEP 6: Choose Apps to Protect
     · Quick select screen with recommended apps
       pre-highlighted: Messages, Gallery, Email,
       Banking apps, Social Media apps
     · Confirm selection
   STEP 7: All set screen
     · Celebration animation
     · Summary of protected apps count
     · Go to Dashboard button

2. HOME DASHBOARD SCREEN
   - HEADER:
     · Vault branding with shield icon
     · Global lock toggle: large prominent switch
       ON: all protected apps locked
       OFF: all temporarily unlocked (with timer)
     · Settings gear icon top right
   - PROTECTION STATUS CARD:
     · Large shield icon: green filled = protected
       red outline = some apps unlocked
     · "X apps protected" text
     · Active session info if globally unlocked:
       "Unlocked for 4 more minutes"
       Countdown timer with progress ring
       Lock Now button to relock immediately
   - PROTECTED APPS GRID:
     · Grid of protected app icons
     · Each app icon shows:
       - Lock badge overlay: locked or unlocked
       - Lock type icon: PIN, fingerprint, face etc
       - Failed attempts badge if any today
     · Tap app icon: toggle individual lock
       Requires master auth to unlock individually
     · Long press: quick settings for that app
       Change lock type, sensitivity, rules
   - TODAY STATS ROW:
     · Total unlocks today
     · Failed attempts today (red if any)
     · Most unlocked app today
     · Hours of unlock time today
   - INTRUDER ALERT CARD:
     · Shown prominently if failed attempts exist
     · Red alert banner: "3 failed attempts detected"
     · Thumbnail of latest intruder photo
     · View All button opens intruder screen
     · Dismiss button clears alert
   - QUICK ACTIONS ROW:
     · Add App button
     · Smart Rules button
     · Analytics button
     · Emergency Access button

3. APP SELECTION SCREEN
   - Search bar at top for filtering apps
   - Category filter chips:
     All, Social, Finance, Communication,
     Entertainment, Productivity, System
   - App list with sections:
     RECOMMENDED TO LOCK section at top:
     · Apps Vault identifies as sensitive:
       Banking apps detected by package patterns
       Social media apps
       Gallery and camera apps
       Email and messaging apps
     · Each with "Recommended" badge
     CURRENTLY PROTECTED section:
     · Apps already locked with green check
     ALL INSTALLED APPS section:
     · Every installed user app listed
   - Each app list item:
     · App icon and name
     · Package name in small text
     · Lock toggle switch right aligned
     · Lock type icon if already protected
     · Tap row to open lock configuration
       for that specific app
   - BULK SELECTION mode:
     · Long press to enter multi-select
     · Select all of category button
     · Apply lock type to all selected
     · Lock all selected button
   - Sort options: Name, Last Used, Most Used,
     Category, Recently Installed

4. LOCK CONFIGURATION SCREEN per app
   - App icon and name at top as header
   - LOCK TYPE SELECTOR:
     Horizontal scroll of lock type cards:
     Each card shows icon, name, description

     PIN LOCK card:
     · PIN length selector: 4 5 6 7 8 digits
     · Use master PIN toggle or custom PIN
     · If custom PIN: set PIN flow inline
     · Show PIN toggle while entering
     · Wrong attempt limit: 3 5 10 Unlimited
     · Lockout after limit: 1min 5min 30min 1hr

     PATTERN LOCK card:
     · Grid size: 3×3 or 4×4
     · Use master pattern or custom pattern
     · Draw pattern inline to set
     · Minimum points: 4 5 6
     · Show pattern while drawing toggle
     · Error feedback: vibrate on wrong

     FINGERPRINT card:
     · Uses system BiometricPrompt
     · Fallback method selector: PIN or Pattern
     · Subtitle: "Instant unlock with your finger"
     · Requires device to have enrolled fingerprints

     FACE RECOGNITION card:
     · ML Kit face detection on front camera
     · Liveness check toggle: prevents photo bypass
       Detects blink or head turn as liveness proof
     · Unlock speed: Fast (less secure) or
       Secure (requires liveness confirmation)
     · Fallback method: PIN or Pattern
     · Enrollment: capture 5 face samples
       in different lighting conditions

     KNOCK PATTERN card:
     · Record tap rhythm: up to 8 taps
     · Tap record button then knock pattern
     · Playback to verify pattern correct
     · Time tolerance: Strict 200ms, Normal 400ms,
       Relaxed 600ms between taps
     · Fallback: PIN

     VOICE PASSPHRASE card:
     · Record custom phrase: minimum 4 words
     · Record 3 samples for accuracy model
     · Noise filtering toggle
     · Fallback: PIN always (voice unreliable in noise)
     · Sensitivity: Strict or Relaxed matching

     FAKE CRASH card:
     · App shows Android "App has stopped" dialog
     · Completely convincing system appearance
     · Secret bypass gesture options:
       Triple tap on dialog
       Draw letter Z on screen
       Volume Up + Volume Down sequence
       Long press OK button for 2 seconds
     · Preview fake crash screen button

     DECOY SCREEN card:
     · App opens to empty fake version
     · Decoy content options per app type:
       Messages: empty inbox fake screen
       Gallery: empty gallery fake screen
       Notes: empty notes fake screen
       Generic: empty app placeholder
     · Secret gesture to reveal real content:
       Same options as fake crash bypass
     · Preview decoy screen button

   - SENSITIVITY LEVEL selector:
     · HIGH: always authenticate regardless of context
     · MEDIUM: skip auth at trusted locations/WiFi
     · LOW: face presence check only

   - SMART RULES toggle:
     · Enable/disable context rules for this app
     · Link to Smart Rules screen

   - INTRUDER SETTINGS for this app:
     · Capture photo on failed attempt toggle
     · Failed attempts before lockout: 1 3 5
     · Lockout duration selector

   - Save button applies all settings

5. LOCK SCREEN OVERLAYS
   Each lock type has its own overlay screen
   displayed when protected app is launched.
   All overlays share these common elements:
   · App icon and name at top: "Unlock [AppName]"
   · Vault branding very subtle: small icon only
   · Cancel button: returns to home screen
   · Forgot / Help button: recovery options

   PIN OVERLAY:
   · Large circular PIN dots display: 4-8 circles
   · Number keypad 0-9 plus backspace
   · Dots fill as digits entered
   · Wrong PIN: dots shake animation + haptic
   · Correct PIN: success ripple + instant unlock
   · Attempt counter: "2 attempts remaining"
   · Lockout screen after limit reached:
     Shield icon with countdown timer
     "Try again in 4:32" countdown

   PATTERN OVERLAY:
   · Grid of dots on dark background
   · Draw pattern: line follows finger between dots
   · Line color: neutral while drawing
   · Wrong pattern: line flashes red + shake
   · Correct pattern: line flashes green + unlock
   · Pattern dots highlighted in sequence

   FINGERPRINT OVERLAY:
   · Large fingerprint icon center screen
   · Pulsing animation inviting touch
   · "Touch sensor to unlock" instruction
   · Automatic BiometricPrompt dialog shown
   · Fallback button if biometric fails

   FACE RECOGNITION OVERLAY:
   · Camera preview circle: shows front camera
   · Scanning animation overlay on circle
   · Progress indicator while analyzing
   · "Look at your phone" instruction
   · Success: green ring around circle + unlock
   · Failure: red ring + fallback PIN option
   · Liveness prompt if enabled:
     "Blink to confirm it's you"
     "Turn your head slightly"

   KNOCK PATTERN OVERLAY:
   · Full dark screen: tap anywhere
   · Visual ripple on each tap location
   · Audio click feedback per tap
   · Pattern progress dots at bottom
   · Timeout: 3 seconds between taps resets

   VOICE OVERLAY:
   · Animated waveform visualization
   · "Say your passphrase" instruction
   · Microphone pulsing animation
   · Recording indicator
   · Noise level indicator
   · Fallback to PIN button

   FAKE CRASH OVERLAY:
   · Pixel perfect replica of Android crash dialog:
     App icon small at top
     "[App Name] keeps stopping"
     "Close app" button
     "App info" button
   · No Vault branding anywhere visible
   · Completely indistinguishable from real crash
   · Secret gesture detection runs silently

   DECOY OVERLAY:
   · No overlay shown — app appears to open
   · But shows fake empty content instead
   · Secret gesture detection active on this screen

6. SMART UNLOCK RULES SCREEN
   - Section tabs: Location, WiFi, Bluetooth, Time,
     Face Presence
   - TRUSTED LOCATIONS section:
     · Map view showing saved trusted locations
     · Add location button: opens map picker
       or uses current GPS location
     · Each saved location:
       - Custom name: "Home", "Office", "Gym"
       - Address or coordinates
       - Geofence radius slider: 50m to 500m
       - Apps this rule applies to: all or select
       - Active hours: always or time window
     · Delete location by swiping left
     · Map shows geofence circles visually
     · Currently inside geofence shown with
       green indicator and location name

   - TRUSTED WIFI section:
     · List of saved trusted networks
     · Add current network button
     · Each saved network:
       - Network SSID name
       - Apps this rule applies to
       - Active hours window
     · Current WiFi shown with connection status
     · Auto-suggest current network to add

   - TRUSTED BLUETOOTH section:
     · List of paired Bluetooth devices
     · Toggle trust per device
     · Each trusted device:
       - Device name and type icon
       - Apps unlocked when connected
       - Connection status live indicator
     · Common devices auto-suggested:
       Smartwatch, car audio, home speaker

   - TIME BASED RULES section:
     · Per app time lock rules
     · Each rule:
       - App selector
       - Locked during: time range picker
       - Days: checkboxes Mon-Sun
       - Weekday/Weekend quick presets
     · Example presets offered:
       Work hours lock: 9am-5pm weekdays
       Sleep hours lock: 10pm-7am daily
       Focus mode: custom hours no social media
     · Visual timeline showing locked/unlocked
       periods for selected app across 24 hours

   - FACE PRESENCE section:
     · Front camera monitoring toggle
     · Using ML Kit face detection on front camera
     · Continuous monitoring while phone unlocked
     · Unknown face detected actions:
       Lock all apps immediately
       Blur screen contents
       Take silent photo of face
       Send alert notification
     · Known faces: enroll up to 5 trusted faces
       Family members or trusted people
     · Battery usage warning displayed
     · Pause monitoring: 5min 30min 1hr option

7. INTRUDER DETECTION SCREEN
   - SUMMARY CARD at top:
     · Total failed attempts all time
     · This month count
     · This week count
     · Unique intruder photos captured
   - INTRUDER LOG list:
     · Each entry card shows:
       - Circular intruder photo thumbnail
         "Unknown" avatar if no face detected
       - App they attempted to access
       - Lock method used
       - Timestamp: "Today 3:42 PM"
       - Number of attempts in this session
       - GPS location: city/area name
       - Device motion: "Device moving rapidly"
         detected from accelerometer during attempt
     · Tap entry: full screen detail view
       - Large intruder photo
       - All metadata listed
       - Map showing location of attempt
       - Share photo button
       - Delete entry button
     · Swipe left to delete entry
   - FILTER options:
     · By app, by date range, by attempt count
   - EXPORT options:
     · Export log as CSV
     · Export all photos as ZIP
   - CAMERA SETTINGS:
     · Flash during capture: Never, Always, Low Light
     · Photo resolution: Low Medium High
     · Save to hidden folder toggle

8. FAKE COVER DESIGNER SCREEN
   - FAKE SCREEN TYPES horizontal scroll:
     · Fake Crash Dialog — Android system crash
     · Fake Low Battery — battery critical screen
     · Fake Incoming Call — call screen overlay
     · Fake System Update — updating spinner
     · Fake Loading Forever — infinite spinner
     · Custom Image — user chosen photo
     · Custom Message — user written text screen
   - PREVIEW section:
     · Live preview of selected fake screen
     · Toggle light/dark preview
   - BYPASS GESTURE section:
     · Select secret gesture to unlock from fake:
       Triple tap anywhere
       Draw letter on screen: A-Z selector
       Volume Up then Volume Down sequence
       Long press specific area for 2 seconds
       Shake device twice
       Specific swipe: up up down or similar
     · Record custom gesture option
     · Test gesture: verify it works in preview
   - APP ASSIGNMENT:
     · Which apps use this fake screen
     · Different fake screens per app supported
   - CONVINCINGNESS TIPS:
     · Tips to make fake screen more believable:
       "Use fake crash for apps that rarely crash"
       "Use fake loading for games and heavy apps"

9. USAGE ANALYTICS SCREEN
   - TIME RANGE selector: Today, Week, Month, Year
   - UNLOCK FREQUENCY section:
     · Bar chart: unlocks per app this period
     · Most unlocked app highlighted
     · Average unlocks per day
   - TIME OF DAY heatmap:
     · 7 × 24 grid: days vs hours
     · Color intensity = unlock frequency
     · Shows your privacy risk peak hours
   - INTRUDER ATTEMPTS chart:
     · Line chart of attempts over time
     · Spikes indicate suspicious activity periods
   - APP UNLOCK DURATION:
     · Pie chart: time spent in each unlocked app
     · Total unlocked time this period
   - PRIVACY SCORE card:
     · Grade A to F
     · Factors: consistent locking, no weak PINs,
       smart rules active, recent attempts
     · Improvement suggestions listed
   - INSIGHTS cards:
     · "You unlock Instagram most at 9pm"
     · "3 failed attempts on Tuesday this week"
     · "Banking app unlocked 0 times this week"
     · "You forgot to lock Gallery twice today"
   - WEEKLY REPORT:
     · Auto generated privacy health summary
     · Share as stylish image card option

10. EMERGENCY ACCESS SCREEN
    - FORGOT MASTER PIN section:
      · Recovery via email OTP:
        Enter registered email
        6 digit code sent to email
        Enter code to reset PIN
      · Recovery via trusted contact:
        Trusted contact number registered in settings
        SMS code sent to their number
        They read code to you
      · Biometric recovery if enrolled
      · Last resort: uninstall and reinstall warning
        All protected app data remains untouched
    - TEMPORARY ACCESS CODES section:
      · Generate one time access code per app
      · Code format: 8 character alphanumeric
      · Expiry: 1 hour, 8 hours, 24 hours, 7 days
      · Usage limit: 1 use, 5 uses, Unlimited
      · Share code: copy or QR code display
      · Active codes list with expiry countdown
      · Revoke any active code instantly
      · Access log: when and how many times used

11. SETTINGS SCREEN
    - MASTER CREDENTIALS:
      · Change master PIN flow
      · Change master pattern flow
      · Enroll/change master fingerprint
      · Recovery email: set or change
      · Trusted contact: set or change
    - AUTO RELOCK:
      · Relock on screen off: immediate toggle
      · Relock timer: 15s 30s 1min 5min 15min
        starts counting when app put to background
      · Relock on app switch toggle:
        Switching away from app triggers relock
      · Relock on location leave toggle
    - INTRUDER DETECTION global:
      · Enable photo capture globally toggle
      · Attempts before capture: 1 2 3
      · Alert notification toggle
      · Alert email: enter email address
      · Alert SMS: enter trusted number
    - DISGUISE section:
      · App icon: Vault Shield, Calculator,
        Weather, Notes, Clock, Calendar
      · App name displayed: Vault, Calculator,
        My Notes, Weather, System Tool
      · Hide from recent apps toggle
      · Stealth lock screen: no Vault branding
    - STEALTH MODE:
      · Lock screens appear as system screens
      · No third party app indication visible
      · System-matching color scheme auto applied
    - BACKUP AND RESTORE:
      · Export encrypted backup to device storage
      · Export to Google Drive option
      · Import from backup file
      · Backup includes: all rules, app locks,
        trusted locations, PIN hash
        Never includes actual PIN plain text
    - PERFORMANCE:
      · Battery optimization exception guide
      · Autostart permission guide per manufacturer
        Shows manufacturer specific instructions:
        Samsung, Xiaomi, OnePlus, Oppo, Vivo etc
      · Background restriction whitelist guide
    - ABOUT:
      · Version, build number
      · Accessibility service status indicator
      · Overlay permission status indicator
      · All permission statuses displayed
      · Diagnose issues button

NAVIGATION:
- Bottom navigation: Dashboard, Apps, Rules,
  Analytics, Settings
- Intruder screen from Dashboard alert card
- Lock configuration from Apps screen
- Fake designer from lock configuration
- Emergency access from Settings
- Material Design 3 throughout

VISUAL DESIGN:
- Deep navy and charcoal dark theme primary
- Accent: electric teal for security elements
- Red accents for locked state indicators
- Green accents for unlocked and safe states
- Shield motif used consistently throughout
- Lock overlays: pure black background
  minimal UI — nothing to distract from auth
- PIN dots: large clear filled circles
- Pattern grid: glowing dots on dark background
- Face recognition: circular camera preview
  with scanning arc animation
- Fake crash screen: EXACTLY matches Android
  system crash dialog — pixel perfect replica
  Uses system font, system colors, system layout
- Dashboard: card based layout with clear
  status hierarchy most important info first
- All charts: smooth animated entrance
- Status indicators: clear color coded immediately

ACCESSIBILITY SERVICE IMPLEMENTATION:
- Extend AccessibilityService class
- Override onAccessibilityEvent method:
  Filter for TYPE_WINDOW_STATE_CHANGED events
  Extract packageName from event
  Check if packageName in protected apps list
  from Room Database query
  If protected and currently locked:
    Check all smart rules for this app:
    trusted location, WiFi, Bluetooth, time rules
    If all rules say locked: show lock overlay
    If any rule says unlocked: allow through
- Override onServiceConnected:
  Configure AccessibilityServiceInfo:
  eventTypes = TYPE_WINDOW_STATE_CHANGED
  feedbackType = FEEDBACK_GENERIC
  flags = FLAG_REPORT_VIEW_IDS
- Lock overlay display:
  Use WindowManager to add overlay view
  LayoutParams type = TYPE_ACCESSIBILITY_OVERLAY
  LayoutParams flags = FLAG_NOT_TOUCH_MODAL
  FLAG_LAYOUT_IN_SCREEN
  Overlay covers entire screen including status bar
  Remove overlay on successful authentication
  Remove overlay on cancel returns to home

SMART RULES ENGINE:
- Rules checked in priority order:
  1. Time based rules: is current time locked?
  2. Trusted Bluetooth: is trusted device connected?
  3. Trusted WiFi: is trusted network connected?
  4. Trusted Location: is device in geofence?
  5. Global lock state: is Vault globally locked?
- Any rule returning UNLOCKED skips lock screen
- All rules must pass for app to be unlocked
- Rules evaluated synchronously on IO dispatcher
  Must complete within 100ms to avoid visible delay
- GeofencingClient for location rules:
  Register geofences for all trusted locations
  GEOFENCE_TRANSITION_ENTER: unlock trigger
  GEOFENCE_TRANSITION_EXIT: relock trigger
  Geofence awareness works in background
- BroadcastReceiver for WiFi state:
  Register for WIFI_STATE_CHANGED_ACTION
  Check SSID against trusted networks list
  Unlock or lock based on connection state
- BluetoothAdapter state monitoring:
  Register for ACTION_CONNECTION_STATE_CHANGED
  Check device address against trusted list

FACE RECOGNITION IMPLEMENTATION:
- ML Kit Face Detection for unlock:
  InputImage from front CameraX frame
  FaceDetectorOptions: PERFORMANCE_MODE_ACCURATE
  Enable classification: eyes open, smiling
  Minimum face size: 0.3 of image width
- Liveness detection:
  Request blink: monitor eyeOpenProbability
  transitions from >0.7 to <0.3 and back
  Request head turn: monitor eulerY angle
  change of more than 15 degrees
  Require liveness proof within 5 seconds
- Face enrollment:
  Capture 5 frames in different conditions
  Extract face bounding box and landmarks
  Store face template as encrypted blob in Room
  Compare at unlock using ML Kit similarity
- Face presence monitoring:
  CameraX analysis use case on front camera
  Process every 5th frame to save battery
  If no known face detected for 3 seconds:
  trigger lock event for all sensitive apps

INTRUDER PHOTO CAPTURE:
- On failed authentication attempt:
  Open front camera silently using CameraX
  No preview shown to user
  No shutter sound played
  Capture single photo after 500ms
  Save to app private directory encrypted
  Store metadata in Room: timestamp, app,
  GPS location, attempt count
- Face detection on captured photo:
  ML Kit face detection to confirm face present
  Crop to face bounding box for thumbnail
  Store cropped face as thumbnail separately
- Never save to device gallery
- Encrypted storage using EncryptedFile API
- Photos accessible only within Vault

FAKE CRASH SCREEN IMPLEMENTATION:
- Custom overlay View mimicking system crash dialog
- Exact Android crash dialog measurements:
  Dialog width: 280dp
  Corner radius: 28dp (Material You style)
  Title: "[App Name] keeps stopping"
  System font: Roboto or device system font
  Button: "Close app" with system button styling
- Overlay positioned exactly as system dialog:
  Centered horizontally
  Positioned at 60% from top of screen
  Same dim background as system dialogs
- Gesture detector running on overlay:
  Counts taps for triple tap detection
  Draws letter recognition if letter mode
  Volume button listener for sequence mode
  Long press detector for hold mode
- On correct bypass gesture:
  Dismiss overlay immediately
  Proceed to real lock authentication
  Or directly to app if already authenticated

PIN SECURITY IMPLEMENTATION:
- PIN never stored in plain text anywhere
- PIN hashed using PBKDF2WithHmacSHA256:
  Salt: 32 byte random generated per PIN set
  Iterations: 100000 for master PIN
  Key length: 256 bits
- Hash and salt stored in Android KeyStore
- Hardware backed keystore where available
- Comparison: hash entered PIN with stored hash
  Constant time comparison to prevent timing attacks
- Wrong attempt counting in Room Database:
  Increment counter on each wrong attempt
  Reset counter on correct attempt
  Check counter before allowing attempt
  Enforce lockout when limit reached
- Lockout stored with timestamp in Room:
  Check elapsed time against lockout duration
  Show remaining lockout time on overlay

TECHNICAL REQUIREMENTS:
- Language: Kotlin
- Architecture: Clean Architecture with Presentation,
  Domain, and Data layers
- ViewModel, LiveData, StateFlow, Kotlin Coroutines
- AccessibilityService for app launch detection
- WindowManager for overlay lock screen display
- BiometricPrompt for fingerprint authentication
- ML Kit Face Detection for face unlock and
  face presence monitoring and intruder capture
- SpeechRecognizer for voice passphrase
- CameraX for face recognition and intruder capture
- FusedLocationProviderClient for trusted locations
- GeofencingClient for geofence monitoring
- WifiManager for trusted WiFi detection
- BluetoothAdapter for trusted device monitoring
- UsageStatsManager for app usage analytics
- Room Database for all protected apps config,
  smart rules, intruder log, unlock events,
  temporary access codes, face templates,
  cached hashes, settings
- EncryptedSharedPreferences for sensitive config
- Android KeyStore for PIN hash storage
- EncryptedFile for intruder photo storage
- WorkManager for periodic cleanup tasks
- Foreground Service for face presence monitoring
- MPAndroidChart for analytics charts
- Dependency Injection: Hilt
- Min SDK: 26, Target SDK: 34

PERMISSIONS REQUIRED:
- BIND_ACCESSIBILITY_SERVICE
- SYSTEM_ALERT_WINDOW
- PACKAGE_USAGE_STATS
- CAMERA (face recognition, intruder capture)
- USE_BIOMETRIC
- USE_FINGERPRINT
- ACCESS_FINE_LOCATION (trusted locations)
- ACCESS_BACKGROUND_LOCATION
- ACCESS_WIFI_STATE (trusted WiFi)
- BLUETOOTH (trusted devices SDK 26-30)
- BLUETOOTH_CONNECT (SDK 31+)
- RECORD_AUDIO (voice passphrase)
- FOREGROUND_SERVICE
- RECEIVE_BOOT_COMPLETED (restart service)
- VIBRATE
- POST_NOTIFICATIONS
- INTERNET (optional: alert email sending)

GENERATE ALL FILES INCLUDING:
- MainActivity.kt as single activity host
- All Fragment files for every screen
- All ViewModel and Repository classes
- Use Cases for Clean Architecture domain layer
- VaultAccessibilityService extending
  AccessibilityService with full implementation:
  App detection logic, smart rules evaluation,
  overlay display and removal
- LockOverlayManager class:
  WindowManager overlay creation and management
  All lock type overlay views
  Authentication callback handling
- Room Database with all DAOs and Entities:
  ProtectedAppEntity, LockConfigEntity,
  SmartRuleEntity, TrustedLocationEntity,
  TrustedWifiEntity, TrustedBluetoothEntity,
  TimeRuleEntity, IntruderLogEntity,
  UnlockEventEntity, FaceTemplateEntity,
  TempAccessCodeEntity, SettingsEntity
- PinHashManager class:
  PBKDF2 hashing implementation
  KeyStore integration for secure storage
  Constant time comparison method
  Salt generation and storage
- SmartRulesEngine class:
  Evaluate all rules for given app and context
  GeofencingClient integration
  WiFi state checking logic
  Bluetooth state checking logic
  Time rule evaluation logic
- FaceRecognitionManager class:
  CameraX session management for face unlock
  ML Kit face detector configuration
  Liveness detection implementation
  Face enrollment capture flow
  Face comparison logic
- FacePresenceMonitor foreground service:
  Continuous front camera monitoring
  Unknown face detection and response
  Battery efficient frame sampling
- IntruderCaptureManager class:
  Silent CameraX photo capture
  EncryptedFile storage management
  ML Kit face crop for thumbnail
  Metadata recording to Room
- KnockPatternRecognizer class:
  Tap timing recording and storage
  Pattern comparison with tolerance
  Timeout and reset logic
- VoicePassphraseManager class:
  SpeechRecognizer integration
  Passphrase enrollment flow
  Recognition with noise filtering
- FakeCrashOverlay custom View:
  Pixel perfect system crash dialog replica
  Gesture detector for bypass sequences
  Volume button listener
- DecoyScreenManager class:
  App specific decoy content display
  Secret gesture detection
- GeofenceManager class:
  GeofencingClient setup and management
  Geofence registration for all trusted locations
  Entry and exit event handling
- WifiBroadcastReceiver class:
  WiFi state change detection
  SSID comparison against trusted list
- BluetoothStateReceiver class:
  Device connection state monitoring
  Trusted device comparison
- TempAccessCodeManager class:
  Secure code generation
  Expiry and usage limit enforcement
  Code validation logic
- AnalyticsEngine class:
  Unlock event aggregation queries
  Privacy score computation algorithm
  Insight generation logic
- ManufacturerGuideProvider class:
  Per manufacturer battery optimization guides
  Samsung, Xiaomi, OnePlus, Oppo, Vivo, Huawei
- BackupManager class:
  Encrypted settings export to file
  Google Drive integration
  Import and validation logic
- BootReceiver BroadcastReceiver:
  Restart AccessibilityService after device boot
  Restart face presence monitor if was active
- RecyclerView Adapters with DiffUtil for:
  Protected apps grid, intruder log list,
  smart rules list, analytics lists,
  temp access codes list, app selection list
- All lock overlay custom Views:
  PinOverlayView, PatternOverlayView,
  FaceOverlayView, KnockOverlayView,
  VoiceOverlayView, FingerprintOverlayView
- AndroidManifest.xml with all permissions,
  service declarations, receiver declarations,
  accessibility service metadata XML,
  overlay permission declaration
- accessibility_service_config.xml resource file
- All XML layout files with Material Design 3
- Navigation graph with all destinations
- Gradle build files with all dependencies
- colors.xml, themes.xml, strings.xml, dimens.xml
- Proguard rules for ML Kit, CameraX, Room

EDGE CASES TO HANDLE:
- Accessibility service killed by system:
  Detect service not running on app open
  Show prominent warning with re-enable button
  Guide to manufacturer battery settings
  Cannot protect apps without this service
- SYSTEM_ALERT_WINDOW denied:
  Cannot show overlays without this permission
  Guide user through enabling with screenshots
  App functionally useless without it so be clear
- App opened before accessibility detects it:
  Race condition: app briefly visible before lock
  Minimize by keeping service response under 100ms
  Pre-cache protected apps list in memory
  Never query Room on main thread
- Pattern grid touch conflict with system gestures:
  Handle edge gesture conflicts on Android 10+
  Use WindowInsets to detect gesture zones
  Adjust pattern grid to avoid conflict areas
- Face unlock in very low light:
  Detect ambient light level before attempting
  Show "Poor lighting" message if too dark
  Fall back to PIN gracefully
- Face unlock fails after appearance change:
  Haircut, glasses, beard changes face template
  Detect consistent failures over 10 attempts
  Prompt user to re-enroll face with explanation
- Knock pattern fails due to surface vibration:
  Walking or vehicle vibration causes phantom taps
  Use accelerometer to detect ambient vibration
  Warn user of unreliable environment
  Auto switch to PIN in high vibration context
- Voice passphrase fails in noisy environment:
  Ambient noise level detection before listening
  If noise above threshold show:
  "Too noisy for voice unlock — use PIN"
- Fake crash screen detected as overlay:
  Some Android versions show overlay indicator
  Use TYPE_ACCESSIBILITY_OVERLAY which hides this
  Test on multiple Android versions thoroughly
- Protected app updates and changes package:
  Monitor package change broadcasts
  Handle app update: keep lock config
  Handle app uninstall: clean up config
  Handle app reinstall: restore config
- Multiple apps launched rapidly:
  Queue lock screens if multiple apps opened
  Show one at a time in order of launch
  Never stack overlays causing confusion
- Lock screen shown over lock screen:
  Detect if lock overlay already showing
  Never create duplicate overlay instances
  Singleton overlay manager enforces this
- Device admin or MDM conflicts:
  Detect if device managed by enterprise MDM
  Show compatibility warning if conflicts detected
  Some features may be restricted by MDM policy
- Split screen and multi window modes:
  Detect multi window from WindowMetrics
  Lock both windows if either contains protected app
  Handle picture-in-picture window separately
- Android manufacturer overlays MIUI OneUI etc:
  Test and handle manufacturer specific behaviors
  MIUI: requires autostart permission prominently
  Samsung: background app management whitelist
  OnePlus: battery optimization exemption needed
  Provide manufacturer specific setup guides
- Accessibility service update needed:
  On Android OS update service may need restart
  Detect version change and prompt service restart
  Handle changed Accessibility API behaviors
- Brute force via ADB or developer options:
  Cannot fully prevent ADB access on unlocked devices
  Encrypt all sensitive data so ADB data is useless
  Warn users to disable developer options
- App data backup via ADB extracts Room database:
  Mark Room database as allowBackup false
  Use android:allowBackup=false in manifest
  Encrypt all Room data at rest

Follow clean architecture principles, add meaningful
comments throughout all files, ensure the app
compiles and runs without errors on Android SDK 26
and above, and deliver a product that makes privacy
feel effortless for the owner and completely
impenetrable for anyone else — a security layer
so intelligent it disappears when you need it gone
and so solid it never yields when you need it firm.