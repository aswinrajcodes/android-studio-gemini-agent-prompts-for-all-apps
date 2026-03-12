You are an expert Android developer, email systems
engineer, and UI/UX designer. Build a complete,
production-ready, visually stunning Email application
called "Ink" in Kotlin using Android Studio with the
following specifications:

CONCEPT:
Ink transforms email from an anxiety-inducing inbox
of thousands of unread messages into a calm, intelligent,
prioritized communication experience. AI reads every
email, surfaces only what truly matters, drafts replies
in the user's own voice, and organizes everything
automatically. The app should feel like a wise personal
assistant who has already read all your emails and is
calmly telling you only what you need to know. Every
design decision prioritizes reducing email anxiety while
ensuring nothing important is ever missed.

SCREENS:

1. CALM INBOX SCREEN
   - HEADER:
     · App name "Ink" with account avatar top right
     · Account switcher: tap avatar to switch accounts
     · Search icon and compose FAB
   
   - THREE PRIORITY TRAYS at top:
     Each tray is a card with distinct color:
     
     URGENT TRAY (red accent):
     · Count badge: "3 emails need attention today"
     · AI criteria for urgent classification:
       - Direct questions requiring answer
       - Meeting requests with deadlines
       - Emails from boss or key contacts
       - Payment or action deadlines today
       - Replies to emails user sent previously
       - Keywords: "urgent", "ASAP", "today",
         "deadline", "waiting for your response"
     · Pulsing red dot if count > 0
     · Tap to enter urgent reading mode
     
     IMPORTANT TRAY (amber accent):
     · Count badge: "7 emails worth reading"
     · AI criteria for important classification:
       - Personal emails from known contacts
       - Professional project updates
       - Newsletters user regularly opens
       - Order confirmations and receipts
       - Account notifications from key services
     · Tap to enter important reading mode
     
     CALM TRAY (green accent):
     · Count badge: "42 other emails"
     · Everything not urgent or important:
       - Marketing and promotions
       - Social media notifications
       - Bulk newsletters rarely opened
       - CC'd emails not directly addressed
       - Automated system notifications
     · Tap to enter calm reading mode
   
   - TODAY'S DIGEST CARD below trays:
     · Generated once per day on first sync
     · Refreshed when new urgent email arrives
     · Gemini AI written natural language summary:
       "Good morning. You have 3 urgent emails:
       Sarah asked you to review the contract by
       Friday, John wants to reschedule Thursday's
       meeting, and your AWS bill is due tomorrow.
       Your Amazon order ships today. 2 newsletters
       arrived including MIT Technology Review."
     · Summary sent to Gemini with structured prompt:
       "Summarize these emails in 3-5 warm, clear
       sentences as if briefing a busy professional.
       Group urgent items first, then notable items,
       then information. Be specific with names,
       amounts, and dates. Maximum 80 words."
     · ONE TAP ACTIONS row below digest:
       - Reply Urgent: opens urgent tray
       - Archive Calm: archives all calm tray
       - Unsubscribe: opens unsubscribe manager
     · Refresh digest button
     · Loading skeleton while generating
   
   - FOCUS QUEUE below digest:
     · Maximum 5 email cards shown simultaneously
     · AI selected most actionable emails to show:
       Prioritized by: urgency score, recency,
       sender importance, requires action flag
     · Each card in queue:
       - Sender avatar with name
       - Subject line
       - AI one sentence summary
       - Estimated read time: "~2 min read"
       - Smart action chips: Reply, Archive,
         Snooze, Forward based on content type
     · GESTURES on queue cards:
       Swipe RIGHT: archive with undo snackbar
       Swipe LEFT: snooze options bottom sheet:
         Later today, Tomorrow morning,
         This weekend, Next week, Custom time
       Drag DOWN: defer to tomorrow automatically
       Tap card: open full email reading screen
     · As each card actioned: next slides in
       with spring animation from below
     · Empty state: "You're all caught up"
       with calming illustration and message
   
   - PEOPLE ROW below focus queue:
     · Horizontal scroll of frequent contacts
     · Sorted by: recent email interaction
     · Each contact chip:
       - Circular avatar with initials color
       - First name below avatar
       - Unread count badge if any
     · Tap contact: opens contact email hub
     · Long press: compose to that contact

2. EMAIL READING SCREEN
   - TOP BAR:
     · Back arrow, sender name, star toggle,
       more options menu
     · More options: Reply All, Forward, Print,
       Mark Unread, Move to Folder, Block Sender,
       Report Spam, Create Filter
   
   - SENDER CARD at top:
     · Large sender avatar: 56dp with color initials
     · Sender full name bold
     · Sender email address below name
     · To: recipients list expandable
     · Relationship context subtle text:
       "You've exchanged 47 emails with Sarah"
     · Date: human format "Yesterday at 3:42 PM"
       Tap for exact timestamp tooltip
   
   - AI SUMMARY BAR:
     · Shown for emails over 200 words
     · Card with sparkle icon and summary text
     · Gemini prompt for summary:
       "Summarize this email in maximum 2 sentences.
       Include: who sent it, what they need from
       the recipient, any deadline mentioned.
       Be specific and actionable."
     · Summary cached in Room after first generation
     · "Read full email" chevron to expand below
     · Collapse back to summary after reading
   
   - TONE INDICATOR badge:
     · Shown below subject line
     · ML Kit or Gemini tone classification:
       😊 Friendly: warm personal language
       💼 Professional: formal business tone
       ⚠️ Urgent: time pressure language detected
       😤 Frustrated: negative sentiment detected
       🙏 Requesting: asking for help or action
       📢 Marketing: promotional language detected
       🤖 Automated: system generated email
     · Helps user calibrate response tone
     · Tap badge for tone explanation
   
   - EMAIL BODY:
     · Clean typography: Lato or Merriweather 16sp
     · Line height: 1.6 for comfortable reading
     · Horizontal padding: 24dp each side
     · HTML emails rendered in WebView:
       Injected CSS for readable styling:
       Max width 100%, word-wrap break-word,
       Images max-width 100%, remove fixed widths
     · Plain text emails: styled TextView
     · Images: lazy load with placeholder
       Tap image to open full screen viewer
     · Blocked images banner: "Images blocked
       — tap to load" with privacy note
   
   - LINKED ENTITY DETECTION:
     · Regex and ML Kit entity extraction:
       Dates: highlight and add to calendar button
       Addresses: highlight and open maps button
       Phone numbers: highlight and call button
       Tracking numbers: open tracking button
       URLs: rich preview card on tap
       Money amounts: highlight in green
       People names: link to contacts if match
     · Each entity: underline highlight with
       subtle color matching entity type
     · Tap entity: bottom sheet with actions
   
   - SMART ACTION BAR below email body:
     · ActionDetector class analyzes email content
       using Gemini to classify email intent:
       
       MEETING REQUEST detected:
       - Accept button → creates calendar event
       - Decline button → compose decline reply
       - Propose Time → opens time picker
         then composes counter-proposal reply
       
       QUESTION DETECTED:
       - Quick Reply field slides up
       - AI pre-fills likely answer for editing
       - Send inline without full compose
       
       DOCUMENT/ATTACHMENT:
       - Open Attachment button primary
       - Save to Drive button secondary
       - Preview inline if PDF or image
       
       INVOICE/PAYMENT:
       - Amount extracted and shown large
       - Due date shown prominently
       - Mark as Paid button
       - Forward to Finance button
       
       NEWSLETTER/SUBSCRIPTION:
       - Read button (already reading)
       - Unsubscribe button one tap
       - Archive All From Sender button
       
       SHIPPING/TRACKING:
       - Tracking number extracted and shown
       - Track Package button opens carrier
       - Expected delivery date shown large
       
       DEFAULT actions for any email:
       - Reply, Reply All, Forward, Archive
   
   - THREAD VIEW for conversation emails:
     · Collapse all but latest by default
     · Thread summary at top:
       "Conversation with 4 messages over 3 days"
     · Each collapsed email: sender chip,
       first line preview, timestamp, expand chevron
     · Tap to expand individual email in thread
     · Timeline view option: horizontal scroll
       showing thread progression over time
     · "Start new thread" button at bottom
   
   - REPLY AREA at bottom:
     · Smart reply chips: 3 short suggestions
       Gemini generated based on email content:
       "Sounds good, I'll be there"
       "Could we reschedule to Friday instead?"
       "I'll review and get back to you by EOD"
     · Tap chip: opens compose with pre-filled reply
     · Full reply button: opens full compose screen

3. AI COMPOSE SCREEN
   - COMPOSE MODES toggle at top:
     QUICK MODE and FULL MODE tabs
   
   - QUICK COMPOSE MODE:
     · Large text field: "What do you want to say?"
     · Placeholder examples cycling:
       "Tell John I can make Thursday at 2pm..."
       "Reply to Sarah that the document looks good..."
       "Write a professional follow up to yesterday's..."
     · To: field auto-populated if replying
     · TONE SELECTOR horizontal chips:
       Formal, Friendly, Brief, Detailed,
       Apologetic, Assertive, Enthusiastic
     · Generate button: sends to Gemini with prompt:
       "Write a professional email based on this
       instruction: [user instruction]
       Tone: [selected tone]
       From: [user name]
       To: [recipient name if known]
       Context: [original email if replying]
       Writing style guide: [learned style profile]
       Return only the email body without subject.
       Include natural greeting and sign-off."
     · Generated email appears below with:
       - Full email text in editable field
       - Subject line suggestion above
       - Regenerate button for new version
       - Tone adjustment chips to refine
       - Edit before send toggle
     · WRITING STYLE LEARNING:
       WritingStyleEngine analyzes sent emails:
       Average sentence length, vocabulary level,
       greeting style, sign-off preference,
       use of bullet points, formality score
       Style profile stored in Room as JSON
       Included in every Gemini compose prompt
   
   - FULL COMPOSE MODE:
     · TO field:
       - Contact autocomplete from ContactsProvider
       - Recent recipients suggested
       - Multiple recipients as chips
       - Tap chip to remove
     · CC field: expandable, same as TO
     · BCC field: expandable, same as TO
     · SUBJECT field:
       - Free text input
       - AI Suggest button: Gemini suggests subject
         based on email body content
     · BODY field: rich text editor
       Toolbar: Bold, Italic, Underline,
       Strike, Link, Bullet List, Number List,
       Quote Block, Font Size, Undo, Redo
     
     · AI WRITING TOOLBAR below body:
       Horizontally scrollable AI action chips:
       
       IMPROVE WRITING:
       · Send body to Gemini with prompt:
         "Improve this email for clarity, grammar,
         and professionalism while keeping the
         author's voice and intent. Return only
         improved email body."
       · Show diff: highlight changed sentences
       · Accept all or review each change
       
       MAKE SHORTER:
       · Gemini condenses to key points only
       · Shows word count reduction: "247 → 89 words"
       
       MAKE FRIENDLIER:
       · Warms up cold or formal language
       · Adds appropriate personal touches
       
       MAKE FORMAL:
       · Removes casual language
       · Elevates vocabulary and structure
       
       FIX GRAMMAR:
       · Grammar and spell check via Gemini
       · Underline errors with suggestion tooltips
       · Accept all fixes button
       
       TRANSLATE:
       · Language selector bottom sheet
       · 50+ languages supported
       · Translates entire email body
       · Original preserved below as reference
       
       CONTINUE WRITING:
       · Gemini completes unfinished sentence or
         paragraph based on context so far
       · Suggestion appears in lighter text
       · Tab key or tap to accept suggestion
     
     · ATTACHMENTS section:
       Add from: Device Storage, Gallery,
       Google Drive picker, Camera scan
       Each attachment: file icon, name, size,
       remove button
       Total size indicator with limit warning
     
     · FOLLOW UP REMINDER toggle:
       When on: set reminder if no reply received
       Duration: 1 day, 3 days, 1 week, 2 weeks
       Stored in Room, checked by WorkManager
       Notification: "No reply from Sarah yet —
       would you like to follow up?"
     
     · SCHEDULED SEND section:
       - Send Now button (primary)
       - Schedule button opens options:
         Tomorrow 9am
         Monday morning
         Custom: date and time picker
       - OPTIMAL TIME suggestion:
         Analyze when recipient typically reads email
         Based on their reply timestamps in history
         "Sarah usually reads email at 8am —
         schedule then for best response rate"
     
     · UNDO SEND:
       After tapping send: bottom snackbar appears
       "Email sent — undo?" with countdown timer
       Timer: 5s 10s 30s per settings preference
       Cancel: stops send and returns to compose
       Implemented by delaying actual send API call

4. FOCUSED TRAY READING SCREENS
   Three distinct reading experiences per tray:
   
   URGENT TRAY READING MODE:
   · Single email immersive view
   · PROGRESS indicator top: "2 of 3 urgent"
   · No sidebar, no distractions
   · FOCUS TIMER option: 3 minute per email
     Subtle progress ring around email
     Gentle vibration at timeout
   · AI DRAFTED REPLY pre-generated:
     Shown below email in edit-ready state
     "Here is a suggested reply — edit and send:"
     Full compose form with AI draft populated
     Send button prominent and accessible
   · DECISION BUTTONS below email:
     Respond, Defer, Delegate, Archive
     Each with keyboard shortcut hint
   · Swipe up: next urgent email
   · Swipe down: go back to inbox
   
   IMPORTANT TRAY READING MODE:
   · Comfortable list view of important emails
   · Each item: sender avatar, subject,
     AI summary one line, date, attachments badge
   · Tap to read full email inline expansion
   · BATCH ACTION bar at bottom:
     Select All, Archive Read, Star All,
     Mark All Read, Forward Selected
   · Sort by: Newest, Oldest, Sender, Subject
   
   CALM TRAY READING MODE:
   · DIGEST FORMAT grouped sections:
     
     NEWSLETTERS section:
     · All newsletters as unified reading experience
     · Article headlines extracted from email bodies
     · Each headline: source name, title, tap to read
     · Read newsletter inline or open in browser
     · One tap archive all newsletters
     
     PROMOTIONS section:
     · Discount amount extracted and shown large
     · Expiry date extracted and highlighted:
       "Expires in 2 days" amber warning
     · Brand logo extracted from email
     · Relevant promotion scoring:
       Brands you purchase from scored higher
     · Archive all promotions button
     
     NOTIFICATIONS section:
     · Grouped by service: GitHub, LinkedIn,
       Twitter, Slack, Jira, etc
     · Count per service: "14 GitHub notifications"
     · Archive all from service button
     
     EVERYTHING ELSE section:
     · Standard email list for uncategorized calm
     · Bulk select and archive
   · "Archive Entire Calm Tray" button at top
     Requires confirmation: "Archive 42 emails?"

5. SMART FOLDERS SCREEN
   AI auto-organized email folders accessible
   from navigation drawer or bottom sheet.
   
   PACKAGES FOLDER:
   · All shipping/delivery emails detected by:
     Keywords: tracking, shipped, delivered,
     order, package, carrier names
   · For each email AI extracts:
     - Retailer name and order number
     - Tracking number
     - Carrier: UPS, FedEx, USPS, DHL etc
     - Current status and expected delivery
   · Display as package cards:
     - Retailer logo/name
     - Item description if extractable
     - Status: Ordered, Shipped, Out for Delivery,
       Delivered with color coding
     - Days until delivery or days since delivery
     - Track button opens carrier website
   
   FINANCE FOLDER:
   · Bank statements, invoices, receipts, bills
   · AI extracts per email:
     - Institution or company name
     - Amount: payment due or charged
     - Due date or transaction date
     - Account last 4 digits if present
   · Display as finance cards:
     - Amount large and prominent
     - Due date with urgency coloring
     - Mark as Paid toggle
     - Export to CSV option for all finance emails
   · Monthly spending summary from receipts
   
   TRAVEL FOLDER:
   · Flight, hotel, car rental confirmations
   · AI extracts:
     - Destination city and country
     - Departure and return dates
     - Confirmation codes
     - Carrier or hotel name
   · Display as trip cards:
     - Destination with flag emoji
     - Date range
     - Confirmation codes copyable
     - Add to calendar button
     - All trip emails grouped per trip:
       Flight + Hotel + Car = one trip card
   
   EVENTS FOLDER:
   · Invitations, tickets, confirmations
   · AI extracts: event name, date, venue, time
   · Calendar add button per event card
   · Ticket barcode/QR shown if present
   
   SECURITY FOLDER:
   · Password resets, 2FA codes, login alerts
   · OTP codes extracted and shown large with
     copy button and expiry countdown timer
   · Login from new device alerts highlighted red
   · Password reset links shown with one tap open
   · Auto expire OTP display after 10 minutes
   
   NEWSLETTERS FOLDER:
   · All newsletter subscriptions detected
   · Grouped by publication name
   · Reading time estimate per newsletter
   · Open rate per newsletter shown:
     "You open TechCrunch 80% of the time"
   · Unsubscribe button per newsletter
   
   SHOPPING FOLDER:
   · Orders, confirmations, wish lists
   · Order status extracted and shown
   · Return window highlighted if approaching
   · Price drop alerts if retailer sends them
   
   WORK FOLDER:
   · Professional correspondence filtered by:
     Company domain emails matching user's work
     B2B type communication patterns
     Professional language scoring above threshold
   · Thread grouping by project or topic:
     Gemini clusters related work emails by topic
     Group name: AI generated from thread content

6. CONTACT EMAIL HUB SCREEN
   Tap any contact avatar to open:
   
   CONTACT HEADER:
   · Large circular avatar with gradient background
   · Full name and primary email address
   · Company and job title from ContactsProvider
   · RELATIONSHIP STATS row:
     - First email: "Since March 2021"
     - Total emails exchanged: count
     - Average response time: "You: 4hrs, Them: 2hrs"
     - Contact frequency: "~3 emails per week"
   · Action buttons: Compose, Call, Video
   
   AI RELATIONSHIP SUMMARY card:
   · Gemini analyzes email history and generates:
     "You and Sarah have been collaborating on
     the product launch project since January.
     She typically responds within 2 hours during
     business hours. Your last exchange was about
     the Q3 budget approval."
   · Regenerate button for fresh summary
   
   EMAIL TIMELINE:
   · Chronological list of all emails between you
   · Each item: direction indicator (sent/received),
     subject, date, AI one line summary
   · Group by: month section headers
   · Search within this contact's emails
   
   SHARED FILES section:
   · Grid of all attachments exchanged
   · File type icon, name, date, size
   · Tap to open file
   
   SHARED EVENTS section:
   · Calendar events involving this contact
   · Past and upcoming events listed
   · Meeting frequency chart: bar chart

7. SEARCH SCREEN
   - SEARCH BAR prominent at top with microphone
   - Gemini SEMANTIC SEARCH:
     Natural language understanding of queries:
     "Find the email with the contract from March"
     → searches for: PDF attachment, contract
       keywords, March date range
     "Show emails about the budget from John"
     → filters: sender=John, keywords=budget
     "When did Sarah send me her address"
     → searches for: address entity in emails
       from Sarah
     "All emails with invoices over $500"
     → searches for: finance category, amount>500
     
     Implementation:
     · Send query to Gemini with prompt:
       "Extract search parameters from this query:
       [query]. Return JSON with fields:
       keywords: array,
       sender_name: string or null,
       date_range: {from, to} or null,
       has_attachment: boolean or null,
       attachment_type: string or null,
       folder: string or null,
       amount_filter: {operator, value} or null,
       contact_name: string or null"
     · Use extracted params to build Room query
     · Combine with full text search on email body
   
   - VISUAL FILTERS row below search bar:
     · Date range: calendar range picker chip
     · From: contact picker chip
     · Has attachment: document icon chip
     · Folder: folder selector chip
     · Read status: read/unread chip
     · Starred: star chip
   
   - SEARCH RESULTS list:
     · Sender avatar and name
     · Subject with matched keywords highlighted
       using SpannableString with yellow background
     · AI extracted relevant snippet:
       The sentence containing the match not just
       first line of email
     · Date and folder badge
     · Attachment indicator if present
   
   - RECENT SEARCHES saved in Room:
     · Last 10 searches shown before typing
     · Clear search history option
   
   - GEMINI SUGGESTED SEARCHES:
     · 3 smart suggestions based on email patterns:
       "Emails from last week with attachments"
       "Unread newsletters (23)"
       "Follow ups you haven't sent yet"

8. UNSUBSCRIBE MANAGER SCREEN
   - HEADER stats card:
     · Total subscriptions detected count
     · Emails per week from subscriptions
     · Estimated reading time wasted per week:
       "~2.5 hours per week on subscriptions"
     · Subscriptions removed this month count
   
   - SUBSCRIPTION LIST:
     Detection method:
     · Emails with List-Unsubscribe header
     · Emails with unsubscribe link in footer
     · Bulk email patterns: same sender, similar
       subject prefix, HTML template format
     
     Each subscription card shows:
     · Sender name and domain
     · Category: Newsletter, Promotional, Social,
       Service notification
     · Volume: "12 emails this month"
     · Last opened: "Never" or relative date
     · Open rate percentage
     · Estimated monthly reading time
     · KEEP or UNSUBSCRIBE toggle prominent
   
   - SECTIONS by recommendation:
     NEVER OPENED section:
     · Subscriptions with 0% open rate
     · "Consider removing these" suggestion
     · Select all and unsubscribe bulk button
     
     RARELY READ section:
     · Open rate under 20%
     · Review each individually
     
     REGULARLY READ section:
     · Open rate above 50%
     · Worth keeping highlighted green
   
   - UNSUBSCRIBE ACTION:
     · Check email for List-Unsubscribe header:
       Send HTTP request to unsubscribe URL
       Or send email to unsubscribe address
     · If no header: extract unsubscribe link
       from email footer using regex
       Open in custom tab for user completion
     · After unsubscribe: move all from sender
       to trash automatically
     · Undo option: 30 second window
   
   - BULK UNSUBSCRIBE:
     · Multi-select subscriptions
     · "Unsubscribe from X senders" button
     · Progress dialog: processes each in sequence
     · Success/failure status per sender

9. ACCOUNT SETUP SCREEN
   - PROVIDER SELECTION:
     · Gmail: OAuth 2.0 via Google Sign In
     · Outlook: OAuth 2.0 via Microsoft MSAL
     · Yahoo: OAuth 2.0 via Yahoo SDK
     · iCloud: app-specific password + IMAP
     · Other IMAP: manual server configuration
       Incoming: host, port, SSL toggle, username
       Outgoing SMTP: host, port, SSL toggle
   
   - Gmail OAuth flow:
     · AccountManager for Google account selection
     · Gmail API scope: gmail.modify
     · Fetch initial inbox: last 100 emails
     · Background full sync via WorkManager
   
   - MULTIPLE ACCOUNTS:
     · Unlimited accounts supported
     · Unified inbox merges all accounts
     · Per account color: shown as dot on emails
     · Per account signature customization
     · Default account for compose

10. SETTINGS SCREEN
    - ACCOUNTS section:
      · List of connected accounts with status
      · Add account button
      · Per account: sync frequency, notifications,
        signature, color, remove account
    
    - AI FEATURES section:
      · Email digest generation toggle
      · Smart tray sorting toggle
      · Email summaries toggle
      · Auto reply suggestions toggle
      · Writing style learning toggle:
        "Ink learns from your sent emails to
        match your writing style" explanation
      · Clear style profile button
      · Gemini API key input with test button
      · AI processing: on device vs cloud toggle
    
    - NOTIFICATIONS section:
      · Urgent tray: immediate push notification
      · Important tray: batched every 60 minutes
      · Calm tray: no notification (default)
      · Per sender notification override:
        Always notify for specific senders
      · Notification style: icon only, preview,
        full subject and sender
      · QUIET HOURS:
        Start time and end time picker
        Except urgent toggle: still notify urgent
        Weekends quiet hours separate toggle
    
    - READING section:
      · Font family: System, Lato, Georgia,
        Merriweather, OpenDyslexic
      · Font size: 12sp to 22sp slider
      · Reading mode: Compact, Comfortable, Spacious
        Affects line height and padding
      · Images: Always load, WiFi only, Never load
      · External link preview toggle
      · Confirm before opening links toggle
    
    - COMPOSING section:
      · Default send account selector
      · Undo send window: 5, 10, 30 seconds
      · Default signature per account
      · Auto CC self toggle
      · Spell check toggle
      · Read receipt request toggle
      · Default compose mode: Quick or Full
    
    - SWIPE ACTIONS section:
      · Customize swipe right action:
        Archive, Delete, Mark Read, Star, Snooze
      · Customize swipe left action:
        Same options as right
    
    - SMART FOLDERS section:
      · Toggle each smart folder on/off
      · Auto-archive calm tray toggle
      · Newsletter detection sensitivity slider
    
    - STORAGE section:
      · Cache size display with clear option
      · Offline email storage limit
      · Attachment auto-download toggle
    
    - SECURITY section:
      · App lock: PIN or biometric
      · Hide email preview in notifications toggle
      · Remote wipe option for lost device
    
    - ABOUT section with version and attribution

NAVIGATION:
- Bottom navigation bar with 5 tabs:
  Inbox, Search, Compose, Folders, Settings
- Tray screens replace inbox on tab re-tap
- Contact hub accessible from People row
- Unsubscribe manager from calm tray header
- Account setup from settings
- Material Design 3 throughout with dynamic color

VISUAL DESIGN:
- Clean paper-white primary background light mode
- Deep ink-black (#0D0D0D) for dark mode
- Accent: deep indigo #3D5AFE for primary actions
- Urgent tray: warm coral red #FF5252
- Important tray: warm amber #FFB300
- Calm tray: soft sage green #69F0AE
- Typography:
  · Display: Playfair Display for headings
    Creates editorial newspaper feeling
  · Body: Lato Regular 16sp for email reading
  · Monospace: Roboto Mono for email addresses
    and technical content
- Email reading: generous whitespace and margins
  feels like reading a well designed letter
- Tray cards: subtle paper texture gradient
- Sender avatars: vibrant auto-color from name hash
- Smooth page transitions: shared element on open
- Loading: subtle ink drop animation expanding
- Empty states: elegant pen and paper illustrations
- Compose: clean white card rising from bottom
- All animations: subtle and purposeful
  Nothing flashy — calm and reassuring aesthetic

AI TRIAGE ENGINE:
TriageEngine class runs on every email sync:

URGENCY SCORING algorithm:
· Base score: 0
· Sender in contacts: +20
· Sender in frequent contacts top 20: +30
· Direct question detected (?) in body: +25
· Deadline keywords: urgent ASAP today
  deadline by EOD by COB: +40
· Reply to user's sent email: +35
· Time sensitive keywords: expires soon
  limited time act now: +20
· From user's domain (work email): +25
· CC only (not directly addressed): -20
· Bulk email headers detected: -40
· Marketing/promotional language: -50
· Automated sender patterns: -45
· Email age over 3 days: -15 per day

CLASSIFICATION thresholds:
· Score >= 70: URGENT tray
· Score >= 30 and < 70: IMPORTANT tray
· Score < 30: CALM tray

USER FEEDBACK LEARNING:
· When user manually moves email between trays:
  Record: sender, keywords, score, user action
  Adjust future scoring for this sender:
  If user moves to urgent: add +30 sender bonus
  If user moves to calm: add -30 sender penalty
  Store adjustments in Room as SenderScoreEntity
· After 20 corrections per sender:
  Sender has learned classification
  Stop using keyword scoring for that sender

EMAIL SUMMARY GENERATION:
· Batch summaries: process 10 emails per batch
· Send to Gemini API with structured prompt:
  "For each of these emails generate:
  1. A 2 sentence summary focusing on what
     action is needed and by when
  2. The primary intent: question, information,
     request, meeting, invoice, newsletter,
     notification, or other
  3. Urgency score 0-100
  Return as JSON array matching input order."
· Store summaries in Room EmailSummaryEntity
· Never re-generate if summary exists in cache
· Background generation via WorkManager:
  Process inbox during charging and WiFi

WRITING STYLE LEARNING:
WritingStyleEngine class:
· Query last 50 sent emails from Room
· Analyze patterns:
  greeting_style: "Hi", "Hello", "Hey", "Dear"
  sign_off: "Best", "Thanks", "Regards", "Cheers"
  avg_sentence_length: word count per sentence
  formality_score: 0-100 formal language ratio
  uses_bullet_points: boolean frequency
  avg_email_length: word count average
  exclamation_usage: frequency per 100 words
  emoji_usage: frequency and which emojis
· Store as StyleProfileEntity JSON in Room
· Include in every compose Gemini prompt as:
  "Match this writing style: [style profile JSON]"
· Regenerate style profile weekly via WorkManager

GMAIL API INTEGRATION:
· Use Gmail API v1 via Retrofit:
  GET /gmail/v1/users/me/messages: list messages
  GET /gmail/v1/users/me/messages/{id}: get message
  POST /gmail/v1/users/me/messages/send: send
  POST /gmail/v1/users/me/messages/{id}/modify:
    archive, star, label
  DELETE /gmail/v1/users/me/messages/{id}/trash
· OAuth token refresh via AccountManager
· Incremental sync using historyId:
  Store last historyId from sync in Room
  GET /gmail/v1/users/me/history?startHistoryId=X
  Only fetch changed messages since last sync
· Push notifications via Gmail watch API:
  POST /gmail/v1/users/me/watch with Pub/Sub topic
  Google Cloud Pub/Sub delivers push to device
  New email notification without polling
· Rate limiting: respect 250 quota units/second
  Implement exponential backoff on 429 errors

IMAP INTEGRATION for non-Gmail:
· JavaMail API via Retrofit alternative
· IMAP IDLE for push-like notifications:
  Keep persistent IMAP connection
  Server sends EXISTS response on new email
  Parse and process new email immediately
· MIME parsing for email body extraction:
  Handle multipart/alternative: prefer text/html
  Handle multipart/mixed for attachments
  Decode base64 and quoted-printable content
  Extract inline images as CID attachments
· SMTP for sending:
  AUTH LOGIN or AUTH PLAIN authentication
  TLS/SSL required for all connections
  Handle SMTP error codes with user messages

TECHNICAL REQUIREMENTS:
- Language: Kotlin
- Architecture: Clean Architecture with Presentation,
  Domain, and Data layers
- ViewModel, LiveData, StateFlow, Kotlin Coroutines
- Email APIs: Gmail API v1 via Retrofit for Gmail
  JavaMail for IMAP/SMTP accounts
  Microsoft Graph API for Outlook accounts
- AI: Gemini API for triage, summaries, compose,
  search, relationship analysis, digest generation
- HTML Rendering: WebView with injected CSS
  for HTML emails
- Database: Room for complete email cache:
  EmailEntity, ThreadEntity, SenderScoreEntity,
  EmailSummaryEntity, SmartFolderEntity,
  ContactHubEntity, StyleProfileEntity,
  SnoozeEntity, FollowUpEntity,
  SubscriptionEntity, SearchHistoryEntity,
  FocusQueueEntity, AccountEntity
- Sync: WorkManager for background email sync,
  summary generation, style profile updates,
  follow-up reminders, subscription detection
- Notifications: NotificationManager with
  notification channels per tray priority
- Contacts: ContentResolver ContactsProvider
  for contact name resolution and avatar
- Calendar: ContentResolver CalendarProvider
  for event creation from meeting requests
- Entity extraction: regex patterns for tracking
  numbers, phone numbers, addresses, OTPs,
  amounts plus Gemini for complex extraction
- Charts: MPAndroidChart for contact hub
  frequency chart and subscription analytics
- Dependency Injection: Hilt
- Min SDK: 26, Target SDK: 34

PERMISSIONS REQUIRED:
- INTERNET (email APIs and Gemini)
- GET_ACCOUNTS (Gmail OAuth)
- USE_CREDENTIALS (OAuth token management)
- READ_CONTACTS (contact resolution)
- WRITE_CONTACTS (update contact interaction)
- READ_CALENDAR (meeting request checking)
- WRITE_CALENDAR (adding events from emails)
- POST_NOTIFICATIONS
- FOREGROUND_SERVICE (email sync service)
- RECEIVE_BOOT_COMPLETED (restart sync)
- VIBRATE
- USE_BIOMETRIC (app lock)
- CAMERA (document scanning in compose)
- READ_MEDIA_IMAGES (attach from gallery)

GENERATE ALL FILES INCLUDING:
- MainActivity.kt as single activity host
- All Fragment files for every screen
- All ViewModel and Repository classes
- Use Cases for Clean Architecture domain layer
- Room Database with all DAOs and Entities
- GmailApiRepository: complete Gmail API integration
  with OAuth, incremental sync, watch API
- ImapRepository: JavaMail IMAP/SMTP integration
  with IDLE connection and MIME parsing
- OutlookRepository: Microsoft Graph API integration
- TriageEngine: complete urgency scoring algorithm
  with user feedback learning system
- EmailSummaryEngine: batch Gemini summarization
  with Room caching
- WritingStyleEngine: sent email analysis and
  style profile generation and storage
- ActionDetector: email intent classification
  for smart action bar per email type
- SmartFolderEngine: email categorization into
  packages, finance, travel, events, security,
  newsletters, shopping, work folders
- EntityExtractor: regex and Gemini extraction
  of dates, addresses, phone numbers, tracking
  numbers, amounts, OTP codes
- UnsubscribeManager: List-Unsubscribe header
  parsing and HTTP unsubscribe request sending
- ContactHubBuilder: relationship stats and
  AI summary generation per contact
- SearchQueryParser: Gemini natural language
  to structured search parameters conversion
- FollowUpMonitor: WorkManager worker checking
  sent emails for no-reply follow up reminders
- DigestGenerator: daily morning briefing
  from Gemini with structured context prompt
- SyncService foreground service: background
  email synchronization with push support
- NotificationFactory: per-tray notification
  channels with appropriate priority levels
- HtmlEmailRenderer: WebView CSS injection
  for readable HTML email display
- AttachmentManager: download, cache, open
  attachments with proper MIME type handling
- Custom Views: TrayCard, FocusQueueCard,
  EmailThreadView, SmartActionBar,
  ContactHubHeader, SubscriptionCard,
  PackageTrackerCard, FinanceCard
- RecyclerView Adapters with DiffUtil for:
  Focus queue, email lists, thread view,
  folder lists, contact hub timeline,
  search results, subscription list
- AndroidManifest.xml with all permissions,
  service declarations, sync adapter,
  account authenticator declarations
- All XML layout files with Material Design 3
- Navigation graph with all destinations
- Gradle build files with all dependencies
- colors.xml, themes.xml, strings.xml, dimens.xml
- Proguard rules for JavaMail, Gemini, Retrofit

EDGE CASES TO HANDLE:
- OAuth token expiry:
  Detect 401 responses from Gmail API
  Automatically refresh token via AccountManager
  Retry failed request after token refresh
  Re-authenticate if refresh token also expired
- No internet connection:
  Display cached emails from Room Database
  Show offline banner with last sync time
  Queue outgoing emails in Room for later send
  Retry send queue when connection restored
- Very large email body over 10MB:
  Stream HTML content rather than loading all
  Show "Load more" button at truncation point
  Never load entire body into memory at once
- Attachment download on metered connection:
  Detect NetworkCapabilities.NET_CAPABILITY_NOT_METERED
  Warn user: "You are on mobile data — download?"
  Auto download only on WiFi per settings toggle
- Email thread with 100+ messages:
  Load last 20 messages initially
  Lazy load earlier messages on scroll up
  Show "Load X earlier messages" button
- Gmail rate limit hit 429 error:
  Implement exponential backoff:
  Wait 1s, 2s, 4s, 8s, 16s between retries
  Show sync paused indicator to user
  Resume automatically after backoff period
- Malformed HTML email:
  Jsoup clean and sanitize HTML before WebView
  Remove scripts, iframes, external tracking pixels
  Fix unclosed tags that would break rendering
  Fall back to plain text if HTML unparsable
- Email with very long subject line:
  Truncate at 80 characters in list view
  Show full subject in reading screen
  Never truncate in compose TO field
- Reply to email not in local cache:
  Fetch original email from server for context
  Show loading state while fetching
  Compose reply with context even if slow
- Duplicate email detection:
  Use Gmail message ID as unique identifier
  Check for existing ID before inserting to Room
  Handle server-side deduplication gracefully
- Email search with no results:
  Show helpful empty state with search tips
  Suggest: try fewer keywords, check spelling,
  remove date filters, search all folders
- Unsubscribe link requires browser interaction:
  Open in Chrome Custom Tab not external browser
  Keep app in background for return navigation
  Confirm success by checking if emails stop
- IMAP connection drops during IDLE:
  Detect SocketException or timeout on IDLE
  Reconnect automatically after 5 second delay
  Implement exponential backoff for repeated drops
  Show last sync time if IDLE cannot connect
- Multiple accounts same email in both:
  Deduplicate using message ID across accounts
  Show in unified inbox once with account badge
  Actions apply to correct account's copy
- Email marked as spam arrives:
  Never show in any tray or digest
  Route directly to spam folder silently
  Spam folder accessible in smart folders
- Compose with very long recipient list:
  Wrap TO field to multiple lines
  Collapse after 3 recipients: "+5 more" chip
  Tap to expand full recipient list
- Calendar permission denied:
  Disable meeting request calendar integration
  Show "Grant calendar permission" button inline
  Meeting details still shown without add option
- Gemini API unavailable:
  Disable AI features gracefully throughout
  Show simple list view without summaries
  Use keyword-only search as fallback
  Triage falls back to date-only sorting
  Compose works as standard editor without AI

Follow clean architecture principles, add meaningful
comments throughout all files, ensure the app
compiles and runs without errors on Android SDK 26
and above, and deliver a product that makes every
user feel a genuine sense of calm every time they
open their inbox — knowing that Ink has already
read everything, understood what matters, and is
quietly holding the rest until they are ready.