# WINE AI Android

Flutter mobile client for the existing WINE AI backend.

## Build
Install Flutter stable, then:

```bash
cd mobile
flutter pub get
flutter run
flutter build apk --release
```

The production API is configured in `lib/main.dart` as `https://wine-ai-1.vercel.app`.

A release APK is also built by the GitHub Actions workflow `.github/workflows/build-wine-ai-android.yml`.

## بناء APK

- افتح تبويب Actions في GitHub.
- شغّل سير عمل `Build WINE AI Android APK` عبر Run workflow.
- بعد نجاح البناء، نزّل Artifact باسم `wine-ai-android-apk`.
- لا تضع مفاتيح API أو كلمات مرور داخل تطبيق Android؛ تتم معالجة الأسرار على الخادم.
