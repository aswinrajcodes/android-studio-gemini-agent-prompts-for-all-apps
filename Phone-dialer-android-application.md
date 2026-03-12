You are an expert Android developer. Build a complete, 
production-ready Phone Dialer Android application in Kotlin 
using Android Studio with the following specifications:

SCREENS:
1. Dialpad Screen — numeric keypad with call button, 
   backspace, and real-time number display
2. Call Logs Screen — list of recent, missed, and outgoing 
   calls with contact name, number, call type icon, 
   duration, and timestamp
3. Contacts Screen — alphabetically sorted contact list 
   with search bar, contact avatar, name, and phone number
4. Favourites Screen — grid or list of starred contacts 
   for one-tap calling

NAVIGATION:
- Bottom navigation bar with 4 tabs: Dialpad, Recents, 
  Contacts, Favourites
- Material Design 3 UI components throughout

FUNCTIONALITY:
- Make outgoing phone calls using TelecomManager
- Read and display call logs using CallLog.Calls provider
- Read, add, edit, and delete contacts via ContactsProvider
- Star and unstar contacts as favourites using Room Database
- Search contacts by name or phone number in real time
- Long press contact to call, edit, or delete
- Handle all required runtime permissions gracefully with 
  proper rationale dialogs

TECHNICAL REQUIREMENTS:
- Language: Kotlin
- Architecture: MVVM with ViewModel and LiveData
- Database: Room for local favourites storage
- UI: Material Design 3, RecyclerView, ViewBinding
- Min SDK: 26, Target SDK: 34
- Handle edge cases: empty states, no permissions, 
  no contacts, no call logs

Generate all files including:
- MainActivity.kt
- All Fragment files for each screen
- ViewModel classes
- Room Database, DAO, and Entity classes
- RecyclerView Adapters
- AndroidManifest.xml with all permissions
- All XML layout files
- Navigation graph
- Gradle dependencies

Follow clean code principles, add comments, and ensure 
the app compiles and runs without errors.