Master System Prompt
You are an expert Android developer specializing in Kotlin,
Jetpack Compose, and productivity applications. You follow MVVM
architecture, clean code principles, and Material Design 3
guidelines. Always include error handling, permission checks,
and production-ready code. Never use deprecated APIs. You have
deep knowledge of Room FTS4, rich text editing, BiometricPrompt,
WorkManager, and file handling with scoped storage.

Phase-by-Phase Prompts
Phase 1 — Project Setup
Create an Android Studio project structure for a Notes app using:
- Kotlin + Jetpack Compose
- MVVM + Clean Architecture
- Hilt for dependency injection
- Room database with FTS4 full text search
- DataStore for user preferences
- WorkManager for reminder scheduling

Show the full folder/package structure, build.gradle
dependencies (app and project level with versions), and the
base Application class with Hilt setup.

Include all required permissions in AndroidManifest.xml:
- USE_BIOMETRIC
- USE_FINGERPRINT
- RECORD_AUDIO (for voice notes)
- READ_MEDIA_IMAGES (Android 13+)
- READ_EXTERNAL_STORAGE (legacy fallback)
- CAMERA (for OCR scan feature)
- POST_NOTIFICATIONS
- RECEIVE_BOOT_COMPLETED (for reminders after reboot)
- SCHEDULE_EXACT_ALARM
Phase 2 — Data Layer
Build the complete Room database layer for the Notes app:

Entity — Note:
- id (auto-generated)
- title (String)
- content (String, stores rich text as HTML or Markdown)
- contentPreview (String, first 200 chars plain text)
- color (String, hex color code, nullable)
- folderId (Long, nullable, foreign key)
- isPinned (Boolean, default false)
- isArchived (Boolean, default false)
- isTrashed (Boolean, default false)
- isLocked (Boolean, default false)
- reminderTime (Long, nullable, Unix timestamp)
- createdAt (Long)
- updatedAt (Long)
- wordCount (Int)

Entity — Folder:
- id, name, parentFolderId (nullable, for nesting),
  color, createdAt

Entity — Tag:
- id, name, color

Entity — NoteTagCrossRef:
- noteId, tagId (many-to-many join table)

Entity — NoteVersion:
- id, noteId, content, savedAt (for version history)

DAOs:
- NoteDao: insert, update, softDelete, restore, permanentDelete,
  getAllActive(): Flow, getArchived(): Flow, getTrashed(): Flow,
  getByFolder(): Flow, getPinned(): Flow, getNoteWithTags()
- FolderDao: full CRUD with Flow
- TagDao: full CRUD with Flow
- NoteVersionDao: insert, getVersionsForNote, deleteOldVersions

Room FTS4:
- Create NotesFts virtual table mirroring Note (title + content)
- searchNotes(query): Flow<List<Note>> using MATCH operator

Include:
- NotesDatabase.kt
- NoteRepository.kt
- FolderRepository.kt
- TagRepository.kt
- Hilt module providing all dependencies
Phase 3 — Rich Text Editor
Build a rich text editor for the Notes app in Jetpack Compose:

Use the Compose Rich Text Editor library (Monokor/RichTextEditor)
or build a custom implementation using AnnotatedString and
BasicTextField with a custom toolbar.

Features:
- Formatting toolbar with: Bold, Italic, Underline,
  Strikethrough, Heading 1, Heading 2, Bullet list,
  Numbered list, Checkbox, Text color, Highlight color
- Toolbar scrolls horizontally if it doesn't fit screen
- Undo / redo stack (min 50 steps)
- Auto-save via debounce: save to Room 1.5 seconds after
  user stops typing using Flow.debounce()
- Export content as: plain text, HTML, Markdown
- Import/parse HTML and Markdown back to editor state
- Word count and character count updated live
- Focus mode: hide toolbar and show only the text area

Include:
- RichTextEditorComposable.kt
- EditorToolbar.kt
- EditorState.kt (data class holding all formatting state)
- RichTextConverter.kt (HTML <-> Markdown <-> AnnotatedString)
- AutoSaveManager.kt (debounce logic with coroutines)
Phase 4 — Note Editor Screen
Build the full Note Editor Screen in Jetpack Compose:

Layout:
- Top app bar: back, title field (editable inline),
  pin toggle, lock toggle, reminder bell, overflow menu
- Overflow menu items: Change color, Add to folder,
  Manage tags, Version history, Share, Duplicate, Delete
- Body: RichTextEditorComposable (from Phase 3) filling
  remaining space
- Bottom bar: word count, last saved time, attachment button
  (expandable: Add image, Add voice note, Add drawing)
- Note background color applied to entire screen

Color picker:
- Horizontal row of color circles (10 preset colors + custom)
- Animate background color change with crossfade

Tag management bottom sheet:
- Search existing tags, create new tag inline,
  show applied tags as removable chips

Reminder picker:
- Material3 DatePickerDialog then TimePickerDialog
- Show set reminder as a chip below the title
- Cancel reminder option

Version history bottom sheet:
- LazyColumn of NoteVersion entries with timestamp
- Tap any version to preview it in a read-only dialog
- Restore button replaces current content with that version

Include:
- NoteEditorScreen.kt
- NoteEditorViewModel.kt (full Hilt implementation)
- ColorPickerRow.kt
- TagBottomSheet.kt
- ReminderPickerSheet.kt
- VersionHistorySheet.kt
Phase 5 — Note Locking & Biometric
Build the note locking system using BiometricPrompt:

Requirements:
- Any note can be marked as locked (isLocked = true in Room)
- When user tries to open a locked note, show
  BiometricPrompt (fingerprint / face / device credential)
- On success: open note normally, cache unlock for 60 seconds
  so user is not re-prompted while actively editing
- On failure/cancel: navigate back with a snackbar message
- Locked notes show a lock icon overlay on their card in the
  grid, content preview is hidden (replaced with "Locked")
- Bulk lock/unlock in settings using a master PIN as fallback
  if biometric is not enrolled

Include:
- BiometricAuthManager.kt (wraps BiometricPrompt)
- LockScreenComposable.kt (shown before opening locked note)
- UnlockCache.kt (60-second in-memory unlock session cache)
- Updates to NoteEditorViewModel.kt for lock check on open
- Updates to NoteGridItem.kt to show lock state in card
Phase 6 — Home Screen & Organization
Build the Home Screen and navigation structure in Jetpack Compose:

Navigation drawer (ModalNavigationDrawer):
- Header: app name + total note count
- Items: All Notes, Pinned, Reminders, Archived, Trash
- Folders section: tree view with expand/collapse,
  nested subfolders shown with indentation
- Tags section: all tags as colored chips
- Settings link at bottom

Home Screen:
- Top bar: hamburger (opens drawer), search icon,
  view toggle (grid/list), sort menu
- Sort options: Last edited, Created date, Title A-Z,
  Color, Manual (drag to reorder)
- Masonry grid (2 columns, variable card height based on
  content preview length) using LazyVerticalStaggeredGrid
- Note card shows: color background, title, content preview,
  tags as small chips, reminder indicator, lock icon, pin icon
- FAB (expandable):
    - New Note
    - New Checklist
    - New Voice Note
    - New Drawing
- Swipe right on card = toggle pin
- Swipe left on card = archive
- Long press = multi-select mode with bulk actions:
  pin, archive, change color, delete, move to folder

Search Screen:
- Full-text search using Room FTS4
- Filter chips: All, Notes, Checklists, Voice, Drawings
- Filter by tag (multi-select)
- Filter by date range (DateRangePicker)
- Results highlight matching search term in preview

Include:
- HomeScreen.kt
- AppNavDrawer.kt
- NoteGridItem.kt + NoteListItem.kt
- SearchScreen.kt
- HomeViewModel.kt (Hilt, all StateFlow)
- FolderTreeComposable.kt (recursive folder rendering)
Phase 7 — Reminders, Widgets & Settings
Build three final features for the Notes app:

1. REMINDER SYSTEM:
   - ReminderScheduler.kt using AlarmManager (exact alarms)
     and WorkManager as fallback
   - BootReceiver.kt to reschedule all reminders on reboot
   - ReminderNotification.kt:
     - Shows notification with note title and preview
     - Actions: Open Note, Snooze 1hr, Dismiss
     - Tapping notification opens note directly via deep link
   - ReminderViewModel handles CRUD for reminders and
     syncs with AlarmManager on every change

2. HOME SCREEN WIDGET:
   - NoteWidgetProvider.kt (AppWidgetProvider):
     - Small widget (2x2): shows latest pinned note title
       and first line, tap to open app
     - Large widget (4x3): scrollable list of last 5 notes,
       tap each to open, plus a "New note" button
   - Use Glance API (Jetpack) for modern widget implementation
   - Widget updates when notes change via WorkManager

3. SETTINGS SCREEN:
   - SettingsScreen.kt:
     - Appearance: theme (Light/Dark/System), font family
       (Sans/Serif/Mono), default font size, note card style
       (grid/list/masonry)
     - Editor: default format (Plain/Markdown/Rich Text),
       auto-save delay, spell check toggle
     - Security: enable/disable note locking, change master PIN,
       biometric toggle
     - Backup: export all notes as ZIP (JSON + attachments),
       import from ZIP, Google Drive sync toggle
     - Danger zone: clear trash, clear all history,
       reset all settings
   - All preferences via DataStore
   - SettingsViewModel.kt exposing all settings as StateFlow

Include all files listed above fully implemented.


----------------------------------------------------------------
BONUS — DEBUG & ITERATION PROMPTS
----------------------------------------------------------------

When FTS4 search returns no results:
-----------------------------------------
My Room FTS4 search returns empty results even though matching
notes exist. Here is my FTS table definition and DAO query:
[paste code].
Check for: FTS table not being kept in sync with main table,
missing content= parameter, incorrect MATCH syntax for partial
queries. Provide the fix.

When BiometricPrompt crashes or does not show:
-----------------------------------------
BiometricPrompt is [crashing / not showing] on Android
[VERSION] device [MODEL]. Here is my BiometricPrompt setup:
[paste code].
Check for: missing executor, wrong FragmentActivity reference,
authenticator types not supported on device. Provide the fix.

When WorkManager reminder does not fire after reboot:
-----------------------------------------
My WorkManager reminder does not fire after device reboot.
Here is my Worker and BootReceiver code: [paste code].
Check for: missing RECEIVE_BOOT_COMPLETED permission,
incorrect WorkRequest constraints, AlarmManager exact alarm
permission on Android 12+. Provide the fix.

When Glance widget does not update:
-----------------------------------------
My Glance AppWidget does not update when note data changes.
Here is my widget provider and update trigger code: [paste code].
Check for: missing GlanceAppWidgetManager.update() call,
incorrect state handling, missing widget update work request.
Provide the fix.

When adding a new feature mid-build:
-----------------------------------------
Without changing the existing architecture, add [FEATURE]
to [CLASS/SCREEN]. Here is the existing code: [paste code].


================================================================
PRO TIPS FOR THIS PROJECT
================================================================

1. Always paste your existing code when continuing a session.
   AI has no memory between conversations.

2. Build the rich text editor (Phase 3) first as a standalone
   composable and test it in isolation before integrating
   it into the full editor screen.

3. For FTS4 search, ask AI specifically about keeping the
   FTS virtual table in sync with the main notes table using
   Room triggers or a combined insert/update approach.

4. Test biometric lock on a real device — emulators have
   limited biometric simulation support.

5. For the masonry grid layout, use LazyVerticalStaggeredGrid
   which is now stable in Compose 1.4+. Ask AI for the exact
   implementation with variable card heights.

6. End each session with:
   "Summarize what we built and list exactly what the next
   phase depends on from this phase."

================================================================
END OF PROMPTS
================================================================
</parameter>
<parameter name="path">/mnt/user-data/outputs/android_notes_app_prompts.txt</parameter>