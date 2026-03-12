You are an expert Android developer, computational
photography engineer, and UI/UX designer. Build a
complete, production-ready, visually stunning Camera
application called "Lens" in Kotlin using Android Studio
with the following specifications:

CONCEPT:
Lens transforms the phone camera from a passive recording
tool into an intelligent photography coach. AI understands
what the camera sees in real time and guides the user to
capture the perfect shot every time — suggesting modes,
composition, lighting, and settings before the shutter
is pressed. The app should feel premium, responsive,
and creatively empowering — like having a professional
photographer coaching you through every shot.

SCREENS:

1. MAIN VIEWFINDER SCREEN
   - Full screen immersive CameraX preview with no
     system UI visible during capture
   - AI Scene Detection overlay at top:
     · Real time ML Kit image labeling on preview frames
     · Scene badge appears with icon and label:
       🌅 Sunset — "Golden hour — try silhouette mode"
       🍔 Food — "Food detected — switching to macro"
       👤 Portrait — "Person detected — face mode on"
       🌿 Nature — "Nature scene — try long exposure"
       🌃 Night — "Low light — enabling night mode"
       🐾 Animal — "Pet detected — burst mode ready"
       🏛️ Architecture — "Building — try wide angle"
       🌊 Water — "Water scene — try slow shutter"
     · Badge animates in smoothly from top
     · Auto switches shooting mode based on detection
     · User can disable auto switch in settings
   - Real time composition overlay system:
     · Rule of thirds grid: subtle white lines toggle
     · Golden ratio spiral overlay toggle
     · Horizon level indicator: color coded line
       Green when level, red when tilted with degree
     · Center crosshair for precise framing
     · All overlays toggled via long press on viewfinder
   - Live AI composition tip bar below scene badge:
     · Gemini analyzes framing every 3 seconds
     · Shows single actionable tip:
       "Move slightly left for better composition"
       "Subject too centered — use rule of thirds"
       "Horizon tilted 4 degrees — rotate camera"
       "Backlit subject — try fill flash or reposition"
       "Too much empty space above subject — tilt down"
     · Tip fades after 4 seconds, refreshes on movement
   - Live histogram overlay:
     · Small RGB histogram in corner
     · Toggle visibility with tap
     · Highlights overexposed areas in red zebra pattern
   - Gesture controls:
     · Pinch to zoom: smooth optical then digital zoom
       with zoom level indicator bar
     · Tap anywhere to focus: animated square focus ring
       with focus confirmation pulse
     · Long press to lock focus and exposure: AE/AF lock
       badge appears
     · Double tap to flip front/rear camera with
       smooth flip animation
     · Swipe up to reveal quick settings panel
     · Swipe left/right to change shooting mode
     · Volume up/down: configurable as shutter or zoom
   - Live shot quality score:
     · Score meter 0 to 100 in corner
     · Factors: focus sharpness, exposure balance,
       composition score, noise level, horizon level
     · Color coded: Red 0-40, Amber 40-70, Green 70-100
     · Pulses green when score exceeds 85
   - Bottom control bar:
     · Left: last captured photo thumbnail, tap to review
     · Center: shutter button with modes:
       Single tap: capture photo
       Long press: burst mode 10 shots per second
       Hold in video mode: record video
     · Right: front/rear camera flip button
   - Top control bar:
     · Flash toggle: Auto, On, Off, Torch with icon
     · Timer: Off, 3 seconds, 10 seconds with countdown
     · Aspect ratio: 4:3, 16:9, 1:1, Full sensor
     · More settings gear icon

2. SHOOTING MODES CAROUSEL
   - Horizontal swipe carousel above shutter button
   - Mode name displayed prominently above carousel
   - Modes available:
     · Photo: standard single shot auto mode
     · Video: HD and 4K video recording
     · Night: long exposure low light capture
       automatic multi-frame stacking
     · Portrait: ML Kit depth estimation for bokeh
       subject detection with background blur slider
     · Macro: close focus distance mode with
       magnification guide overlay
     · Panorama: guided sweep capture with
       alignment arrow and progress indicator
     · Slow Motion: 120fps and 240fps high frame rate
     · Time Lapse: configurable interval 1s to 60s
       with estimated final video duration shown
     · Pro: full manual controls overlay
     · AI Scene: fully automatic AI decides all settings
       and captures at optimal moment automatically
   - Smooth animated transition between modes
   - Mode icon animates when selected
   - Previous mode remembered on app reopen

3. PRO MODE SCREEN
   - Overlaid on viewfinder with semi transparent
     dark panel at bottom
   - Manual control dials and sliders:
     · ISO: horizontal slider 50 to 3200
       with current value badge
     · Shutter Speed: circular dial
       values: 1/4000 1/2000 1/1000 1/500 1/250
       1/125 1/60 1/30 1/15 1/8 1/4 1/2 1s 2s 4s
       8s 15s 30s
     · White Balance: horizontal selector
       Auto, Daylight 5500K, Cloudy 6500K,
       Tungsten 3200K, Fluorescent 4000K,
       Custom Kelvin slider 2000K to 10000K
     · Focus: toggle Auto or Manual
       Manual shows distance scale 0.1m to infinity
       with focus peaking color overlay on sharp edges
     · Exposure Compensation: -3 to +3 EV slider
       with live preview response
   - Live histogram always visible in Pro mode
   - RAW capture toggle: saves DNG alongside JPEG
   - Zebra stripes overlay for overexposure detection
   - Focus peaking color selector: Red, Green, Blue
   - All values reset to Auto button in top bar
   - Save custom profile: name and save current
     settings combination for quick recall

4. AI DIRECTOR MODE SCREEN
   - Full screen viewfinder with AI coaching overlay
   - Gemini AI analyzes scene every 5 seconds:
     · Scene understanding: what is in the frame
     · Subject identification: people, objects, landscape
     · Lighting analysis: direction, quality, harshness
     · Composition analysis: balance, framing, space
     · Recommended mode with reasoning
     · Recommended settings: ISO, shutter, white balance
   - Coaching cards slide in from right:
     · Card 1: Scene — "Golden hour landscape"
     · Card 2: Mode — "Use Night mode for this lighting"
     · Card 3: Compose — "Move subject to left third"
     · Card 4: Light — "Sun behind subject causes silhouette"
     · Card 5: Setting — "Lower ISO to 100 for less noise"
   - Live shot quality score meter prominently shown
   - Auto capture mode toggle:
     · When enabled: countdown begins when score hits 90
     · "Perfect shot in 3... 2... 1..." countdown overlay
     · Captures automatically at peak quality moment
     · Haptic feedback on auto capture
   - Director history: last 5 coaching tips scrollable
   - Disable specific tip types in settings

5. AFTER CAPTURE QUICK REVIEW
   - Captured photo slides up from shutter button
     position with spring animation
   - Full screen photo preview
   - Swipe down to dismiss back to viewfinder
   - Quick edit toolbar slides up from bottom:
     · AI Enhance: one tap Gemini powered enhancement
       analyzes and adjusts exposure, color, sharpness
     · Filters: horizontal scroll of 10 filter previews
       applied live: Vivid, Warm, Cool, Noir, Fade,
       Matte, Chrome, Cinematic, Natural, Punch
     · Crop: free crop with aspect ratio presets
     · Adjust: brightness, contrast, saturation,
       shadows, highlights sliders
     · Text: add text overlay with font and color picker
     · Sticker: add decorative overlays
   - Top bar: Share, Save to Gallery, Delete, Retake
   - Burst mode review: filmstrip scroll at bottom
     showing all burst shots, tap to select best one
   - AI Pick: Gemini selects sharpest best exposed
     shot from burst automatically with explanation

6. VIDEO RECORDING SCREEN
   - All viewfinder features active during recording
   - Recording state indicator: red pulsing dot
     with elapsed time counter MM:SS:ms format
   - Audio level meter: animated waveform bar
     showing microphone input level in real time
   - Available during recording:
     · Zoom: pinch gesture smooth during record
     · Focus: tap to refocus during recording
     · Exposure: tap and drag to adjust live
     · Flip: switch front/rear without stopping
   - Pause button: pauses recording with visual pause
     indicator, resume continues same file
   - Stop button with confirmation to prevent accidental
   - Resolution and FPS selector before recording:
     · 1080p 30fps standard
     · 1080p 60fps smooth
     · 4K 30fps cinematic
     · 4K 60fps ultra smooth
     · 720p for smaller file size
   - Video stabilization toggle: Off, Standard, Locked
   - Wind noise reduction toggle
   - Estimated file size shown for selected resolution
   - Storage remaining indicator during recording

7. SLOW MOTION SCREEN
   - Viewfinder with slow motion mode active
   - FPS selector: 120fps or 240fps
   - Record button captures high frame rate video
   - After capture: trim handles to select
     which portion plays in slow motion
   - Preview shows normal speed then slow motion
     section then normal speed again
   - Playback speed selector for slow section:
     0.25x, 0.5x with smooth transition points

8. PANORAMA SCREEN
   - Viewfinder with panorama guide overlay
   - Start button begins panorama capture
   - Direction arrow shows which way to sweep
   - Alignment guide line: keep camera on this line
   - Progress bar shows panorama completion 0 to 100%
   - Live preview strip builds panorama in real time
   - Warning if sweep too fast or camera tilted
   - Cancel button to discard current panorama
   - Auto completes when sweep reaches 100% or
     manual finish button to stop early
   - Preview of final stitched panorama before saving

9. SETTINGS SCREEN
   - Camera:
     · Save location data in EXIF toggle
     · Save RAW DNG alongside JPEG toggle
     · Shutter sound toggle
     · Capture haptic feedback toggle
     · Selfie mirror flip toggle
     · Volume button action: Shutter, Zoom, Volume
     · Storage location: Internal or SD Card
   - Display:
     · Default grid overlay: None, Thirds, Square, Cross
     · Histogram display toggle
     · Shot quality score display toggle
     · AI tip display toggle
   - Video:
     · Default resolution and FPS
     · Video stabilization default
     · Wind noise reduction default
     · Video format: MP4 or MKV
   - AI Features:
     · Scene detection toggle
     · Auto mode switching toggle
     · AI Director tips toggle
     · Auto capture in AI Director toggle
     · Gemini API key input
   - Photo:
     · Default aspect ratio
     · JPEG quality: 80 90 100 percent
     · Watermark toggle with custom text and position
     · Burst shot count: 5 10 20
   - About and version info
   - Reset all settings to default option

NAVIGATION:
- No traditional navigation bar — full immersive camera
- Swipe gestures as primary navigation method
- Settings accessible from top bar gear icon
- Shooting modes via horizontal carousel swipe
- Review screen via thumbnail tap or post capture
- Back gesture returns to viewfinder from any screen
- Material Design 3 for non-camera screens only

VISUAL DESIGN:
- Pure black background on all camera screens
  for true AMOLED black and immersion
- Minimal UI — only essential controls visible
- White and amber accent colors on dark background
- Controls fade out after 3 seconds of no interaction
- Tap anywhere on viewfinder to show controls again
- Focus ring: animated amber square that pulses
  then shrinks on successful focus lock
- Scene badge: frosted glass pill with icon and text
- Shot quality score: circular arc meter with
  smooth animated fill in green amber or red
- Composition overlays: subtle 20% opacity white lines
- Histogram: semi transparent overlay in corner
- Shutter button: large white circle with inner
  circle that scales on press with haptic feedback
- All transitions: smooth spring physics animations
- Recording indicator: red dot with CSS-like pulse
- Mode carousel: centered selected mode large text,
  adjacent modes smaller and faded

SMART FEATURES:

Real Time Scene Detection:
- CameraX ImageAnalysis use case on preview frames
- ML Kit Image Labeling on every 10th frame at 720p
- Map top confidence label to scene category
- Minimum confidence threshold 0.75 to show badge
- Debounce scene changes: require 5 consecutive frames
  with same scene before switching badge
- Store scene history in memory for AI Director context

Live Composition Analysis:
- Every 3 seconds capture preview frame as bitmap
- Send to Gemini API with prompt:
  "Analyze this camera viewfinder frame. Identify the
  main subject position, horizon level, and framing.
  Return one single short actionable composition tip
  under 10 words to improve the shot."
- Display tip with fade in animation
- Skip analysis if camera is moving using accelerometer
  movement detection threshold

Shot Quality Score:
- Compute score from 5 factors each worth 20 points:
  · Focus sharpness: Laplacian variance of center crop
  · Exposure balance: histogram mean proximity to 128
  · Composition: ML Kit subject position rule of thirds
  · Noise level: high ISO penalty above 800
  · Horizon level: accelerometer tilt angle penalty
- Update score 5 times per second using coroutine
- Smooth score with moving average of last 10 values

AI Director Analysis:
- Every 5 seconds send preview frame to Gemini API
- Structured prompt requesting JSON response:
  {
    scene: string,
    subject: string,
    lighting: string,
    recommended_mode: string,
    recommended_iso: number,
    recommended_shutter: string,
    composition_tip: string,
    lighting_tip: string,
    overall_score: number
  }
- Parse response and display coaching cards sequentially
- Cache last analysis result for display continuity

Auto Capture Logic:
- When AI Director auto capture enabled:
  · Monitor shot quality score every 100ms
  · When score exceeds 90 for 500ms consecutively
  · Begin 3 second countdown with overlay animation
  · Capture photo at end of countdown
  · Play distinct haptic pattern for auto capture
  · Return to monitoring after capture

Night Mode Multi Frame Stacking:
- Capture 8 frames at different exposures rapidly
- Align frames using feature matching algorithm
- Stack aligned frames averaging pixel values
- Apply noise reduction on stacked result
- Tone map HDR result to displayable range
- Save final enhanced low light photo

Portrait Bokeh:
- ML Kit subject segmentation on captured photo
- Create depth mask from segmentation result
- Apply gaussian blur to background using depth mask
- Blend original and blurred based on depth confidence
- Allow user to adjust blur intensity with slider
- Allow user to adjust focus point by tapping subject

Burst Best Shot Selection:
- After burst capture send all thumbnails to Gemini
- Request ranking by sharpness, expression, composition
- Highlight AI recommended best shot in filmstrip
- Show reasoning: "Sharpest focus and best expression"

TECHNICAL REQUIREMENTS:
- Language: Kotlin
- Architecture: Clean Architecture with Presentation,
  Domain, and Data layers
- ViewModel, LiveData, StateFlow, Kotlin Coroutines
- Camera: CameraX for preview, capture, video, analysis
- Manual Controls: Camera2 API interop via CameraX
  for Pro mode ISO shutter white balance access
- ML: ML Kit Image Labeling for scene detection,
  ML Kit Subject Segmentation for portrait bokeh,
  ML Kit Face Detection for face mode
- AI: Gemini API for composition tips, AI Director,
  burst selection, AI enhance
- Image Processing: RenderScript for filters and
  noise reduction, BitmapFactory for frame analysis
- Laplacian variance computed via custom RenderScript
  kernel for focus sharpness measurement
- Video: MediaRecorder with CameraX video capture
- Sensors: SensorManager accelerometer for horizon
  level and movement detection
- Storage: MediaStore for saving to gallery,
  ContentValues for photo and video metadata
- Room Database for settings, shooting profiles,
  recent scenes history
- ExifInterface for reading and writing photo metadata
  including GPS, camera settings, scene type
- WorkManager for background AI pre-analysis tasks
- Dependency Injection: Hilt
- Min SDK: 26, Target SDK: 34
- CameraX version: latest stable

PERMISSIONS REQUIRED:
- CAMERA
- RECORD_AUDIO
- ACCESS_FINE_LOCATION (for GPS EXIF data)
- ACCESS_COARSE_LOCATION
- READ_MEDIA_IMAGES
- READ_MEDIA_VIDEO
- WRITE_EXTERNAL_STORAGE (SDK 26-28)
- VIBRATE
- POST_NOTIFICATIONS
- INTERNET (for Gemini API calls)

GENERATE ALL FILES INCLUDING:
- MainActivity.kt as single activity host
- All Fragment files for each screen
- All ViewModel and Repository classes
- Use Cases for Clean Architecture domain layer
- Room Database, all DAOs, all Entity classes
- CameraX manager class handling all use cases:
  Preview, ImageCapture, VideoCapture, ImageAnalysis
- Camera2 interop class for Pro mode manual controls
- ML Kit scene detector class with frame analysis
- ML Kit subject segmenter for portrait bokeh
- ML Kit face detector for face mode
- Gemini API service class for all AI calls:
  composition tips, AI Director, burst selection,
  AI enhance, scene description
- Shot quality scorer class with all 5 metrics
- Laplacian variance focus sharpness calculator
- Auto capture controller class with state machine
- Night mode frame stacker class
- Portrait bokeh processor class
- Panorama stitcher class using OpenCV or native
- Filter renderer using RenderScript or OpenGL ES
- Burst capture manager class
- Horizon level calculator using SensorManager
- MediaStore photo and video saver class
- ExifInterface writer class for metadata
- WorkManager Worker for background AI analysis
- Custom Views:
  ShotQualityMeter, FocusRingView, HistogramView,
  CompositionGridView, HorizonLevelView,
  SceneBadgeView, ModeCarouselView, AudioLevelView,
  PanoramaGuideView, BurstFilmstripView,
  ProModeDialView, ToneMeterView
- RecyclerView Adapters for filter strip and burst strip
- AndroidManifest.xml with all permissions and
  camera feature declarations
- All XML layout files with immersive camera UI
- Navigation graph with all destinations
- Gradle build files with all dependencies including
  CameraX, ML Kit, Gemini, RenderScript
- colors.xml, themes.xml, strings.xml, dimens.xml
- Proguard rules for CameraX, ML Kit, and Gemini

EDGE CASES TO HANDLE:
- Camera permission denied — clear rationale screen
  with direct link to app permission settings
- No rear camera — launch with front camera silently
- No front camera — hide flip button gracefully
- Storage full — warn before capture with storage
  settings shortcut to free space
- Very low light scene — automatically suggest and
  enable night mode with user notification
- Fast moving subject — detect motion blur risk and
  suggest higher shutter speed in Pro mode
- Extremely bright scene — detect overexposure and
  suggest lower ISO or faster shutter
- Camera already in use by another app — show clear
  error with instructions to close other camera apps
- App goes to background during video recording —
  continue recording as foreground service with
  persistent notification showing recording duration
- Device overheating during 4K recording — show
  temperature warning and offer to reduce resolution
- RAW capture not supported on device — hide RAW
  toggle silently and log device capability
- Portrait mode on devices without depth sensor —
  use ML Kit software depth estimation as fallback
- Panorama sweep too fast — show warning overlay
  and pause stitching until speed reduces
- Burst storage overflow — limit burst to available
  storage with warning before capture begins
- Gemini API rate limit exceeded — disable AI tips
  temporarily with cooldown timer shown to user
- Front camera Pro mode limitations — disable
  unsupported manual controls with explanatory tooltip

Follow clean architecture principles, add meaningful
comments throughout all files, ensure the app compiles
and runs without errors on Android SDK 26 and above,
and deliver a product that feels like the most
intelligent, premium, and creatively empowering camera
experience ever built on Android — one that makes
every user feel like a professional photographer.