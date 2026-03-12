You are an expert Android developer, physics simulation
engineer, OpenGL graphics programmer, and UI/UX designer.
Build a complete, production-ready, visually stunning
Home Launcher application called "Orbit" in Kotlin using
Android Studio with the following specifications:

CONCEPT:
Orbit replaces the Android home screen with a living
solar system metaphor where apps orbit the user like
planets around a sun. The launcher combines physics
based orbital animation, AI powered context awareness,
15+ gesture shortcuts, smart focus modes, and a deeply
intelligent app organization system that learns usage
patterns and adapts in real time. Every interaction
should feel like touching a living universe — fluid,
responsive, and deeply satisfying. This is not an
app — it is the operating environment the user lives
inside every single day.

CRITICAL LAUNCHER SETUP:
- Activity must declare intent filter:
  action: android.intent.action.MAIN
  category: android.intent.category.HOME
  category: android.intent.category.DEFAULT
- This makes Orbit selectable as default launcher
- Request to set as default launcher on first launch
- Handle launcher replacement gracefully

SCREENS AND SYSTEMS:

1. ORBIT HOME SCREEN — CORE ENGINE
   The home screen is a single GLSurfaceView
   rendering the entire orbital system in OpenGL ES 2.0
   with a Canvas overlay for UI elements.

   OPENGL RENDERING LAYERS in order back to front:
   
   LAYER 1 — DEEP SPACE BACKGROUND:
   · Starfield: 2000 stars at random positions
     Each star: position vec2, brightness float,
     twinkle speed float, size float
     Stars rendered as point sprites with
     Gaussian brightness falloff shader
     Twinkle: brightness oscillates using
     sin(time * twinkleSpeed + phaseOffset)
   · Nebula clouds: 3 large Gaussian blur blobs
     Colors extracted from top 3 app icon colors
     using Palette API updated hourly
     Rendered as fullscreen quad with fragment
     shader using multiple layered noise functions
     Perlin noise generates organic cloud shapes
   · Aurora effect at night (10pm-5am):
     Vertical color bands in green and purple
     Animated using sine wave distortion shader
     Intensity varies with time of night
   · Time of day color grading:
     Dawn 5am-8am: warm purple #1a0a2e to orange
     Day 8am-6pm: deep blue #000428 to #004e92
     Dusk 6pm-9pm: crimson #0f0c29 to amber
     Night 9pm-5am: pure black #000000 to #0a0a1a
     Color interpolated smoothly over 30 minutes
     at each transition boundary

   LAYER 2 — ORBIT RINGS:
   · Three elliptical rings rendered as line loops
     Inner ring: radius 280px from center
     Middle ring: radius 480px from center
     Outer ring: radius 680px from center
   · Ring rendering: dashed line with glow effect
     Fragment shader adds Gaussian glow along path
     Glow color: matches current time palette
   · Rings slowly rotate: inner 0.5°/sec,
     middle 0.3°/sec, outer 0.2°/sec
     Rotation direction: inner CW, middle CCW,
     outer CW for visual distinction

   LAYER 3 — ORBITAL BODIES (App Planets):
   · Each app represented as textured sphere quad
     Texture: app icon rendered onto circle bitmap
     with rounded edges and glow border
   · Planet size based on usage frequency:
     Most used: 72dp diameter
     Frequently used: 56dp diameter
     Occasionally used: 44dp diameter
     Rarely used: 32dp diameter
     Size updates daily based on UsageStats
   · Planet position calculated per frame:
     angle = baseAngle + (angularVelocity * time)
     x = centerX + orbitRadius * cos(angle)
     y = centerY + orbitRadius * sin(angle)
   · Angular velocity based on recency:
     Used today: 0.8°/second
     Used this week: 0.5°/second
     Used this month: 0.3°/second
     Used rarely: 0.15°/second
   · Planet glow: point light shader around icon
     Glow color extracted from icon dominant color
     Glow intensity pulses slowly: 2 second period
   · App label below planet:
     Shown when orbit is slow or zoomed in
     Hidden when orbit is fast
     Font size proportional to planet size
   · Notification orbs:
     Unread notifications shown as small colored
     circles orbiting their parent planet
     Orb orbits planet at radius 1.5x planet size
     Orb color by category: message blue, alert red
     Count badge on orb if more than 1 notification

   LAYER 4 — CENTER IDENTITY ELEMENT:
   · User avatar or initial circle at exact center
     64dp diameter with warm golden ring border
     Ring animated: rotating gradient border
   · Time display orbiting center at 120px radius:
     Current time as text node on small orbit
     Orbit period: 60 seconds (one full rotation)
   · Weather icon orbiting at 90px different angle
   · Battery arc: partial ring around center
     Arc length proportional to battery percentage
     Color: green above 50%, amber 20-50%, red below
   · Connectivity dots: tiny indicators for
     WiFi, mobile data, Bluetooth at center edge

   LAYER 5 — CANVAS UI OVERLAY:
   · Notification orb tap targets drawn in Canvas
   · Focus mode indicator top left
   · Search hint text bottom center
   · Quick ring dock at bottom
   · Gesture hint arrows fade in for new users

   PHYSICS SIMULATION:
   · All orbital positions computed in PhysicsEngine
     class running on dedicated background thread
   · Frame data passed to GL thread via atomic
     reference to avoid synchronization overhead
   · Touch interaction creates gravitational pull:
     Finger on screen pulls nearby planets slightly
     toward touch point using inverse square law:
     force = G * mass / distance²
     Planets spring back when finger lifted
     Spring constant: 0.15, damping: 0.85
   · Planet collision avoidance:
     If two planets get within 80% of sum of radii
     apply repulsion force to separate them
     Prevents icon pile-up during fast orbit

   PARALLAX TILT EFFECT:
   · SensorManager TYPE_ROTATION_VECTOR
   · Extract pitch and roll from rotation matrix
   · Map pitch to vertical parallax offset
   · Map roll to horizontal parallax offset
   · Different layers move at different rates:
     Stars: 0.3x parallax factor (slowest)
     Nebula: 0.5x parallax factor
     Outer orbit: 0.7x parallax factor
     Middle orbit: 0.85x parallax factor
     Inner orbit: 1.0x parallax factor (most)
   · Creates convincing 3D depth illusion
   · Smoothed with low pass filter alpha 0.1

   ZOOM LEVELS:
   · Normal view: all three orbits visible
   · Pinch IN (scale < 0.7):
     Zoom into inner orbit
     Outer orbits scale out and fade
     Inner planets grow larger showing app cards
     App cards show: icon, name, last used time,
     unread count, quick actions row
   · Pinch OUT (scale > 1.5):
     Galaxy view: all apps as tiny stars
     Constellation groupings appear:
     Lines connect apps of same category
     Constellation name label appears
     Categories: Social, Work, Entertainment,
     Productivity, Finance, Health, System
   · Smooth zoom transition: ValueAnimator
     with AccelerateDecelerateInterpolator
   · Two finger rotate: rotates entire star map
     All orbits and background rotate together

2. GESTURE RECOGNITION SYSTEM
   GestureEngine class processes all touch events
   on the home screen using a state machine:

   GESTURE DETECTOR STATE MACHINE:
   States: IDLE, TOUCHING, SWIPING, DRAGGING,
           MULTI_TOUCH, LOCKED
   
   SINGLE FINGER SWIPES detected by:
   · Record touch down position and time
   · On touch up: compute deltaX deltaY velocity
   · Classify by primary direction and speed:
     Minimum swipe distance: 80dp
     Minimum swipe velocity: 500dp/second

   SWIPE UP (deltaY < -80dp, primarily vertical):
   · Trigger App Drawer opening animation
   · Drawer slides up from bottom using
     ObjectAnimator on translationY property
   · Spring overshoot: interpolator with
     tension 300 and friction 20

   SWIPE DOWN (deltaY > 80dp, primarily vertical):
   · Expand system notification shade using:
     StatusBarManager.expandNotificationsPanel()
     or reflection on older Android versions

   SWIPE LEFT (deltaX < -80dp, primarily horizontal):
   · Slide Today Screen in from right
   · Home screen slides partially left
   · Today screen slides in with parallax effect

   SWIPE RIGHT (deltaX > 80dp, primarily horizontal):
   · Slide AI Assistant Screen in from left
   · Mirror of left swipe animation

   DIAGONAL SWIPE UP-LEFT:
   · Angle between 225° and 270° from positive X
   · Open Recent Apps as 3D card stack:
     Cards fly in from bottom-left corner
     Each card: app screenshot thumbnail
     Swipe card up to dismiss
     Tap card to switch to app
   · Uses ActivityManager.getRecentTasks() for list

   DIAGONAL SWIPE UP-RIGHT:
   · Angle between 270° and 315°
   · Launch camera intent instantly:
     MediaStore.ACTION_IMAGE_CAPTURE
     Or direct to camera app package

   TWO FINGER SWIPE DOWN:
   · Both fingers moving down simultaneously
   · Toggle Do Not Disturb mode:
     NotificationManager.setInterruptionFilter()
   · Visual confirmation: moon icon animation

   TWO FINGER SWIPE UP:
   · Both fingers moving up simultaneously
   · Show brightness slider overlay:
     Custom slider appears at top of screen
     Drag to adjust: Settings.System.SCREEN_BRIGHTNESS
     Dismiss after 2 seconds of no interaction

   THREE FINGER SWIPES:
   · Left: send previous track broadcast to
     MediaSessionManager active session
   · Right: send next track broadcast
   · Up: expand full media player overlay
     Shows current track, progress, controls
     Connects to MediaSession for controls

   CIRCLE DRAW GESTURE:
   · Track touch path over 600ms
   · Detect closed loop using convex hull area
   · If loop area > 10000px²: trigger quick note
   · Quick note overlay slides in: single line
     text input for rapid note capture
   · Saved to notes app via ContentProvider

   DOUBLE TAP HOME SCREEN:
   · TapTimeout: 300ms between taps
   · Lock screen immediately:
     DevicePolicyManager.lockNow() if admin
     or PowerManager.goToSleep() with reflection
   · Haptic confirmation before locking

   LONG PRESS HOME SCREEN:
   · After 600ms hold with no movement
   · Enter customization mode:
     Orbits slow down to 20% speed
     Edit grid overlay appears
     App planets show drag handles
     Background dims to 70% opacity

   NAVIGATION PILL GESTURES:
   · Custom View at bottom replaces nav bar
   · Height 36dp, width 120dp, corner radius 18dp
   · Pill has its own GestureDetector:
     Swipe LEFT on pill: back action
       sendKeyEvent(KEYCODE_BACK)
     Swipe RIGHT on pill: recent apps
     TAP pill: home (already home = scroll top)
     LONG PRESS pill: launch Gemini assistant
     SWIPE UP on pill: open app drawer
     HOLD AND SWIPE LEFT/RIGHT on pill:
       App switcher: carousel of recent apps
       Finger position selects which app to switch

   APP ICON INDIVIDUAL GESTURES:
   · Each planet has its own touch zone
   · Touch detected when finger within planet radius
   · GestureDetector per planet:
     TAP: open app via LauncherApps
     SWIPE UP from planet: open app (alternative)
     SWIPE DOWN from planet: open app info
       Intent(Settings.ACTION_APPLICATION_DETAILS)
     SWIPE LEFT from planet: share app
       Intent.ACTION_SEND with package name
     SWIPE RIGHT from planet: uninstall prompt
       Intent(Intent.ACTION_DELETE)
     LONG PRESS planet: enter drag mode
       Planet detaches from orbit
       Follows finger with spring physics
       Drop on orbit ring: reassign orbit
       Drop on another planet: create folder
       Drop on quick ring: add to dock
     DOUBLE TAP planet: open app last session
       or open app to last used screen if supported

3. TODAY SCREEN
   Slides in from right when swiping left on home.
   Full screen scrollable content:

   GREETING HEADER:
   · "Good [morning/afternoon/evening], [Name]"
   · Name from Google Account or device settings
   · Current time large display
   · Current date and day of week

   WEATHER CARD:
   · Current temperature and condition
   · Weather icon animated: sun rays rotate,
     rain drops fall, clouds drift
   · Hourly forecast: horizontal scroll
     Each hour: time, icon, temperature
   · High and low for today
   · Rain probability if relevant
   · Data from OpenWeatherMap API
   · Location from FusedLocationProvider

   CALENDAR TIMELINE:
   · Today's events in time order
   · Each event card:
     - Color dot matching calendar color
     - Event title and time
     - Location if set
     - Duration bar visualization
   · Current time indicator line across timeline
   · "No more events today" at end of list
   · Tap event: opens Google Calendar

   TASKS SECTION:
   · Top 5 priority tasks from device
   · Read from Google Tasks API if authorized
   · Or from local Room task database
   · Each task: checkbox, title, due time
   · Tap checkbox to complete with animation
   · Add quick task: single line input at bottom
   · Overdue tasks shown in red

   AI MORNING BRIEFING CARD (shown before 10am):
   · Gemini AI generated daily summary:
     "You have 3 meetings today starting at 9am.
     Traffic to work is 25 minutes. High of 32°C
     with afternoon thunderstorms expected."
   · Generated on first unlock each day
   · Cached in Room for that day
   · Refresh button for new generation

   COMMUTE CARD (shown 7am-9am and 5pm-7pm):
   · Saved home and work locations
   · Real time travel time estimate
   · Transport mode selector: drive, transit, walk
   · "Leave now" vs "Leave in 15 min" suggestion

   WIDGET STACK:
   · Vertically stacked widget cards
   · Each card swipeable left to see next widget
   · Default widgets: Music, Photos, Contacts,
     Notes, Fitness, Finance
   · Each widget: 160dp tall card with content
   · Drag widgets to reorder
   · Add/remove widgets from edit mode

4. AI ASSISTANT SCREEN
   Slides in from left when swiping right on home.

   ASSISTANT INTERFACE:
   · Full screen dark background
   · Orbit constellation visualization behind UI
   · Always listening with subtle waveform pulse
   · Voice input: SpeechRecognizer continuous
   · Text input: keyboard appears on tap
   · Gemini API processes all queries

   SYSTEM PROMPT sent with every query:
   "You are the Orbit launcher AI assistant.
   Current context:
   Time: [current time]
   Location: [city name]
   Weather: [condition and temperature]
   Next calendar event: [event name and time]
   Recently used apps: [top 5 app names]
   Current focus mode: [mode name]
   Battery: [percentage]
   
   You can control the launcher and device.
   Available actions in JSON:
   open_app, set_alarm, send_message, play_music,
   navigate_to, create_note, set_reminder,
   change_focus_mode, control_smart_home,
   search_web, answer_question
   
   Respond with JSON:
   {
     speech_response: string,
     display_response: string,
     action: string or null,
     action_params: object or null,
     suggestions: array of 3 strings
   }"

   ACTION EXECUTION ENGINE:
   · Parse JSON response from Gemini
   · Execute action based on action field:
     open_app: LauncherApps.startMainActivity()
     set_alarm: AlarmManager or Clock app intent
     send_message: SMS or messaging app intent
     play_music: MediaSession playback command
     navigate_to: Google Maps navigation intent
     create_note: Notes app or Room database
     set_reminder: AlarmManager with notification
     change_focus_mode: FocusModeManager.activate()
     control_smart_home: Google Home API
     search_web: Browser intent with query
     answer_question: Display response only

   PROACTIVE SUGGESTIONS:
   · Every 30 minutes query Gemini for suggestions
   · Context sent: time, location, calendar, usage
   · Up to 3 suggestion chips shown below input:
     "You have a meeting in 20 minutes"
     "Traffic to work is heavy — leave now"
     "You haven't called Mom in 5 days"
   · Tap suggestion chip to act on it immediately

   CONVERSATION HISTORY:
   · Scrollable list of past interactions today
   · Each exchange: user query + assistant response
   · Action taken badge if action was executed
   · Clear history button

5. APP DRAWER SCREEN
   Slides up from bottom via swipe up on home.

   SPRING ANIMATION on open:
   · Drawer background slides up from bottom
   · Spring interpolator: tension 200 friction 20
   · App icons stagger in with 30ms delay each
   · Using RecyclerView item animator

   TOP SECTION — AI SUGGESTIONS:
   · 4-6 apps suggested by Gemini based on:
     Current time, location, day of week,
     recent usage, calendar events
   · Each suggestion: app icon, name, reason:
     "You usually open this at 8am"
     "Meeting in 30 min — open Calendar"
   · Horizontal scroll of suggestion cards
   · Refresh suggestions on every drawer open

   SEARCH BAR:
   · Prominent search at top with microphone
   · Real time search across:
     App names (fuzzy match)
     Contact names → open messaging
     Settings → open specific settings page
     Web search → browser fallback
   · Results appear as apps and actions

   VIEW SELECTOR tabs:
   · Grid: standard 4 or 5 column icon grid
   · Bubbles: category cloud visualization
   · List: alphabetical with index sidebar

   BUBBLE CATEGORY VIEW:
   · Circular bubbles for each app category
   · Bubble diameter proportional to total
     usage time of apps inside category
   · Bubbles arranged using force directed
     graph layout algorithm: bubbles repel
     each other and center on screen
   · Bubble colors: pastel gradient per category
   · Tap bubble: expands to show apps inside
     Expansion animation: bubble grows and apps
     appear inside with staggered fade in
   · Categories auto-detected from:
     App permissions, app store category,
     package name patterns

   ALPHABETICAL LIST VIEW:
   · All apps A-Z with fast scroll index sidebar
   · Index letters A-Z on right edge
   · Drag finger on index to fast scroll
   · Section headers for each letter
   · Search highlighted in list with yellow mark

   RECENTLY INSTALLED section:
   · New apps shown with "NEW" badge for 7 days
   · Installed date shown below app name

   HIDDEN APPS access:
   · Long press empty area in drawer: reveal mode
   · Hidden apps appear with translucent style
   · Toggle hide/unhide per app

6. QUICK RING DOCK
   Persistent curved dock at bottom of home screen.
   Always visible, never obscured by orbits.

   VISUAL DESIGN:
   · Frosted glass pill shape spanning full width
   · 5 app slots plus 1 center contextual slot
   · Slots: 56dp circular icons with label below
   · Subtle inner shadow and border glow
   · Semi-transparent to show orbit behind

   CENTER CONTEXTUAL SLOT:
   · SmartSlotEngine determines app each hour:
     5am-9am: default alarm clock app
     7am-9am: maps app if commute detected
     9am-6pm: calendar app on weekdays
     12pm-1pm: food delivery app (lunch)
     6pm-10pm: music or entertainment app
     10pm-6am: sleep/alarm app
   · Smooth icon cross-fade on slot change
   · Tap to open app, long press for alternatives

   APP SHORTCUTS on long press of slot:
   · ShortcutManager.getShortcuts() for each app
   · Popup menu of app shortcuts above slot
   · e.g. WhatsApp: New Message, New Call,
     Scan QR, Status
   · e.g. Maps: Navigate Home, Navigate Work,
     Explore Nearby

   UNREAD BADGE ORBS:
   · Notification count shown as glowing orb
   · Orb floats above app icon with count badge
   · Orb color matches notification category
   · Orb pulses gently to attract attention
   · Tap orb for inline notification preview

   DRAG AND DROP:
   · Drag any app from orbit or drawer onto ring
   · Ring slots highlight when draggable item near
   · Drop onto slot: replaces with spring animation
   · Drag off ring: removes from ring
   · Reorder by long press and drag between slots

7. FOCUS MODES SYSTEM
   FocusModeManager class handles all modes.
   Each mode transforms the entire launcher.

   WORK MODE:
   · Filter orbits: only work category apps visible
   · Social apps replaced with gray placeholder
   · Color scheme shifts to cooler blues and grays
   · Pomodoro timer widget appears on home:
     25min work, 5min break cycle
     Visual timer ring on home screen
   · Notification filter via NotificationManager:
     Allow: calls, calendar, work apps only
     Block: social, games, entertainment
   · Auto activate triggers:
     Arrive at work geofence location
     Connect to work WiFi network
     Scheduled time Mon-Fri 9am

   DRIVE MODE:
   · Home screen simplifies to 3 large tiles:
     Navigation (Maps)
     Music
     Phone
   · All tiles: extra large touch targets 150dp
   · No notification orbs (distraction)
   · Voice control mode activates automatically
   · All gestures disabled except large taps
   · Auto activate: connect to car Bluetooth
     or car WiFi, or speed > 15km/h from GPS

   SLEEP MODE:
   · Complete grayscale color filter applied:
     ColorMatrix with saturation = 0 applied
     via Paint.colorFilter on GL clear color
   · Home screen shows only:
     Clock large centered
     Next alarm time
     Battery percentage
   · Extreme DND: only alarm sounds allowed
   · Screen brightness forced to minimum
   · Blue light filter: warm color temperature
   · Auto activate: bedtime schedule + location
     at home geofence after 10pm

   WORKOUT MODE:
   · Fitness apps promoted to inner orbit:
     Google Fit, Strava, Nike Run, etc
     Detected by BODY_SENSORS permission pattern
   · Music player always visible as widget
   · Stopwatch and timer widget on home
   · Heart rate from connected watch if available
     via Health Connect API
   · Water reminder notification every 30 minutes
   · Auto activate: arrive at gym geofence
     or connect to gym WiFi network

   SOCIAL MODE:
   · Social and communication apps inner orbit
   · Recent contacts strip widget visible
   · Notification filters relaxed: all allowed
   · Warm color scheme: ambers and purples
   · Auto activate: weekend time schedule
     or arrive at specific social venues

   CUSTOM MODE BUILDER:
   · Name and icon color for mode
   · App filter: which apps visible in orbits
   · App promotions: which apps go to inner orbit
   · Theme: color scheme and background
   · Notification filter rules
   · Auto trigger conditions multi-select:
     Location geofence picker on map
     WiFi network from saved networks list
     Bluetooth device from paired list
     Time schedule with day picker
     Calendar event keyword match
   · Duration: manual, scheduled, or condition based

8. NOTIFICATION ORB SYSTEM
   NotificationOrbManager replaces status bar badges.

   NOTIFICATION LISTENER SERVICE:
   · Extend NotificationListenerService
   · onNotificationPosted: add orb to planet
   · onNotificationRemoved: remove orb from planet
   · Extract: packageName, title, text, category,
     color, icon, count from StatusBarNotification

   ORB CREATION per notification:
   · Find planet for packageName in orbit system
   · Create NotificationOrb data object:
     parentPlanet reference
     category color from notification color
     count of notifications for this app
     latest notification content
   · Orb rendered in OpenGL as small sphere
   · Orb orbits parent planet independently:
     orb_angle += 2.0°/frame (faster than planet)
     orb_radius = planet_radius * 1.6

   ORB INTERACTION:
   · Tap orb: InlineNotificationCard slides in
     Shows notification title and text
     Action buttons from notification actions
     Reply field if messaging notification
     Dismiss button
     Open app button
   · Swipe orb left: dismiss notification
     NotificationListenerService.cancelNotification()
   · Long press orb: expand all notifications
     from this app as scrollable card list

9. CUSTOMIZATION MODE
   Entered via long press on home screen.

   VISUAL CHANGES on enter:
   · All orbits decelerate to 20% speed over 500ms
   · Background dims with dark overlay 70% opacity
   · Edit handles appear on all draggable elements
   · Floating toolbar appears at top:
     Wallpaper, Widgets, Layout, Theme, Done buttons

   DRAG AND DROP in edit mode:
   · All planet icons show drag handles
   · Drag planet to different orbit ring:
     Detect which ring finger is near
     Snap to ring position with spring animation
     Planet now belongs to new orbit ring
   · Drag planet onto another planet:
     Folder creation animation:
     Both planets collide and merge into folder
     Folder planet pulses and shows stacked icons
   · Drag from drawer to home: adds to orbit
   · Drag off screen edge: removes from orbit

   ORBIT RING CUSTOMIZATION:
   · Tap orbit ring: ring settings popup
     Ring color picker
     Ring speed multiplier: 0.1x to 3x
     Ring direction: CW or CCW toggle
     Ring visibility: show or hide ring line
   · Add new orbit ring: plus button between rings
   · Maximum 5 orbit rings supported
   · Merge rings: drag one ring handle to another

   BACKGROUND CUSTOMIZATION:
   · SPACE THEMES:
     Deep Space: pure black with white stars
     Nebula: colored gas cloud simulation
     Aurora: northern lights simulation
     Galaxy: spiral galaxy background
     Minimal: subtle gradient only
     Abstract: geometric pattern background
   · CUSTOM PHOTO:
     Pick from gallery
     Photo split into depth layers:
     Background layer moves 0.3x on tilt
     Subject layer moves 0.7x on tilt
     Creates parallax depth from single image
   · VIDEO LOOP: pick short MP4 as background
     Decoded using MediaPlayer on surface
     Loops seamlessly with crossfade
   · TIME ADAPTIVE:
     Set different background per time period:
     Morning, Day, Evening, Night
     Transitions smoothly between periods
   · WEATHER REACTIVE:
     Clear: standard theme
     Rain: adds rain particle system in GL
     Snow: adds snow particle system
     Thunderstorm: adds lightning flash effects
     Storm detected from weather API updates

   LAYOUT MODES:
   · ORBIT (default): solar system described above
   · GRID: traditional 4×5 icon grid
     Smooth morph transition from orbit to grid:
     Planets fly from orbit positions to grid cells
     Using shared element style animation
     Positions interpolated over 600ms
   · STACK: vertical scrollable app cards
     Each card: large icon, name, description
     Cards stack with depth effect
   · FLOW: horizontal river of app icons
     Continuous scrolling ticker of apps
     Speed adjustable
   · ZEN: minimal — only 3 apps visible
     Large centered icons with space between
     Focus on essential three only
   · CUSTOM: user places apps freely anywhere
     No grid or orbit constraint
     Absolute position stored per app

   WIDGET PLACEMENT:
   · Long press empty orbit space: add widget
   · Android AppWidgetHost and AppWidgetManager
   · Widget picker shows all available widgets
   · Place widget between orbit rings
   · Pinch widget to resize within constraints
   · Widget transparency slider: 0% to 100%
   · Widget blur background option

   THEME CUSTOMIZATION:
   · Accent color: full color wheel picker
   · Icon pack: enumerate installed icon packs
     via intent query for ADW/Nova icon packs
   · App label style: show, hide, below, overlay
   · Font selector for labels
   · Orbit line style: solid, dashed, dotted, glow
   · Planet border style: none, thin, thick, glow
   · Quick ring style: glass, solid, minimal, hidden

10. STATISTICS AND INSIGHTS SCREEN
    Accessible from top bar menu on home screen.

    SCREEN TIME SECTION:
    · Bar chart: screen time per app last 7 days
    · Read from UsageStatsManager
    · Total daily average highlighted
    · Comparison to last week percentage change

    UNLOCK FREQUENCY:
    · Heatmap: 7 days × 24 hours grid
    · Color intensity = unlock frequency per hour
    · Shows patterns: when phone used most

    GESTURE USAGE:
    · Pie chart of most used gestures
    · "You swipe up to app drawer 47 times/day"
    · "You use AI assistant 12 times/day"

    FOCUS MODE EFFECTIVENESS:
    · Time spent in each focus mode
    · Notifications blocked count per mode
    · "Work mode saved you 45 interruptions"

    APP PROMOTION HISTORY:
    · Chart showing apps moving between orbits
    · Rising apps: recently promoted to inner
    · Falling apps: demoted by lack of use

    DIGITAL WELLNESS:
    · Total daily screen time with trend
    · Most used app percentage bar
    · Longest phone free period today
    · Recommendations from Gemini:
      Send usage stats summary to Gemini
      Receive personalized suggestions:
      "Consider limiting social media to 1 hour"

    TIME LIMIT SETUP:
    · Per app daily time limits
    · UsageStatsManager tracking against limits
    · Notification when approaching limit
    · Lock app overlay when limit reached:
      Shows time used and reset countdown

ORBITAL PHYSICS ENGINE DETAIL:

OrbitPhysicsEngine class running on HandlerThread:

DATA STRUCTURES:
· OrbitBody {
    appPackage: String
    orbitRing: Int (0=inner, 1=middle, 2=outer)
    baseAngle: Float
    angularVelocity: Float
    radius: Float
    mass: Float
    x: Float (computed)
    y: Float (computed)
    velocityX: Float (for touch gravity)
    velocityY: Float (for touch gravity)
  }

PHYSICS UPDATE LOOP at 60fps:
· For each OrbitBody:
  1. Base orbital motion:
     body.baseAngle += body.angularVelocity * deltaTime
  2. Gravity toward orbit ring:
     ringX = centerX + body.orbitRadius * cos(body.baseAngle)
     ringY = centerY + body.orbitRadius * sin(body.baseAngle)
     dx = ringX - body.x
     dy = ringY - body.y
     body.velocityX += dx * ORBIT_SPRING * deltaTime
     body.velocityY += dy * ORBIT_SPRING * deltaTime
  3. Touch gravity if finger on screen:
     dx = touchX - body.x
     dy = touchY - body.y
     dist = sqrt(dx² + dy²)
     force = TOUCH_GRAVITY / (dist² + 1)
     body.velocityX += dx * force * deltaTime
     body.velocityY += dy * force * deltaTime
  4. Planet repulsion between planets:
     For each other planet within 120px:
     Apply repulsion force inversely proportional
     to distance between planet centers
  5. Velocity damping:
     body.velocityX *= DAMPING (0.85 per frame)
     body.velocityY *= DAMPING
  6. Position integration:
     body.x += body.velocityX * deltaTime
     body.y += body.velocityY * deltaTime

USAGE BASED ORBIT ASSIGNMENT:
· Query UsageStatsManager weekly usage
· Sort apps by total foreground time
· Top 8 apps: assign to inner orbit (ring 0)
· Next 12 apps: assign to middle orbit (ring 1)
· All remaining: assign to outer orbit (ring 2)
· Recalculate assignment weekly via WorkManager
· Smooth transition: animate to new orbit ring
  over 2000ms when ring changes

SMART APP SUGGESTION ENGINE:
· SuggestionEngine class:
  Collects features per hour of day:
  apps used, location cluster, day of week,
  calendar event type, recent usage patterns
· Sends feature summary to Gemini API:
  "Given these usage patterns and current context:
  [feature JSON], suggest the 6 most relevant
  apps for the user right now. Return JSON array
  of package names with one sentence reasons."
· Cache suggestions per context hash in Room
· Refresh every 30 minutes if context changed

TECHNICAL REQUIREMENTS:
- Language: Kotlin
- Architecture: Clean Architecture with Presentation,
  Domain, and Data layers
- ViewModel, LiveData, StateFlow, Kotlin Coroutines
- Home Screen: GLSurfaceView with OpenGL ES 2.0
  for orbital rendering and space background
  Canvas overlay for UI elements and touch targets
- Physics: Custom OrbitPhysicsEngine on HandlerThread
  running at 60fps with Choreographer sync
- Gestures: Custom GestureEngine state machine
  processing all multi-touch events
- Launcher: LauncherApps API for app list and launch
  ShortcutManager for app shortcuts
  PackageManager for app info and icons
- Notifications: NotificationListenerService
  for orb system
- Usage: UsageStatsManager for orbit assignment
  and analytics
- Widgets: AppWidgetHost and AppWidgetManager
- Focus Modes: FocusModeManager coordinating
  GeofencingClient, WifiManager, BluetoothAdapter,
  NotificationManager, ColorMatrix filter
- AI: Gemini API for assistant, suggestions,
  briefings, wellness insights
- Location: FusedLocationProviderClient
- Background: WorkManager for orbit recalculation,
  suggestion refresh, analytics aggregation
- Sensors: SensorManager rotation vector for parallax
- Database: Room for all persistent state:
  OrbitAssignmentEntity, FocusModeEntity,
  GestureConfigEntity, WidgetPlacementEntity,
  NotificationOrbEntity, SuggestionCacheEntity,
  AppUsageEntity, CustomizationEntity
- Dependency Injection: Hilt
- Min SDK: 26, Target SDK: 34

PERMISSIONS REQUIRED:
- android.permission.BIND_NOTIFICATION_LISTENER_SERVICE
- android.permission.PACKAGE_USAGE_STATS
- android.permission.BIND_APPWIDGET
- android.permission.ACCESS_FINE_LOCATION
- android.permission.ACCESS_BACKGROUND_LOCATION
- android.permission.ACCESS_WIFI_STATE
- android.permission.BLUETOOTH
- android.permission.BLUETOOTH_CONNECT (SDK 31+)
- android.permission.FOREGROUND_SERVICE
- android.permission.RECEIVE_BOOT_COMPLETED
- android.permission.SET_WALLPAPER
- android.permission.VIBRATE
- android.permission.POST_NOTIFICATIONS
- android.permission.INTERNET
- android.permission.BIND_WALLPAPER
- android.permission.READ_EXTERNAL_STORAGE (SDK 26-32)
- android.permission.READ_MEDIA_IMAGES (SDK 33+)
- android.permission.CAMERA (for quick camera gesture)
- android.permission.RECORD_AUDIO (AI voice input)
- android.permission.CHANGE_NETWORK_STATE (WiFi)

GENERATE ALL FILES INCLUDING:
- MainActivity.kt: single activity with GLSurfaceView
  and Canvas overlay for home screen
- OrbitRenderer.kt: OpenGL ES 2.0 renderer class
  implementing GLSurfaceView.Renderer
  All GLSL vertex and fragment shaders as strings
  Starfield, nebula, aurora, orbit ring, planet
  glow, notification orb rendering
- OrbitPhysicsEngine.kt: physics simulation on
  HandlerThread with full orbital mechanics
- GestureEngine.kt: complete gesture state machine
  All 15+ gesture recognizers implemented
- LauncherActivity.kt: home activity with
  HOME and DEFAULT intent filters
- TodayFragment.kt: today screen with all widgets
- AIAssistantFragment.kt: Gemini powered assistant
- AppDrawerFragment.kt: drawer with all view modes
- FocusModeManager.kt: all 6 modes with triggers
- NotificationOrbManager.kt: notification to orb
- VaultNotificationListenerService.kt extending
  NotificationListenerService
- CustomizationManager.kt: edit mode handling
- OrbitAssignmentEngine.kt: usage based assignment
- SuggestionEngine.kt: Gemini app suggestions
- SmartSlotEngine.kt: quick ring center slot logic
- GestureConfigRepository.kt: custom gesture storage
- AppWidgetHostManager.kt: widget management
- WeatherRepository.kt: OpenWeatherMap API via Retrofit
- GeminiAssistantService.kt: all Gemini API calls
- UsageAnalyticsEngine.kt: stats computation
- ParallaxEngine.kt: tilt sensor to parallax mapping
- SpaceBackgroundRenderer.kt: time/weather reactive
  background with Perlin noise nebula generation
- OrbitLayoutMorphAnimator.kt: smooth transition
  between orbit and grid and other layouts
- Room Database with complete schema
- All DAO interfaces and Entity classes
- All ViewModel classes for each screen
- Use Cases for Clean Architecture domain layer
- RecyclerView Adapters for app drawer list/grid
- Custom Views: NavigationPill, NotificationOrbCard,
  InlineNotificationCard, FocusModeCard,
  WeatherWidget, CalendarWidget, MusicWidget
- BroadcastReceiver for package changes and boot
- WorkManager Workers for orbit recalculation,
  suggestion refresh, analytics computation
- GLSL shader files: starfield.vert, starfield.frag,
  nebula.frag, orbit_ring.frag, planet.frag,
  notification_orb.frag, aurora.frag
- AndroidManifest.xml with launcher intent filter,
  all permissions, service declarations,
  notification listener, widget host declarations
- All XML layout files with Material Design 3
- Navigation graph with all destinations
- Gradle build files with all dependencies
- colors.xml, themes.xml, strings.xml, dimens.xml
- launcher_config.xml for home category declaration
- Proguard rules for OpenGL and Gemini SDK

EDGE CASES TO HANDLE:
- Launcher not set as default:
  Detect via RoleManager.isRoleHeld(ROLE_HOME)
  Show prominent setup guide on first launch
  Graceful fallback: works as regular app if not default
- App drawer with 300+ apps installed:
  Paginate with RecyclerView and Paging 3
  Virtual scroll for performance
  Icon loading on demand with Coil caching
- OpenGL not supported or context lost:
  GLSurfaceView.Renderer.onSurfaceCreated called again
  Recreate all textures and buffers completely
  Fallback to Canvas rendering if GL fails repeatedly
- Orbit physics divergence:
  If any planet velocity exceeds 2000px/second
  Reset velocity to zero and re-anchor to orbit
  Prevents runaway physics from touch interaction
- Package installed or uninstalled while running:
  BroadcastReceiver for ACTION_PACKAGE_ADDED
  ACTION_PACKAGE_REMOVED ACTION_PACKAGE_CHANGED
  Update orbit assignments and drawer immediately
  Animate new app appearing in outer orbit
- Notification listener not granted:
  Disable notification orb system gracefully
  Show setup prompt in customization screen
  All other features work without this permission
- Usage stats not granted:
  Fall back to frequency counting in Room Database
  Track app opens via LauncherApps callbacks
  Less accurate but functional orbit assignment
- Widget provider crashes or becomes unavailable:
  AppWidgetHost handles RemoteViews exceptions
  Show placeholder widget with reload button
  Never crash entire launcher for widget failure
- Device rotation while in customization mode:
  Preserve all drag positions on rotation
  Recalculate orbit positions for new dimensions
  Animate smoothly to new layout on rotate
- System night mode changes:
  Register for UiModeManager.MODE_NIGHT_YES
  Update space background color grading smoothly
  Transition all UI colors via ValueAnimator
- Memory pressure from GL textures:
  Implement GLTextureCache with LRU eviction
  Reduce texture resolution on low memory signal
  Respond to onTrimMemory levels appropriately
- Very slow device: frame rate below 30fps:
  Detect sustained low FPS via frame timing
  Automatically reduce particle counts
  Simplify nebula shader to cheaper version
  Disable parallax effect on very slow devices
- Focus mode conflict: two modes triggered same time:
  Priority order: Drive > Sleep > Work > Workout
  > Social > Custom
  Only highest priority mode activates
  Show notification: other mode waiting
- Gesture conflicts with system gestures:
  Android 10+ edge gestures conflict with
  left and right swipe gestures
  Use WindowInsets to detect gesture exclusion zones
  Adjust swipe detection start zone accordingly
  Exclude bottom 40px for system pill gesture
- Launcher killed by system in background:
  Android may kill launcher process
  Recreate state from Room Database on restart
  Orbit positions restore from last saved state
  User should not notice the restart
- First launch with zero usage data:
  No UsageStats available for new users
  Assign apps to orbits by install date instead
  Most recently installed to inner orbit
  Show onboarding to explain orbit concept
- Screen always on devices kiosks:
  GL surface continuously rendering drains battery
  Detect no interaction for 5 minutes
  Reduce to 10fps idle mode: less physics updates
  Resume 60fps immediately on touch

Follow clean architecture principles, add meaningful
comments throughout all files, ensure the app
compiles and runs without errors on Android SDK 26
and above, and deliver a product that makes every
person who installs it feel like they have entered
a new dimension of what a phone can be — a living
intelligent universe that wraps around their life,
anticipates their needs, and turns every interaction
with their device into something genuinely
extraordinary and deeply personal.