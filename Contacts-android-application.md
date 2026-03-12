You are an expert Android developer and UI/UX designer.
Build a complete, production-ready, visually stunning 
Contacts Android application called "Circle" in Kotlin 
using Android Studio with the following specifications:

CONCEPT:
The app organizes contacts by relationship closeness using
a visual circle/ring metaphor. Contacts are grouped into
3 circles: Family (inner), Friends (middle), Work (outer).
The UI should feel warm, personal, and modern — not like
a cold utility app.

SCREENS:

1. HOME — MY CIRCLES
   - Animated circular ring UI showing 3 relationship tiers
   - Each ring displays contact avatars arranged in a circle
   - Tap a ring to expand and see all contacts in that group
   - Drag and drop contacts between rings
   - Floating Quick Connect Bar at bottom showing top 5 
     most contacted people with one-tap call/message
   - FAB button to add new contact

2. CONTACT CARD SCREEN
   - Full screen contact profile
   - Large circular contact photo with gradient background
   - Name, phone number, email
   - Relationship tag field (e.g. Dad, Boss, Gym Buddy)
   - Circle assignment selector (Family/Friends/Work)
   - Last contacted date with smart message:
     "You haven't called [Name] in X days"
   - Personal notes section — things to remember
   - Birthday field with reminder toggle
   - Call, Message, WhatsApp quick action buttons
   - Edit and Delete options

3. ALL CONTACTS SCREEN
   - Searchable flat list as fallback view
   - Search by name, nickname, tag, or company
   - Alphabetical index sidebar for fast scrolling
   - Filter by circle (Family / Friends / Work / All)
   - Contact avatar, name, relationship tag, last contacted

4. REMINDERS SCREEN
   - List of upcoming birthdays (next 30 days)
   - Smart nudges: contacts not reached in 7/14/30 days
   - User-set follow-up reminders per contact
   - Mark reminder as done or snooze

5. SETTINGS SCREEN
   - Sync with phone contacts toggle
   - Notification preferences
   - Default reminder intervals
   - Theme toggle (Light / Dark)
   - About section

NAVIGATION:
- Bottom navigation bar with 4 tabs:
  Circles (Home), Contacts, Reminders, Settings
- Smooth shared element transitions between screens
- Material Design 3 throughout with dynamic color theming

VISUAL DESIGN:
- Warm color palette: soft whites, warm neutrals, 
  accent coral or teal
- Rounded corners on all cards and components
- Contact avatars with auto-generated colorful initials
  when no photo is available
- Subtle shadows and depth on cards
- Smooth animations on all interactions
- Empty state illustrations with helpful messages

SMART FEATURES:
- Auto-suggest circle placement based on call frequency
  from call logs (most called = Family or Friends)
- Birthday notifications 1 day before using WorkManager
- Inactivity nudges using WorkManager background tasks:
  notify user if a Family contact not called in 7 days,
  Friends in 14 days, Work in 30 days
- Last contacted date auto-updated after every call
  by reading CallLog.Calls provider

TECHNICAL REQUIREMENTS:
- Language: Kotlin
- Architecture: MVVM with ViewModel, LiveData, StateFlow
- Database: Room for all local data storage
  (circles, tags, notes, birthdays, reminders)
- Sync: ContactsProvider for reading phone contacts
- Background Tasks: WorkManager for reminders and nudges
- UI: Material Design 3, ViewBinding, MotionLayout
  for circle animations, RecyclerView for lists
- Images: Glide for loading contact photos
- Min SDK: 26, Target SDK: 34
- Dependency Injection: Hilt

PERMISSIONS REQUIRED:
- READ_CONTACTS
- WRITE_CONTACTS
- READ_CALL_LOG
- POST_NOTIFICATIONS
- CALL_PHONE

GENERATE ALL FILES INCLUDING:
- MainActivity.kt and all Fragment/Activity files
- ViewModel and Repository classes for each screen
- Room Database, all DAO interfaces, all Entity classes
- RecyclerView Adapters with DiffUtil
- WorkManager Worker classes for reminders and nudges
- Custom View class for the circular ring UI
- AndroidManifest.xml with all permissions and receivers
- All XML layout files with Material Design 3 components
- Navigation graph with all destinations and transitions
- Gradle build files with all dependencies
- Resource files: colors.xml, themes.xml, strings.xml,
  dimens.xml

EDGE CASES TO HANDLE:
- No contacts synced — show friendly empty state
- No photo — show colorful auto-generated avatar
- Permission denied — show rationale and settings redirect
- Empty circles — show prompt to add contacts
- No call log access — disable last contacted feature
  gracefully with explanation

Follow clean architecture principles, add meaningful 
comments throughout, ensure the app compiles and runs 
without errors, and deliver a product that feels 
genuinely premium and delightful to use.