# AuthApp — Flutter Assignment

A complete Flutter application built to fulfil the HR task requirement:
Splash Screen → Login → Signup → Home (All Users) — with local storage & session persistence.

---

## ✅ Features Implemented

| Requirement | Status |
|---|---|
| Splash Screen (animated) | ✅ |
| Login Screen (email + password) | ✅ |
| Signup Screen (name, email, mobile, password, confirm password, image) | ✅ |
| Home Screen with Bottom Navigation Bar | ✅ |
| All Users List with details | ✅ |
| My Profile tab | ✅ |
| Tap user card → detail bottom sheet | ✅ |
| Local data storage (SharedPreferences) | ✅ |
| Session management (auto-login) | ✅ |
| Password hashing (SHA-256) | ✅ |
| Form validation on all fields | ✅ |
| Image picker (camera + gallery) | ✅ |
| Logout with confirmation | ✅ |

---

## 📁 Project Structure

```
lib/
├── main.dart                    # App entry point
├── app_theme.dart               # Colors, theme config
├── models/
│   └── user_model.dart          # User data model
├── services/
│   ├── storage_service.dart     # SharedPreferences CRUD
│   └── auth_service.dart        # Login, signup, session logic
└── screens/
    ├── splash_screen.dart       # Splash with session check
    ├── login_screen.dart        # Login form
    ├── signup_screen.dart       # Signup form with image picker
    └── home_screen.dart         # Home + All Users + My Profile
```

---

## 🚀 Setup Instructions

### 1. Prerequisites
- Flutter SDK ≥ 3.0.0
- Android Studio / VS Code
- Android emulator or physical device

### 2. Clone / Copy the project
```bash
cd flutter_auth_app
flutter pub get
```

### 3. iOS Setup (if running on iOS)
Add these entries to `ios/Runner/Info.plist`:
```xml
<key>NSCameraUsageDescription</key>
<string>AuthApp needs camera access to take profile photos.</string>
<key>NSPhotoLibraryUsageDescription</key>
<string>AuthApp needs photo library access to choose a profile picture.</string>
```

### 4. Run the app
```bash
flutter run
```

---

## 🔐 How Session Works

1. On **Signup** — user data is stored in `SharedPreferences` as JSON.
2. On **Login** — credentials are verified (password compared as SHA-256 hash). On success, the user's ID is saved as the active session key.
3. On **App Launch** — `SplashScreen` reads the session key, finds the user, and navigates directly to `HomeScreen` if session exists.
4. On **Logout** — session key is cleared; next launch goes to `LoginScreen`.

---

## 📦 Dependencies Used

| Package | Purpose |
|---|---|
| `shared_preferences` | Local key-value storage |
| `image_picker` | Camera & gallery image selection |
| `uuid` | Generate unique user IDs |
| `crypto` | SHA-256 password hashing |

---

## 🎨 Design Highlights

- Indigo (`#4F46E5`) color scheme
- Gradient splash screen with animation
- Animated card entry on Login/Signup
- Bottom Navigation Bar with 2 tabs: **All Users** & **My Profile**
- User cards with avatar (image or initial letter)
- Tap any user card to see full detail in a bottom sheet
- Pull-to-refresh on the user list
- "You" badge highlighting the currently logged-in user
