### Setting Up Flutter for Android Development

For a comprehensive guide, visit [Flutter's official documentation](https://docs.flutter.dev/get-started/install/windows/mobile).

#### 1. **Download and Install Flutter SDK**
   - Download the Flutter SDK (Windows):  
     [flutter_windows_3.27.1-stable.zip](https://docs.flutter.dev/get-started/install/windows/mobile).  
   - Extract the SDK to any directory (e.g., `C:\flutter`).
   - Add the Flutter SDK directory (`C:\flutter\bin`) to the system's PATH environment variable.

#### 2. **Install Android Studio**
   - Download Android Studio:  
     [Android Studio](https://developer.android.com/).  
   - Launch Android Studio and install the following components:
     - Android SDK Platform: **API 35.0.1**.
     - Android SDK Command-line Tools.
     - Android SDK Build-Tools.
     - Android SDK Platform-Tools.
     - Android Emulator.

#### 3. **Verify Flutter Setup**
   - Open a terminal and run:
     - `flutter doctor` to check for any missing dependencies.
     - `flutter doctor --android-licenses` to agree to Android software licenses.
   - Run `flutter doctor` again to confirm the setup is complete. You should see all checks marked as green.
![image](https://github.com/user-attachments/assets/1fdd4259-5930-4b74-b1a9-965eb485ebac)
#### 4. **Create a Flutter Project**
   - Run the following command to create a new Flutter project:
     ```bash
     flutter create --org com.yourwebsite project_name
     ```
     - Replace `com.yourwebsite` with your organization’s domain.
     - Replace `project_name` with your desired project name.
     - Use only alphanumeric characters and underscores (`_`) for the project name.

#### 5. **Set Up Your Code Editor**
   - Open the project in your preferred editor, such as:
     - **VS Code**: Lightweight and fast.
     - **IntelliJ IDEA**: Great for advanced features.
   - Install the following extensions:
     - **Flutter**: Adds Flutter support.
     - **Awesome Flutter Snippets**: Provides pre-written code snippets.
     - **Pubspec Assist**: Makes managing dependencies easier.
     - **Dart Data Class Generator**: Automates Dart model generation.
     - **Image Preview**: Displays images directly in the editor.

#### 6. **Run Your Project**
   - Connect a physical device or launch an Android emulator using Android Studio.
   - Use the following command to run your project:
     ```bash
     flutter run
     ```
   - Alternatively, use the editor’s "Run" button or the F5 key for debugging.

By following these steps, you'll have Flutter set up and ready for Android development.