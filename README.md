# MineralSmart
Offline study app. Package in.mineralsmart.app.

## Open and run
Android Studio (Ladybug or newer), JDK 17, SDK 35. File > Open this folder, let Gradle sync (internet needed once), then Run.

## Debug APK
`./gradlew assembleDebug` (Windows: `gradlew.bat assembleDebug`)
Output: app/build/outputs/apk/debug/app-debug.apk

## Signed release APK
Build > Generate Signed App Bundle / APK > APK > create a keystore > release. Back up the keystore.

## Editing
Content: app/src/main/assets (fields separated by |, lesson points by ~). Author details: Data.kt.

## Status
Not compiled by the author of this package. Verify content before teaching.
