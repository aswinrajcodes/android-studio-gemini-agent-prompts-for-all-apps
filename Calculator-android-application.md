You are an expert Android developer, mathematics
engineer, and UI/UX designer. Build a complete,
production-ready, visually stunning Calculator
application called "Calc" in Kotlin using Android
Studio with the following specifications:

CONCEPT:
Calc transforms the calculator from a dumb number
cruncher into an intelligent math companion. It
understands plain English problems, explains every
step of its working, remembers every calculation,
converts anything, solves real world financial
problems, and graphs functions interactively. The
app should feel premium, precise, and genuinely
smarter than any calculator the user has ever used.
Every interaction should feel satisfying, immediate,
and intellectually empowering.

SCREENS:

1. MAIN CALCULATOR SCREEN
   - Full screen calculator with two zones:
     DISPLAY ZONE top 40% of screen:
     · Expression display area:
       - Full mathematical expression shown as typed
         e.g. "3 × (12 + 8) ÷ 4"
       - Horizontally scrollable if expression overflows
       - Syntax highlighting using SpannableString:
         Numbers: bright white color
         Operators + - × ÷: amber yellow color
         Brackets ( ): electric blue color
         Functions sin cos log: soft green color
         Constants π e φ: purple color
       - Cursor blinks at input position
       - Tap anywhere in expression to move cursor
       - Select text by long press for copy/cut/paste
     · Live result preview:
       - Updates instantly as expression changes
       - Shown below expression in smaller muted text
       - Shows "..." while computing complex expressions
       - Shows error reason if expression invalid:
         "Missing closing bracket"
         "Division by zero"
         "Invalid function argument"
       - Animated number roll when result changes:
         Digits roll up like slot machine on change
     · Previous calculation ghost:
       - Last completed calculation shown above
         expression in smallest faintest text
       - Tap to restore previous expression
     · Result display:
       - After equals: result shown large and bold
       - Long press result to copy with confirmation
       - Swipe result left: copy to clipboard
       - Swipe result right: paste into new expression
       - Tap result to use as start of next expression
   - KEYPAD ZONE bottom 60% of screen:
     · Standard layout 5 rows 4 columns:
       Row 1: C, ( ), %, ÷
       Row 2: 7, 8, 9, ×
       Row 3: 4, 5, 6, -
       Row 4: 1, 2, 3, +
       Row 5: +/-, 0, ., =
     · Backspace button replaces C when expression
       has content: long press backspace clears all
     · Brackets button intelligently inserts:
       Opens bracket if expression needs it
       Closes bracket if open bracket exists
       Shows count of unclosed brackets as badge
     · Equals button: larger than other keys
       with distinct color for visual hierarchy
     · All keys: rounded rectangle shape
       subtle press animation scaling to 0.95x
       haptic feedback on every press
       satisfying click sound optional
     · Key colors:
       Number keys: dark surface color
       Operator keys: slightly lighter surface
       Equals key: accent color prominent
       Function keys: distinct third color
   - GESTURE CONTROLS:
     · Swipe up on keypad: reveals scientific panel
       sliding up with spring animation
     · Swipe down on scientific panel: hides it
     · Swipe left on display: opens history panel
       sliding in from right edge
     · Swipe right on history panel: closes it
     · Two finger swipe up: opens AI solver screen
     · Shake device: clear current expression
       with confirmation haptic pattern
   - EXPRESSION INTELLIGENCE ENGINE:
     · Auto close brackets on equals press
     · Auto insert multiplication:
       "2(" becomes "2×("
       ")(" becomes ")×("
       "2π" becomes "2×π"
     · Prevent consecutive operators
     · Prevent leading operators except minus
     · Allow chaining: result + new number continues
     · Percentage context awareness:
       "200 + 15%" computes as "200 + 30" not "200.15"
       "200 × 15%" computes as "200 × 0.15" = 30

2. SCIENTIFIC MODE PANEL
   - Slides up from bottom of keypad on swipe up
   - Two rows of scientific function buttons
   - ROW 1: sin, cos, tan, log, ln, √, x², xⁿ
   - ROW 2: asin, acos, atan, log₂, ∛, |x|, n!, π
   - SECOND PAGE swipe left on scientific panel:
   - ROW 1: sinh, cosh, tanh, nPr, nCr, e, φ, c
   - ROW 2: mod, gcd, lcm, ceil, floor, round, rand, e^x
   - DEG/RAD toggle prominent at top right of panel
     Current mode shown as badge on trig functions
   - MEMORY ROW always visible above scientific panel:
     · M+ adds current result to memory register
     · M- subtracts current result from memory
     · MR recalls memory value into expression
     · MC clears memory register
     · Memory indicator dot shown in display area
       when memory register contains non-zero value
     · Memory value shown as tooltip on MR press
   - Each function button:
     · Tap inserts function with open bracket:
       "sin(" ready for argument input
     · Long press shows tooltip with:
       Function description
       Example input and output
       Current angle mode reminder for trig

3. AI SOLVER SCREEN
   - Full screen with prominent text input at top
   - Placeholder text cycles through examples:
     "What is 15% tip on a $47.50 bill?"
     "Split $234 equally between 6 people"
     "Days between March 5 and July 18 2024"
     "Monthly payment: $15000 at 7% over 3 years"
     "Solve x² + 5x + 6 = 0"
     "Area of circle with radius 8cm"
     "Convert 5 feet 11 inches to centimeters"
   - Microphone button: speech to text input
   - Submit button sends query to Gemini API
   - Loading state: animated thinking dots
     with messages: "Understanding your problem..."
     "Working out the solution..." "Almost done..."
   - RESPONSE DISPLAY:
     · ANSWER CARD at top:
       - Final answer extra large bold prominent
       - Answer unit label if applicable
       - Copy answer button
       - Send to calculator button: pastes numeric
         result into main calculator display
     · WORKING CARD below answer:
       - Step by step solution numbered list
       - Each step shows operation performed
       - Mathematical notation rendered beautifully
       - Intermediate values shown per step
       - Formula used highlighted in accent color
     · VISUAL CARD if applicable:
       - Geometric shape diagram for area/volume
       - Timeline for date calculations
       - Chart for financial projections
       - Graph for equation solving
     · RELATED CALCULATIONS card at bottom:
       - 3 suggested follow-up calculations
       - e.g. after tip calculation:
         "Calculate tip for different percentages"
         "Split total bill between people"
         "Calculate tax on this amount"
       - Tap suggestion to auto-populate input
   - History of AI queries in session
     scrollable below input when no active query
   - Clear button to reset AI screen

4. CONVERTER SCREEN
   - Category chips horizontal scroll at top:
     📏 Length, ⚖️ Weight, 🌡️ Temperature,
     💧 Volume, ⏱️ Time, 📐 Area, ⚡ Energy,
     💾 Data, 💰 Currency, 🚀 Speed, 💡 Power,
     📡 Frequency, 🔋 Pressure, 🔊 Sound,
     👟 Shoe Size, 👔 Clothing Size
   - CONVERTER INTERFACE for each category:
     · Two large input cards stacked vertically
     · Each card:
       - Unit selector dropdown showing current unit
       - Large number input field
       - Unit full name below input
       - Clear button inside field
     · Swap button between cards rotates 180deg
       on tap and swaps both unit and value
     · Both fields update bidirectionally:
       Edit top field: bottom updates instantly
       Edit bottom field: top updates instantly
     · Formula display between cards:
       "Multiply by 1.60934" for km to miles
       "Subtract 32 then multiply by 5/9" for F to C
     · Quick conversion chips below cards:
       Common pairs for this category as chips
       Tap chip to set both units instantly
   - LENGTH units: mm, cm, m, km, inch, foot,
     yard, mile, nautical mile, light year,
     astronomical unit, parsec
   - WEIGHT units: mg, g, kg, tonne, oz, lb,
     stone, short ton, long ton, carat
   - TEMPERATURE units: Celsius, Fahrenheit,
     Kelvin, Rankine, Réaumur
   - VOLUME units: ml, cl, dl, l, m³, tsp, tbsp,
     fl oz, cup, pint, quart, gallon, barrel
   - TIME units: nanosecond, microsecond,
     millisecond, second, minute, hour, day,
     week, month, year, decade, century
   - DATA units: bit, byte, KB, MB, GB, TB, PB
     both decimal (1000) and binary (1024) modes
   - CURRENCY: live rates via ExchangeRate-API
     · 170+ currencies supported
     · Last updated timestamp shown prominently
     · Offline fallback to cached rates with warning
     · Favourite currencies for quick access
     · Rate trend indicator: up/down from yesterday
   - SPEED units: m/s, km/h, mph, knots, Mach,
     speed of light fraction
   - AREA units: mm², cm², m², km², inch², ft²,
     acre, hectare, square mile

5. HISTORY SCREEN
   - Slides in from right edge on swipe
   - Or accessible via bottom navigation tab
   - Full calculation history log:
     · Grouped sections: Today, Yesterday,
       This Week, This Month, Older
     · Each history item card:
       - Full expression with syntax highlighting
       - Result in large text
       - Timestamp in relative format:
         "2 minutes ago", "Yesterday 3:45pm"
       - Category badge: Basic, Scientific,
         AI Solved, Conversion, Financial, Graph
       - Pinned indicator star if pinned
     · Tap item: restores expression to calculator
     · Long press item context menu:
       Copy Expression, Copy Result, Pin, Delete,
       Share, Send to AI Solver
     · Swipe left: delete with undo snackbar
     · Swipe right: pin to top of history
   - PINNED SECTION at very top:
     · Max 10 pinned calculations
     · Drag to reorder pinned items
     · Pinned items persist across app sessions
   - Search bar at top:
     · Search by expression content or result value
     · Real time filtering as user types
     · Highlight matched terms in results
   - Filter chips: All, Basic, Scientific, AI,
     Financial, Conversion, Graphing, Pinned
   - Sort options: Newest, Oldest, Largest Result,
     Most Recently Accessed
   - Export options:
     · Export as plain text file
     · Export as CSV with columns:
       Expression, Result, Category, Timestamp
     · Share via standard Android share sheet
   - Clear history: by category or all
     with confirmation dialog sho