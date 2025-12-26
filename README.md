# Custom Video Player (Flutter)

A **custom Flutter video player** with a unique design and rich features, built on top of the official `video_player` plugin.  
This project focuses on **custom controls**, smooth playback, and Android support.

[Here's the Complete Guide to Develop a Video Player with Custom Controls in Flutter.](https://www.sevensquaretech.com/flutter-video-plater-custom-controls-code-github/)

---

## 📦 Package Information

- **Name:** custom_video_player
- **Version:** 1.0.9
- **Platform:** Android
- **SDK:** Flutter (Dart >= 2.18.6 < 4.0.0)

---

## ✨ Features

- 🎬 Video playback using `video_player`
- 🎛️ Fully customizable controls (play, pause, seek, fullscreen)
- 📁 Local video support via `image_picker`
- 🔐 Runtime permission handling
- 📱 Device-specific behavior using device info
- 🎨 Custom UI with Font Awesome icons

---

## 📁 Project Structure (Suggested)

```
lib/
 ├── widgets/
 │   ├── video_controls.dart
 │   ├── video_progress_bar.dart
 ├── screens/
 │   └── video_player_screen.dart
 └── main.dart

assets/
 └── videos/
```

---

## 🚀 Getting Started

### 1️⃣ Add Dependency

```yaml
dependencies:
  custom_video_player:
    path: ../custom_video_player
```

---

### 2️⃣ Assets Configuration

```yaml
flutter:
  assets:
    - assets/videos/
```

---

### 3️⃣ Basic Usage

```dart
VideoPlayerController controller =
    VideoPlayerController.asset('assets/videos/sample.mp4');

await controller.initialize();
controller.play();
```

---

## 🔑 Permissions (Android)

Ensure the following permissions are added to your **AndroidManifest.xml**:

```xml
<uses-permission android:name="android.permission.READ_MEDIA_VIDEO"/>
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"/>
```

---

## 📚 Dependencies Used

| Package              | Purpose             |
| -------------------- | ------------------- |
| video_player         | Core video playback |
| font_awesome_flutter | Custom icons        |
| image_picker         | Select videos       |
| permission_handler   | Runtime permissions |
| device_info_plus     | Device information  |
| cupertino_icons      | iOS style icons     |

---

## 🧪 Testing

```bash
flutter test
```

---

## 🛠️ Development Notes

- Designed for **Android-first**
- Can be extended for:
  - Playback speed control
  - Subtitles
  - Picture-in-Picture (PiP)
  - Gesture-based controls

---

Happy Coding! 🚀
