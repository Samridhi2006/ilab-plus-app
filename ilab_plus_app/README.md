# iLab+ Eye Health App

A comprehensive medical eye health application built with Flutter, featuring AI-powered disease detection, voice-guided vision tests, and personalized health recommendations.

## Features

### 🎯 Core Features

1. **AI Disease Detection**
   - Camera-based eye scanning
   - Animated scanning UI with brackets
   - Real-time AI analysis simulation
   - Disease detection and health assessment

2. **Voice Vision Test**
   - Hands-free Snellen chart testing
   - Voice recognition for letter reading
   - Animated waveform feedback
   - Progress tracking

3. **AI Chatbot**
   - Interactive health assistant
   - Quick action suggestions
   - Eye health tips and advice
   - Nutrition and exercise recommendations

4. **My Reports**
   - Comprehensive health history
   - Score tracking and trends
   - Detailed test results
   - Export and share functionality

### 🎨 Design Features

- **Medical Blue Theme** (#0056D2) - Professional and trustworthy
- **Soft Light Blue** (#E3F2FD) - Calming background colors
- **Poppins & Roboto Fonts** - Accessibility-friendly typography
- **Large Rounded Buttons** - Easy interaction with high contrast
- **Smooth Animations** - Professional and engaging UI

## Project Structure

```
lib/
├── main.dart                          # App entry point
├── theme/
│   └── app_theme.dart                 # Custom theme configuration
├── screens/
│   ├── dashboard_screen.dart          # Home screen with feature grid
│   ├── disease_detection_screen.dart  # AI scanning interface
│   ├── vision_test_screen.dart        # Voice-guided vision test
│   ├── result_summary_screen.dart     # Health results and action plan
│   ├── chatbot_screen.dart            # AI health assistant
│   └── my_reports_screen.dart         # Health history
└── widgets/                           # Reusable widgets (if needed)
```

## Getting Started

### Prerequisites

- Flutter SDK (3.0+)
- Dart SDK (3.0+)
- Android Studio / VS Code
- An emulator or physical device

### Installation

1. **Navigate to the project directory:**
   ```bash
   cd ilab_plus_app
   ```

2. **Get dependencies:**
   ```bash
   flutter pub get
   ```

3. **Run the app:**
   ```bash
   flutter run
   ```

### Note on Fonts

The app uses Poppins and Roboto fonts. For a complete implementation:

1. Download font files from [Google Fonts](https://fonts.google.com/)
2. Create a `fonts` folder in the project root
3. Add the font files as specified in `pubspec.yaml`

Alternatively, the app will fall back to system default fonts if custom fonts are not available.

## Features Walkthrough

### Dashboard
- Greeting with user avatar
- Emergency button for quick access
- Auto-scrolling eye health tips banner
- 2x2 grid with all four main features

### AI Disease Detection
- Full-screen camera simulation
- Scanning bracket overlay with corners
- Animated scanning line
- Bottom sheet with instructions
- Results navigation

### Voice Vision Test
- Large, high-contrast letter display
- Animated letter pulsing
- Voice status indicator with waveform
- Progress tracking (5 letters)
- Skip functionality

### Result Summary
- Circular progress indicator (animated)
- AI analysis section with symptoms
- Action plan with:
  - Eye yoga exercises
  - Doctor consultation
  - Dietary recommendations
  - Eye break reminders
- Download and share options

### AI Chatbot
- Quick action chips
- Message bubbles
- Smart responses based on keywords
- Eye health tips library

### My Reports
- Health overview card
- Recent reports list
- Score badges with color coding
- Filter and search capabilities

## Technical Highlights

- **Material Design 3** (Material 3)
- **Custom animations** using AnimationController
- **Custom painters** for circular progress
- **Responsive layouts** with MediaQuery
- **State management** with StatefulWidget
- **Navigation** using Navigator 2.0

## Future Enhancements

- [ ] Real camera integration
- [ ] Actual ML model for disease detection
- [ ] Voice recognition implementation
- [ ] Firebase backend integration
- [ ] User authentication
- [ ] Cloud storage for reports
- [ ] Push notifications for reminders
- [ ] Multi-language support

## License

This is a demo project created for educational purposes.

## Contact

For questions or feedback about iLab+ Eye Health App, please reach out through the app's feedback feature.
