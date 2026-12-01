# DEPI - Assignment 16: Login & Welcome App

A modern, clean Flutter application developed as **Assignment 16** for the **Digital Egypt Pioneers Initiative (DEPI)**. 

This application provides a welcoming onboarding and authentication interface designed to help users easily access booking and service management features.

---

## 🚀 Features

- **Welcome & Onboarding UI**: Clear and welcoming presentation with a custom app logo and description.
- **Page Indicators**: Integrated `smooth_page_indicator` for visual pagination/onboarding support.
- **Action Buttons**: Styled login button with rounded borders and deep blue theme (`Color(0xFF0D47A1)`).
- **Account Creation Link**: Quick navigation prompt for new user registration.
- **Responsive Layout**: Built using Flutter Material Design components.

---

## 📱 Tech Stack & Packages

- **Framework**: [Flutter](https://flutter.dev/) (Dart)
- **State Management / Widgets**: Stateless widgets with responsive layout (`Column`, `Row`, `Expanded`, `Padding`)
- **Packages**:
  - `smooth_page_indicator: ^1.2.0+3` — For animated page indicator dots.
  - `cupertino_icons: ^1.0.6` — iOS styled icons.

---

## 📁 Project Structure

```text
login/
├── assets/
│   └── images/
│       └── logo.png         # Application logo
├── lib/
│   └── main.dart            # Main application entry point & Login screen UI
├── android/                 # Android platform files
├── ios/                     # iOS platform files
├── pubspec.yaml             # Dependencies and asset configuration
└── README.md                # Project documentation
```

---

## 🏁 Getting Started

### Prerequisites
- Make sure you have [Flutter SDK](https://docs.flutter.dev/get-started/install) installed on your machine.
- An emulator or physical device (Android/iOS) or desktop environment (macOS/Windows/Linux).

### Installation & Running

1. Clone or open the repository in your IDE (e.g., Android Studio / VS Code).
2. Fetch dependencies:
   ```bash
   flutter pub get
   ```
3. Run the application:
   ```bash
   flutter run
   ```

---

## 💡 DEPI Information
- **Course / Initiative**: Digital Egypt Pioneers Initiative (DEPI)
- **Assignment**: #16
