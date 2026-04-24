# Flutter SharedPreferences App

A simple Flutter application that demonstrates how to store, retrieve, and delete local data using the `shared_preferences` package.

##  Features

* Save data locally using SharedPreferences
* Retrieve saved data
* Delete stored data
* Simple and clean UI
* Persistent storage across app restarts

## Tech Stack

* Flutter
* Dart
* SharedPreferences package

##  Dependencies

Add this in your `pubspec.yaml`:

```yaml
shared_preferences: ^2.2.2
```

### Prerequisites

* Flutter SDK installed
* Android Studio / VS Code
* Emulator or physical device


## How It Works

* Uses `SharedPreferences` to store simple key-value data locally.
* `setString()` saves data entered by the user.
* `getString()` retrieves stored data.
* `remove()` deletes stored data.
* `setState()` updates UI dynamically.

## Future Improvements

* Store multiple key-value pairs
* Add login persistence feature
* Upgrade to secure storage for sensitive data
* Improve UI with animations
* Add form validation

##  Author

**Mahek Prajapati**
