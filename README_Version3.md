# EmbodyOS Bridge - Android Mobile App

Complete Kotlin Android application for connecting DJI drones to the EmbodyOS web platform.

## Features

- ✅ DJI SDK Integration (v4.16.3)
- ✅ Real-time Telemetry (GPS, altitude, battery)
- ✅ Autonomous Task Execution
- ✅ Backend Integration
- ✅ Material Design UI
- ✅ MVVM Architecture

## Quick Start

1. Clone this repository
2. Open in Android Studio
3. Build and run on device

## Configuration

Edit `AppConfig.kt`:
- DJI API Key: `83465c385a0e17d26d05b590`
- Backend URL: `https://fwpzuykjysvwhxwoyguu.supabase.co/functions/v1/`

## Build APK

```bash
./gradlew assembleDebug
```

## Permissions

- INTERNET
- ACCESS_FINE_LOCATION
- CAMERA
- RECORD_AUDIO
- BLUETOOTH

## License

MIT