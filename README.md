# RAW CAM 8K PRO — Android Cinema Camera Application

## Features Implemented
- **True Hardware Capability Detection (`HardwareCapabilityDetector.kt`)**: Inspects `CameraCharacteristics`, `SCALER_STREAM_CONFIGURATION_MAP`, `MediaCodecList`, `REQUEST_AVAILABLE_CAPABILITIES_RAW`, and `DynamicRangeProfiles` (10-bit HLG/HDR10). Never fakes or upscales 4K, 6K, or 8K.
- **Resolutions & Frame Rates**: Dynamically unlocks 1K, 2K, 4K UHD, 6K, 8K UHD and 24, 25, 30, 48, 50, 60, 120, 240 FPS based on actual sensor & encoder support.
- **Professional Video Formats**: 8-bit Rec.709, 10-bit HDR (HLG/HDR10), LOG gamma preview + recording, and RAW DNG sequence capture (`ImageFormat.RAW_SENSOR` + `DngCreator`) when supported by hardware.
- **OpenGL ES 2.0 Real-Time Preview (`CinemaGLRenderer.kt`)**: GLSL Sobel Focus Peaking and flat LOG preview tone-curve.
- **Manual Cinema Controls**: ISO, Shutter Speed, Manual/Auto Focus + Tap-to-Focus, White Balance, EV, Zoom, OIS/EIS Stabilization, Torch, Grid Overlays (3x3, Crosshair, 2.39:1), Orientation Lock, Pause/Resume.
- **Audio & Telemetry**: Live dBFS audio meter, external USB/3.5mm/BT mic routing, Battery %, Available Storage, and Android `PowerManager` thermal monitoring.
- **Storage & Gallery**: Saves to `Movies/RAW CAM 8K PRO/` with Play, Rename, Share, Delete, and real metadata inspection (`MediaMetadataRetriever`).

## Building the APK in Android Studio
1. Extract `RAW_CAM_8K_PRO_Android_Studio_Project.zip`.
2. Open **Android Studio** -> **Open** -> select the `RAW_CAM_8K_PRO` folder.
3. Let Gradle sync (requires Android SDK 35 / Build Tools 35).
4. To build a debug APK: **Build > Build Bundle(s) / APK(s) > Build APK(s)** (output: `app/build/outputs/apk/debug/app-debug.apk`).
5. Or via CLI: `./gradlew assembleDebug` (or `./gradlew assembleRelease` with your signing keystore).
6. Install on a connected device via ADB: `adb install -r app/build/outputs/apk/debug/app-debug.apk`.
