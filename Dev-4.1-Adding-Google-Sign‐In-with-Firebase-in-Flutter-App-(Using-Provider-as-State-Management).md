### Step 1: Prepare Your Project

* Open your Flutter project.
* Open `pubspec.yaml`.
* Add these dependencies:

```yaml
dependencies:
  firebase_core: latest_version
  firebase_auth: latest_version
  google_sign_in: latest_version
  provider: latest_version
```

* Run:

```bash
flutter pub get
```

---

### Step 2: Set Up Firebase

* Go to [[Firebase Console](https://console.firebase.google.com/)](https://console.firebase.google.com/)

* Create a new Firebase project.
<img width="325" alt="image" src="https://github.com/user-attachments/assets/2ec34e7e-28d1-493c-8e7e-f52b7efd8229" />


* For Android:

  * Add your app’s package name.
  * Download `google-services.json`.
  * Place it in `android/app/`.

* For iOS:

  * Add your iOS bundle ID.
  * Download `GoogleService-Info.plist`.
  * Place it in `ios/Runner/`.

* In the Firebase Console, enable **Google Sign-In** under **Authentication > Sign-in method**.

---

### Step 3: Configure Android Project

* In `android/build.gradle`, add:

```gradle
classpath 'com.google.gms:google-services:latest_version'
```

* In `android/app/build.gradle`, add at the bottom:

```gradle
apply plugin: 'com.google.gms.google-services'
```

---

### Step 4: Create the Authentication Components

#### a. Create `user_model.dart`

* Define a simple user model with fields like `uid`, `name`, `email`, `photoUrl`.

#### b. Create `auth_service.dart`

* Implement Firebase logic:

  * Sign in with Google.
  * Sign out.
  * Convert `User` to `UserModel`.

#### c. Create `auth_provider.dart`

* Create a `ChangeNotifier` class to:

  * Expose the current user.
  * Manage sign-in and sign-out logic.

---

### Step 5: Create the Login Screen

* Build `login_screen.dart`:

  * Add a **Google Sign-In** button.
  * Use your custom `GoogleSignInButton` widget.
  * Show a loading indicator while signing in.

#### Optional Fix:

* If you use a custom Google logo, add this to fix painter issues:

```dart
import 'dart:math' as math;
```

---

### Step 6: Update `main.dart`

* Wrap the app with `ChangeNotifierProvider` for `AuthProvider`.
* Listen to authentication state:

  * If logged in, show `HomeScreen`.
  * If not, show `LoginScreen`.

---

### Step 7: Update the Home Page

* In `home_screen.dart`, display:

  * User name and profile photo.
  * A **Sign Out** button that calls `AuthProvider.signOut()`.

* Update `home.dart` to return `HomeScreen`.

---

### Step 8: Final Steps

* Create a `README.md` with:

  * Firebase setup instructions.
  * Required dependencies.
  * How to run the app.

---

### ✅ To Finish Setup

Do these final tasks:

1. Create and configure your Firebase project.
2. Download and place config files:

   * `google-services.json` (Android)
   * `GoogleService-Info.plist` (iOS)
3. Run:

```bash
flutter pub get
flutter run
```

4. In Google Cloud Console, set up the **OAuth consent screen**.
