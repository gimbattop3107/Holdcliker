# Hold Clicker (Android)

A minimal Kotlin Android app for a user-triggered touch hold at a screen coordinate, with a small movable overlay panel.

## Safety/implementation limit
Each hold is limited to **60 seconds**. It is not an unlimited/looping auto-clicker. Press Stop to cancel a running gesture. Android accessibility permissions are required and must be enabled manually by the user.

## Build
1. Install Android Studio (current stable) and Android SDK Platform 35.
2. Open this folder (`holdclicker`) in Android Studio.
3. Allow Gradle sync.
4. Build > Build APK(s).
5. The debug APK is typically at `app/build/outputs/apk/debug/app-debug.apk`.

## Use
1. Install and open the app.
2. Tap Accessibility settings, find Hold Clicker and enable it.
3. Set X/Y coordinates and a duration from 1–60 seconds.
4. Save settings and tap Start, or grant overlay permission and use the floating panel.
5. Stop cancels the active gesture.

Coordinates are screen pixels. No network permission is declared.

## Автоматическая сборка APK через GitHub Actions

1. Создайте на GitHub новый репозиторий и загрузите содержимое этой папки (включая `.github/workflows/build-apk.yml`).
2. Откройте вкладку **Actions** репозитория.
3. Запустите workflow **Build HoldClicker APK** кнопкой **Run workflow** (или он запустится после push в `main`).
4. После завершения успешной сборки откройте запуск workflow и скачайте artifact **HoldClicker-debug-apk**.
5. Распакуйте artifact: внутри будет `app-debug.apk`. Перенесите файл на Android и установите его. Android может попросить разрешить установку из этого источника.
