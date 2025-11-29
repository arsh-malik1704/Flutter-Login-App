# Flutter User Login App

A modern and responsive Flutter application showcasing a standard user authentication flow, including custom theming, form validation, and screen navigation.

## ✨ Features

* **Custom Theming:** Utilizes a custom `ThemeData` defined in `main.dart` for a consistent look across text fields and buttons (using deep purple accents).
* **Client-Side Validation:** Implements form validation for the email (regex check) and password (minimum length) fields on the `LoginScreen`.
* **State Management:** Uses a `StatefulWidget` for the `LoginScreen` to manage form state, text field controllers, and password visibility toggling.
* **Screen Navigation:** Seamless transition from the `LoginScreen` to the `HomeScreen` upon successful validation.
* **Logout Functionality:** The `HomeScreen` includes a "LOG OUT" button that navigates back to the login screen and displays a logout confirmation `SnackBar`.
* **Responsive UI:** Uses `SingleChildScrollView` and `Center` to ensure the form remains accessible on different screen sizes and orientations.

## 🚀 Getting Started

These instructions will get you a copy of the project up and running on your local machine for development and testing purposes.

### Prerequisites

* **Flutter SDK:** Make sure you have the Flutter SDK installed and configured.
* **IDE:** An IDE like Visual Studio Code or Android Studio with the Flutter and Dart plugins.

### Installation

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/arsh-malik1704/Flutter-Login-App.git]
    cd flutter-user-login-app
    ```

2.  **Install dependencies:**
    ```bash
    flutter pub get
    ```

3.  **Run the app:**
    ```bash
    flutter run
    ```
    (Ensure you have an active emulator or a physical device connected.)

## 🛠️ Built With

* [Flutter](https://flutter.dev/) - UI Toolkit
* [Dart](https://dart.dev/) - Language

## ✍️ Author

* **[AREESHA MALIK]**
