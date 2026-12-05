
name: Build HelloTalk APK

on:
  workflow_dispatch:

jobs:
  build:
    name: Build Android APK
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Java 17
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Set up Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'

      - name: Extract Android project
        run: |
          mkdir extracted
          unzip -q HelloTalkDownload-AndroidStudio-Project-Fixed.zip -d extracted

      - name: Check project folder
        run: |
          find extracted -name gradlew -o -name settings.gradle -o -name settings.gradle.kts

      - name: Build APK
        run: |
          cd extracted/HelloTalkDownload
          gradle assembleDebug

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: HelloTalkDownload-APK
          path: extracted/HelloTalkDownload/app/build/outputs/apk/debug/app-debug.apk
