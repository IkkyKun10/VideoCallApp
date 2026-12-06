<div align="center">

# 📹 MyStreamSDK — Android Video Call App

**A modern, lightweight Android video calling application built with Jetpack Compose, Material 3, Hilt, and the Stream Video Android SDK.**

[![Kotlin](https://img.shields.io/badge/Kotlin-2.0.0-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-2024.12.01-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white)](https://developer.android.com/jetpack/compose)
[![Stream Video SDK](https://img.shields.io/badge/Stream%20Video%20SDK-0.5.8-005FFF?style=for-the-badge&logo=getstream&logoColor=white)](https://getstream.io/video/sdk/android/)
[![Hilt](https://img.shields.io/badge/Dagger%20Hilt-2.51.1-26A69A?style=for-the-badge&logo=android&logoColor=white)](https://dagger.dev/hilt/)
[![Min SDK](https://img.shields.io/badge/Min%20SDK-26%20(Android%208.0)-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com/about/versions/oreo)
[![Target SDK](https://img.shields.io/badge/Target%20SDK-34-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com/about/versions/14)

</div>

---

## ✨ UI Showcase

> Illustration generated directly from the project's Compose UI components (`ConnectScreen.kt`, `VideoCallScreen.kt`, `Theme.kt`, and Stream `VideoTheme`).

<p align="center">
  <img src="docs/images/app_ui_showcase.png" alt="MyStreamSDK UI Showcase — ConnectScreen & VideoCallScreen" width="100%" />
</p>

1. **Connect Screen (`ConnectScreen`)** — A clean Material 3 entry screen where users enter a display name, validated via `ConnectViewModel`, before initializing a Stream Video guest session.
2. **Video Call Screen (`VideoCallScreen`)** — Powered by Stream's `CallContent` & `VideoTheme`, featuring automatic room creation/joining (`main-room`), runtime permission prompts, Picture-in-Picture (PiP) local preview, and interactive call controls (mic, camera, flip camera, and leave call).

---

## 🚀 Features

- **Instant Guest Video Calling** — Join or create the `main-room` call seamlessly using a display name with `UserType.Guest`.
- **Stream Video Compose UI** — Pre-built, customizable video feeds, audio/video toggles, camera switching, and call teardown via `CallContent`.
- **Smart Runtime Permissions** — Handles `CAMERA`, `RECORD_AUDIO`, plus Android 12+ `BLUETOOTH_CONNECT` and Android 13+ `POST_NOTIFICATIONS` through `rememberCallPermissionsState`.
- **Type-Safe Navigation** — Uses Jetpack Navigation Compose (`2.8.5`) with `@Serializable` routes (`ConnectRoute` & `VideoCallRoute`) and automatic back-stack clearing.
- **Material 3 & Dynamic Color** — Adapts to Android 12+ system dynamic colors with custom `Purple40` / `Purple80` fallback color schemes.
- **MVI-Style State Management** — Clean separation of UI (`Screen`), events (`Action`), immutable UI state (`State`), and business logic (`ViewModel`).

---

## 🛠️ Tech Stack

| Category | Technology / Library | Version |
| :--- | :--- | :--- |
| **Language** | Kotlin | `2.0.0` |
| **UI Toolkit** | Jetpack Compose (BOM) & Material 3 | `2024.12.01` |
| **Video SDK** | Stream Video Android Core & Compose UI | `0.5.8` |
| **Dependency Injection** | Dagger Hilt & Hilt Navigation Compose | `2.51.1` / `1.2.0` |
| **Navigation** | Navigation Compose (Type-Safe) | `2.8.5` |
| **Serialization** | Kotlinx Serialization JSON | `1.7.3` |
| **Annotation Processing** | KSP (Kotlin Symbol Processing) | `2.0.0-1.0.24` |
| **Build System** | Android Gradle Plugin (AGP) | `8.7.3` |

---

## 🏗️ Architecture & Flow

The app follows an **MVI-inspired unidirectional data flow** per feature (`connect` and `video`), wired together with **Hilt** and **Type-Safe Navigation Compose**:

```mermaid
flowchart LR
    A["ConnectScreen<br/>(Material 3)"] -->|"ConnectAction.OnConnectClick"| B["ConnectViewModel"]
    B -->|"Validate & initStreamVideo(name)"| C["MyApp<br/>(StreamVideoBuilder)"]
    B -->|"state.isConnected = true"| D{"NavHost<br/>MainActivity"}
    D -->|"Navigate to VideoCallRoute"| E["VideoCallScreen<br/>(Stream VideoTheme)"]
    E -->|"VideoCallAction.JoinCall"| F["VideoViewModel"]
    F -->|"queryCalls() & call.join()"| G["Stream Video Room<br/>('default', 'main-room')"]
    E -->|"VideoCallAction.Leave"| F
    F -->|"CallState.ENDED"| D
```

---

## 📂 Project Structure

```text
app/src/main/java/com/riezki/mystreamsdk/
├── MyApp.kt                        # Hilt Application & StreamVideoBuilder setup
├── MainActivity.kt                 # Edge-to-edge Scaffold & type-safe NavHost
├── di/
│   └── AppModule.kt                # Hilt @Singleton provider for StreamVideo client
├── connect/
│   ├── ConnectScreen.kt            # Name input & Connect button UI
│   ├── ConnectViewModel.kt         # Input validation & Stream client initialization
│   ├── ConnectState.kt             # UI state (name, isConnected, errorMessage)
│   └── ConnectAction.kt            # User intents (OnNameChanged, OnConnectClick)
├── video/
│   ├── VideoCallScreen.kt          # Joining indicator, permissions, & CallContent
│   ├── VideoViewModel.kt           # Room query, joinCall(), and leave handling
│   ├── VideoCallState.kt           # Call object, CallState (JOINING/ACTIVE/ENDED), error
│   └── VideoCallAction.kt          # User intents (JoinCall, Leave)
└── ui/theme/
    ├── Color.kt                    # Material 3 Purple/Pink palette
    ├── Theme.kt                    # Dynamic color & light/dark theme setup
    └── Type.kt                     # Typography definitions
```

---

## ⚙️ Getting Started

### Prerequisites

- **Android Studio** Ladybug (or newer) with Kotlin `2.0.0` support
- **JDK 11**
- **Android Device or Emulator** running Android 8.0 (API `26`) or higher *(physical devices recommended for camera & microphone testing)*

### Installation & Running

1. **Clone the repository**
   ```bash
   git clone https://github.com/IkkyKun10/VideoCallApp.git
   cd VideoCallApp
   ```

2. **Configure your Stream Video API Key**
   Open `app/src/main/java/com/riezki/mystreamsdk/MyApp.kt` and replace the `apiKey` in `StreamVideoBuilder` with your own key from the [Stream Dashboard](https://getstream.io/dashboard/):
   ```kotlin
   client = StreamVideoBuilder(
       context = this,
       apiKey = "YOUR_STREAM_API_KEY",
       user = User(
           id = name,
           name = name,
           type = UserType.Guest
       )
   ).build()
   ```
   > [!NOTE]
   > This project uses `UserType.Guest` for quick demo onboarding without a backend token server. For production apps, switch to authenticated JWT user tokens.

3. **Build & Run**
   - Open the project in Android Studio, sync Gradle, and press **Run** (`Shift + F10`), or build via terminal:
   ```bash
   ./gradlew assembleDebug
   ```

---

## 👤 Author

**Riezky Maisyar**
- GitHub: [@IkkyKun10](https://github.com/IkkyKun10)

---

<div align="center">
  <sub>Built with ❤️ using Jetpack Compose & Stream Video SDK</sub>
</div>
