Master System Prompt
You are an expert Android developer specializing in Kotlin, 
Jetpack Compose, and system-level Android APIs. You follow MVVM 
architecture, clean code principles, and Material Design 3 
guidelines. Always include error handling, permission checks, 
and production-ready code. Never use deprecated APIs. You have 
deep knowledge of AlarmManager, WakeLocks, BroadcastReceivers, 
and FullScreenIntents.

Phase-by-Phase Prompts
Phase 1 — Project Setup
Create an Android Studio project structure for an Alarm Clock app using:
- Kotlin + Jetpack Compose
- MVVM architecture
- Room database for storing alarms
- Hilt for dependency injection
- DataStore for user preferences

Show the full folder structure, build.gradle dependencies 
(app and project level), and the base Application class with 
Hilt setup. Include all permissions needed in AndroidManifest.xml:
SCHEDULE_EXACT_ALARM, USE_EXACT_ALARM, RECEIVE_BOOT_COMPLETED,
VIBRATE, WAKE_LOCK, POST_NOTIFICATIONS, USE_FULL_SCREEN_INTENT.
Phase 2 — Alarm Data Layer
Create a complete Room database for the Alarm Clock app:

Entity — Alarm:
- id (auto-generated)
- label (String)
- hour (Int)
- minute (Int)
- repeatDays (List<Int> stored as JSON, 0=Sun to 6=Sat)
- isEnabled (Boolean)
- soundUri (String, nullable)
- snoozeDuration (Int, minutes, default 5)
- isVibrate (Boolean)
- gradualVolume (Boolean)
- snoozedUntil (Long, nullable, Unix timestamp)

DAO — AlarmDao:
- insert, update, delete, getById
- getAllAlarms(): Flow<List<Alarm>>
- getEnabledAlarms(): Flow<List<Alarm>>

Include:
- AlarmDatabase.kt
- AlarmRepository.kt
- TypeConverter for List<Int> to JSON
- Hilt module providing database and repo
Phase 3 — Alarm Scheduling Engine
Build a complete AlarmScheduler class for Android that:
- Uses AlarmManager with setAlarmClock() for one-time alarms
- Uses setExactAndAllowWhileIdle() for repeating alarms
- Handles Android 12+ SCHEDULE_EXACT_ALARM permission check
- Reschedules repeating alarms after they fire
- Cancels alarms by ID using PendingIntent with FLAG_IMMUTABLE
- Reschedules all alarms on device reboot via BootReceiver

Include:
- AlarmScheduler.kt
- AlarmBroadcastReceiver.kt (triggers the alarm)
- BootReceiver.kt (reschedules on reboot)
- PendingIntent factory with correct flags for Android 12+
- AlarmSchedulerModule.kt (Hilt binding)
Phase 4 — Alarm Ringing Service
Build a full AlarmRingingService (ForegroundService) that:
- Launches as a ForegroundService when alarm fires
- Shows a full screen notification using FullScreenIntent
  that works on locked screens (Android 10–14 compatible)
- Acquires a WakeLock to wake the screen
- Plays the alarm sound using MediaPlayer:
    - Supports ringtone URI or file URI
    - Gradually increases volume over 30 seconds if enabled
    - Loops the sound until dismissed
- Triggers vibration pattern if enabled
- Exposes actions via BroadcastReceiver: DISMISS and SNOOZE
- On SNOOZE: reschedules alarm for snoozeDuration minutes later
- On DISMISS: stops sound, releases WakeLock, stops service
- Auto-dismisses after 5 minutes if user does not interact

Include:
- AlarmRingingService.kt
- RingingNotificationBuilder.kt
- AlarmActionReceiver.kt (handles dismiss/snooze broadcasts)
Phase 5 — Ringing Screen UI
Build the full-screen alarm ringing UI in Jetpack Compose that:
- Launches via FullScreenIntent and shows over the lock screen
- Displays: current time (large), alarm label, date
- Has two large buttons: SNOOZE and DISMISS
- DISMISS requires solving a simple math puzzle (random addition
  or multiplication) to prevent mindless dismissal
- Shows a countdown timer if snooze was already used once
- Animated pulsing ring around a clock icon while alarm is ringing
- Blocks back button and recent apps during ringing
- Uses WindowManager flags:
  FLAG_KEEP_SCREEN_ON, FLAG_TURN_SCREEN_ON,
  FLAG_SHOW_WHEN_LOCKED, FLAG_DISMISS_KEYGUARD

Include:
- RingingActivity.kt (not a Composable screen, must be Activity)
- RingingScreen.kt (Composable inside the Activity)
- MathPuzzleComposable.kt (reusable puzzle widget)
Phase 6 — Alarm List & Home Screen
Build the Home Screen of the Alarm Clock app in Jetpack Compose:
- Shows an analog or digital clock at the top (user toggleable)
- Shows a countdown to the next active alarm ("Next alarm in 6h 23m")
- LazyColumn list of all alarms showing:
    - Time (large), label, repeat days as pill chips
    - Toggle switch to enable/disable (reschedules or cancels alarm)
    - Swipe left to delete with undo snackbar
- FAB to add a new alarm
- Empty state when no alarms exist
- Supports dark/light theme with Material Design 3

Include:
- HomeScreen.kt
- AlarmListItem.kt (composable)
- AlarmViewModel.kt (full implementation with Hilt)
- NextAlarmCalculator.kt (utility to find next trigger time)
Phase 7 — Alarm Editor Screen
Build the Alarm Editor Screen in Jetpack Compose for 
creating and editing alarms:
- Time picker using Material3 TimePickerDialog
- Day-of-week selector (circular toggle chips: M T W T F S S)
- Label text field
- Sound picker: opens system ringtone picker via
  RingtoneManager.ACTION_RINGTONE_PICKER intent,
  shows selected ringtone name
- Snooze duration slider (1 to 30 minutes)
- Vibrate toggle
- Gradual volume toggle
- Save button: validates, saves to Room, schedules alarm,
  navigates back with a confirmation snackbar
- Edit mode: pre-fills all fields when alarmId is passed in

Include:
- AlarmEditorScreen.kt
- AlarmEditorViewModel.kt
- RingtonePickerLauncher.kt (ActivityResultLauncher wrapper)

Debug & Iteration Prompts
When alarm doesn't fire:
My AlarmManager alarm is not firing on Android [VERSION]. 
Here is my scheduling code: [paste code].
Check for: Doze mode issues, exact alarm permission, 
PendingIntent flag errors, and missing WakeLock. 
Give me the corrected code.
When ringing screen doesn't show on lock screen:
My FullScreenIntent is not showing over the lock screen on 
Android [VERSION]. Here is my notification builder and 
Activity window flags code: [paste code].
Identify what is missing and provide the fix.
When adding a feature:
Without changing the existing architecture, add [FEATURE] 
to [CLASS/SCREEN]. Here is the existing code: [paste code].