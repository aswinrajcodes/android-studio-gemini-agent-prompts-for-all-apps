You are an expert Android developer, UI/UX designer, and
conversational AI engineer. Build a complete,
production-ready, visually stunning SMS Messages
application called "Echo" in Kotlin using Android Studio
with the following specifications:

CONCEPT:
Echo reimagines SMS messaging by giving every conversation
emotional intelligence and personality. AI understands
conversation tone and mood, helps users write better
messages, auto organizes the inbox, and makes sure
nothing important is ever missed. The app should feel
warm, alive, and deeply personal — not a cold system
utility. Every interaction should feel fluid, expressive,
and human.

SCREENS:

1. HOME — CONVERSATIONS LIST
   - Header showing app name "Echo" with search icon
     and compose new message FAB
   - Pinned Conversations Section at top:
     · Horizontal scroll strip of pinned contact cards
     · Each card: circular contact avatar, name, unread
       badge count, mood color ring around avatar
     · Tap to open conversation
   - Main conversations list below:
     · Each conversation item shows:
       - Circular contact avatar with auto color initials
       - Contact name or phone number
       - Mood color left border accent:
         Warm amber for happy/casual tone
         Cool blue for calm/neutral tone
         Soft red for urgent/important tone
         Muted gray for promotional/automated
       - AI generated one line conversation summary
         instead of raw last message text
         e.g. "Planning dinner for Friday evening"
         instead of "ok see u then"
       - Timestamp of last message
       - Unread count badge with pulse animation
       - Muted conversations shown faded with mute icon
     · Swipe right on conversation — pin to top
     · Swipe left on conversation — archive
     · Long press — context menu:
       Pin, Mute, Archive, Block, Delete
   - Category filter chips below header:
     All, Personal, Work, Shopping, Finance, OTP, Promo
   - Empty state: warm illustration with
     "No messages yet — start a conversation"

2. CHAT SCREEN
   - Top bar: contact avatar, name, online indicator,
     call button, video button, search icon, more menu
   - Message list with personality:
     · Sent bubbles: warm coral/amber right aligned
       with rounded corners sharp on bottom right
     · Received bubbles: soft gray left aligned
       with rounded corners sharp on bottom left
     · Consecutive messages from same sender grouped
       with reduced spacing, only last shows timestamp
     · Emoji only messages: displayed at 3x font size
       no bubble background
     · Long messages over 10 lines: collapsed with
       "Read more" expansion tap
     · Image messages: full width rounded preview
       with tap to open full screen viewer
     · Link messages: rich preview card below text
       showing favicon, title, description, domain
     · Date separator chips between message groups
     · Delivery status icons: Sent, Delivered, Read
   - Smart Reply Bar above keyboard:
     · 3 Gemini AI generated contextual reply suggestions
     · Tone selector chips: Friendly, Formal, Funny, Short
     · Tap suggestion to insert into text field
     · Suggestions refresh when conversation scrolls
   - Message Reactions:
     · Long press message opens emoji reaction picker
     · Selected emoji appears below bubble
     · Tap existing reaction to toggle
     · Show reaction summary with count on bubble
   - Text input bar at bottom:
     · Text field with hint "Message..."
     · Attach button for image selection
     · Magic wand AI compose button
     · Send button activates when text entered
   - Long press message context menu:
     · Reply — shows quoted message above input
     · Copy — copies text to clipboard
     · Forward — contact picker to forward to
     · Star — adds to starred messages collection
     · Translate — inline translation below original
     · Delete — with confirmation for sent messages
   - Quoted reply: shows original message snippet
     above new bubble with colored left border
   - Media grid tab in top bar:
     · Grid of all shared images in conversation
     · List of all shared links with previews
     · Tap to open full screen or browser

3. AI COMPOSE ASSISTANT SCREEN
   - Opens as bottom sheet from magic wand button
   - Header: "AI Compose" with close button
   - Input field: "What do you want to say?"
     with placeholder hint text
   - Generate button sends rough input to Gemini
   - Results section shows 3 rewritten versions:
     · Friendly version with warm emoji
     · Formal version clean and professional
     · Short version punchy and brief
   - Each version card shows:
     · Version label and tone icon
     · Full rewritten message text
     · Tone meter bar: Casual ←——→ Formal
     · Emotional read: Warm, Neutral, Direct, Playful
     · Use This button inserts into chat input
     · Edit button opens version in editable field
   - Fix My Message tab:
     · Paste existing draft message
     · Options: Fix Grammar, Make Clearer,
       Make Friendlier, Make More Formal, Shorten
     · Shows corrected version with changes highlighted
   - Regenerate button for fresh versions

4. SMART INBOX SCREEN
   - Accessible via category chips on Home screen
   - Each category tab shows filtered conversations:
     · Personal — contacts saved in phone contacts
     · Work — detected professional language patterns
     · Shopping — order, delivery, tracking keywords
     · Finance — bank, payment, transaction keywords
     · OTP — messages containing verification codes
     · Promotions — marketing and brand messages
   - OTP Messages special treatment:
     · OTP code extracted and displayed large and bold
       at very top of message card
     · One tap Copy Code button prominently shown
     · Visual countdown timer: "Expires in 4:32"
     · Auto detects common OTP patterns from all banks
       and services
   - Promotion messages:
     · Collapsed by default — tap to expand full message
     · Unsubscribe suggestion shown if available
     · Mark as not promotion option

5. SEARCH SCREEN
   - Full screen search with prominent search bar
   - Gemini AI semantic search across all conversations:
     · "Find the restaurant John recommended"
     · "When did mom send me the address"
     · "Messages about the trip last month"
     · "OTP from last week"
   - Regular keyword search as fallback
   - Filter chips: Contacts, Date Range, Media,
     Links, Starred, Category
   - Search results show:
     · Contact name and avatar
     · Matched message text with keyword highlighted
     · Conversation context: message above and below
     · Timestamp and date
     · Tap result to jump to exact message in chat
   - Recent searches shown before typing begins
   - Suggested searches: OTPs, Starred, Unread, Media

6. ARCHIVED SCREEN
   - Clean list of all archived conversations
   - Same conversation item design as Home list
   - Swipe right to unarchive back to main inbox
   - Search within archived conversations
   - Bulk select and unarchive option
   - Auto archive promotions toggle shown as banner

7. STARRED MESSAGES SCREEN
   - All starred messages across all conversations
   - Grouped by contact with section headers
   - Each item shows:
     · Contact name and avatar
     · Full starred message text
     · Timestamp
     · Tap to jump to original message in context
     · Unstar button on each item
   - Search within starred messages
   - Filter by contact name

8. NEW MESSAGE SCREEN
   - Search bar to find contact or type number
   - Recent contacts horizontal scroll at top
   - Full contacts list below
   - Selected recipients shown as chips above input
   - Supports group SMS with multiple recipients
   - Compose message field with AI compose access

9. SETTINGS SCREEN
   - Notifications:
     · Per conversation notification customization
     · Sound, vibration, popup settings
     · Do not disturb hours
   - Appearance:
     · Theme: Light, Dark, Auto
     · Chat bubble color customization
     · Font size: Small, Medium, Large
     · Chat wallpaper per conversation or global
   - AI Features:
     · Smart reply toggle on/off
     · AI compose toggle on/off
     · Auto categorization toggle on/off
     · Conversation summary toggle on/off
     · Gemini API key input field
   - Privacy:
     · App lock with BiometricPrompt
     · Hide message preview in notifications toggle
     · Read receipts toggle
   - Messages:
     · Default SMS app instructions
     · Delivery reports toggle
     · Auto delete old messages after X days
   - Blocked Numbers:
     · List of blocked numbers
     · Add to block list option
     · Unblock option per number
   - Backup and Restore:
     · Export messages to local JSON file
     · Import from backup file
   - About and version info

NAVIGATION:
- Bottom navigation bar with 4 tabs:
  Inbox, Search, Starred, Settings
- Archived and Smart Inbox accessible from Inbox
- Compose FAB on Inbox screen
- Smooth slide transitions between all screens
- Chat screen slides up from conversation item
- Material Design 3 with dynamic color theming

VISUAL DESIGN:
- Warm off-white background for light mode
- Deep charcoal background for dark mode
- Sent bubble color: warm coral or amber tone
- Received bubble color: soft neutral gray
- Mood color accents: amber, blue, red, gray
- Rounded pill shaped category chips
- Contact avatars with auto generated vibrant
  color backgrounds and white initial letters
- Smooth spring physics on all list animations
- Message send animation: bubble grows from input bar
- Typing indicator: three animated pulsing dots
- Skeleton shimmer loading for conversation list
- Rich notification with reply action inline
- Empty states: warm friendly illustrated scenes

SMART FEATURES:

Conversation Mood Detection:
- Analyze last 10 messages using Gemini API
- Classify mood as: Happy, Neutral, Urgent, Promotional
- Map mood to color: Amber, Blue, Red, Gray
- Store mood in Room Database per conversation
- Refresh mood classification via WorkManager every
  time new message received

AI Conversation Summary:
- Send last 5 messages of conversation to Gemini API
- Request single sentence summary of conversation topic
- Cache summary in Room Database
- Regenerate when new message arrives in conversation
- Fall back to raw last message if Gemini unavailable

Smart Categorization:
- On each new message received run categorization:
  · Check sender against saved contacts for Personal
  · Keyword matching for Work, Shopping, Finance, Promo
  · Regex pattern matching for OTP codes:
    detect 4-8 digit codes in messages from unknown
    senders with verification keywords
  · Store category in Room Database per conversation
- Allow manual category override by user

OTP Extraction:
- Regex patterns to detect OTP codes from all formats:
  · "Your OTP is 123456"
  · "Use code 1234 to verify"
  · "123456 is your verification code"
- Extract numeric code and display prominently
- Start countdown timer based on message timestamp
  defaulting to 10 minute expiry if not specified
- Auto copy to clipboard with haptic feedback option

Smart Reply Generation:
- On chat screen open send last 3 messages to Gemini
- Request 3 short contextual reply suggestions
- Each suggestion under 10 words
- Refresh suggestions on each new received message
- Cache suggestions per conversation in Room Database

Gemini Semantic Search:
- Send search query to Gemini API
- Extract structured search intent: contact name,
  date range, topic keywords, message type
- Use extracted parameters to query Room Database
  and ContentResolver with matching filters
- Rank results by relevance score and recency
- Highlight matched terms in result snippets

Link Preview Generation:
- On message containing URL detect link pattern
- Fetch Open Graph metadata from URL in background
- Display title, description, image, and domain
- Cache preview data in Room Database per URL
- Show loading shimmer while fetching

TECHNICAL REQUIREMENTS:
- Language: Kotlin
- Architecture: Clean Architecture with Presentation,
  Domain, and Data layers
- ViewModel, LiveData, StateFlow, Kotlin Coroutines
- Database: Room for conversations, messages, stars,
  categories, summaries, moods, OTPs, link previews,
  search history, archived list, blocked numbers
- SMS: ContentResolver for reading SMS and MMS,
  SmsManager for sending, BroadcastReceiver for
  incoming message detection
- AI: Gemini API for summaries, smart replies,
  compose assistant, semantic search, categorization
- Background: WorkManager for mood updates,
  summary generation, categorization on new messages
- Security: BiometricPrompt for app lock,
  EncryptedSharedPreferences for sensitive settings
- Notifications: NotificationManager with
  NotificationChannel, inline reply action,
  direct reply PendingIntent
- UI: Material Design 3, ViewBinding, MotionLayout,
  RecyclerView for chat and conversation list,
  ItemTouchHelper for swipe gestures
- Dependency Injection: Hilt
- Min SDK: 26, Target SDK: 34

PERMISSIONS REQUIRED:
- READ_SMS
- SEND_SMS
- RECEIVE_SMS
- READ_MMS
- RECEIVE_MMS
- READ_CONTACTS
- READ_CALL_LOG
- RECEIVE_BOOT_COMPLETED
- VIBRATE
- USE_BIOMETRIC
- USE_FINGERPRINT
- POST_NOTIFICATIONS
- INTERNET (for Gemini API and link previews)

GENERATE ALL FILES INCLUDING:
- MainActivity.kt and all Fragment files
- All ViewModel and Repository classes
- Use Cases for Clean Architecture domain layer
- Room Database, all DAOs, all Entity classes
- SMS ContentResolver repository class
- SmsManager sender class
- BroadcastReceiver for incoming SMS detection
- Gemini API service for all AI feature calls
- OTP extractor utility with regex patterns
- Link preview fetcher class
- Mood classifier class
- Conversation summarizer class
- Smart categorization engine class
- Smart reply generator class
- WorkManager Worker classes for all background tasks
- BiometricPrompt handler class
- NotificationManager helper with inline reply
- Custom Views: MoodColorBubble, TypingIndicator,
  ToneMeter, OTPCard, LinkPreviewCard,
  EmojiLargeBubble
- RecyclerView Adapters with DiffUtil for all lists
- ItemTouchHelper for swipe gestures on conversations
- AndroidManifest.xml with all permissions,
  receivers, and default SMS app configuration
- All XML layout files with Material Design 3
- Navigation graph with all destinations
- Gradle build files with all dependencies
- colors.xml, themes.xml, strings.xml, dimens.xml
- Proguard rules for Gemini and WorkManager

EDGE CASES TO HANDLE:
- App not set as default SMS app — show clear
  instructions screen to set as default with
  direct intent to system default apps settings
- No contacts permission — show phone numbers only
  without contact names gracefully
- Gemini API unavailable — disable all AI features
  gracefully with fallback to standard behavior
- Very long conversations 10000+ messages — paginate
  using Paging 3 with smooth scroll position restore
- MMS messages with images — display inline with
  download on demand for large attachments
- Group SMS — show all recipients in header
  handle replies to all vs sender
- Blocked number sends message — receive silently
  store in blocked folder never notify
- OTP message arrives — auto copy option with
  permission and haptic confirmation feedback
- No internet connection — disable AI features
  show offline indicator banner gracefully
- Dual SIM device — show SIM selector on compose
  remember preferred SIM per contact
- Message send failure — show retry option with
  error reason: no signal, blocked, invalid number
- Very large media MMS — show download button
  with file size warning before downloading

Follow clean architecture principles, add meaningful
comments throughout all files, ensure the app compiles
and runs without errors on Android SDK 26 and above,
and deliver a product that feels emotionally intelligent,
warm, and genuinely transforms how people experience
their daily SMS conversations.