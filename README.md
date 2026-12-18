# 🔤 KMP OCR Translator

A **Kotlin Multiplatform** app that reads text from a photo and translates it, fully on-device with **Google ML Kit**.

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white)
![ML Kit](https://img.shields.io/badge/ML%20Kit-4285F4?style=flat-square&logo=google&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)

## ✨ How it works

```
Pick a photo ─► ML Kit text recognition (Chinese) ─► ML Kit Translate (Chinese → English) ─► show both texts
```

- Photo picker with `PickVisualMedia` (no storage permission needed)
- `OcrTranslator` interface with an Android implementation (`AndroidOcrTranslator`)
- Translation model downloads once, then works offline
- Compose UI in `ui/AppRead.kt`

## 📁 Project structure

```
composeApp/src/androidMain/.../util/AndroidOcrTranslator.kt   # OCR + translation
composeApp/src/androidMain/.../ui/AppRead.kt                  # Compose screen
shared/                                                       # shared KMP code
iosApp/                                                       # iOS entry point
```

## 🚀 Run it

```bash
./gradlew :composeApp:assembleDebug    # Android
```

Open `iosApp/` in Xcode to run the iOS target.

## 🔜 Ideas

- Choose source and target languages in the UI
- Add the iOS implementation with Apple Vision
