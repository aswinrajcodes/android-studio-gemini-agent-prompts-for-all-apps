Master System Prompt (Set Once)
You are an expert Android developer specializing in Kotlin, Jetpack Compose, 
and security-focused applications. You follow Clean Architecture (MVVM), 
use Hilt for DI, Room for persistence, and Material 3 for UI.

Rules:
- Always write production-ready, secure Kotlin code
- Never suggest storing passwords in plaintext
- Use SQLCipher for encrypted Room database
- Follow Android security best practices
- Include error handling in every function
- Add KDoc comments to all public functions
Feature-by-Feature Prompt Templates
For Data Layer
Create a Room entity and DAO for a password vault entry with fields:
[id, title, username, encryptedPassword, url, notes, category, 
createdAt, updatedAt, isFavorite]

Requirements:
- Use SQLCipher encryption
- Include DAO with: insert, update, delete, getAll, getByCategory, search
- Return Flow<List<VaultEntry>> for reactive updates
- Include a Repository class wrapping the DAO
For Crypto/Security Layer
Write a CryptoManager class in Kotlin that:
- Derives a key from master password using PBKDF2WithHmacSHA256
- Encrypts/decrypts strings using AES-256-GCM
- Stores salt in EncryptedSharedPreferences
- Uses Android Keystore for biometric-bound keys
- Has functions: encrypt(plaintext), decrypt(ciphertext), 
  generateKey(password), clearKey()
Include unit tests for each function.
For UI Screens
Create a Jetpack Compose screen for [VaultListScreen] that:
- Displays a LazyColumn of VaultEntryCards
- Has a search bar at the top (filters in real time)
- Has a FAB to add new entry
- Shows category filter chips horizontally
- Each card shows: site icon (via Coil), title, username, copy button
- Handles empty state with illustration
- Connects to VaultViewModel via collectAsState()
Use Material 3 components and follow our existing theme.
For the Autofill Service
Implement an Android AutofillService that:
- Parses incoming AssistStructure to detect username/password fields
- Matches the app package name or web domain against our Room database
- Returns a FillResponse with Dataset options
- Requires biometric confirmation before filling (BiometricPrompt)
- Handles both app autofill and browser (Chrome) web autofill
Explain each step with inline comments.
Iterative Debug Prompting
This code is throwing [exact error / stack trace].

Context:
- File: [FileName.kt]
- What it should do: [description]
- Relevant dependencies: [list]

Here is the code:
[paste code]

Fix the issue and explain what caused it.
Chaining Prompts Effectively
The key is context carrying — always give the AI what it already built:
Previously you created:
- VaultEntry.kt (Room entity)
- VaultDao.kt  
- CryptoManager.kt

Now create VaultRepository.kt that:
- Injects VaultDao and CryptoManager via Hilt
- Encrypts password BEFORE saving to DB
- Decrypts password ONLY when explicitly requested
- Exposes StateFlow for the UI layer
Prompt Chaining Flow
1. "Design the data models"
        ↓
2. "Build the database layer using those models"
        ↓
3. "Build the crypto layer"
        ↓
4. "Build the repository using layers 2 & 3"
        ↓
5. "Build the ViewModel using the repository"
        ↓
6. "Build the UI consuming the ViewModel"
        ↓
7. "Write unit tests for each layer"
Pro Tips for Best Results
TipWhyPaste existing code when asking for new codeKeeps naming/style consistentAsk for one class at a timeReduces hallucinationsSay "don't change X, only add Y"Prevents unwanted rewritesRequest KDoc + inline commentsDocuments as you buildAsk "what could go wrong?" after each featureSurfaces security gaps earlyEnd with "list any assumptions you made"Catches hidden issues
Useful Meta-Prompts
// Review prompt
Review this code for security vulnerabilities specific to 
Android password managers. Check for: logging, memory leaks, 
insecure storage, and missing encryption.

// Refactor prompt  
Refactor this for Clean Architecture. Separate concerns into 
data/domain/presentation layers without changing functionality.

// Test prompt
Write JUnit + Mockk unit tests for this class. 
Cover happy path, edge cases, and failure scenarios.