name: Build PDF Studio (Android, Windows, Linux)

on:
  push:
    branches: [ "main", "master" ]
  pull_request:
    branches: [ "main", "master" ]
  workflow_dispatch:

jobs:
  build-android:
    name: Build Android APK
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "17"

      - name: Set up Python 3.11 (for Chaquopy)
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"

      - name: Sync Python engine to Android source set
        run: |
          mkdir -p composeApp/src/androidMain/python
          cp python_core/pdf_engine.py composeApp/src/androidMain/python/pdf_engine.py

      - name: Set up Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: "8.9"

      - name: Build Debug APK
        run: gradle :composeApp:assembleDebug --no-daemon

      - name: Upload Android APK
        uses: actions/upload-artifact@v4
        with:
          name: PDF-Studio-Android-APK
          path: composeApp/build/outputs/apk/debug/*.apk

  build-linux:
    name: Build Linux Distributable
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "17"

      - name: Set up Python 3.11
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"

      - name: Set up Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: "8.9"

      - name: Build Linux App Distributable
        run: gradle :composeApp:createDistributable --no-daemon

      - name: Bundle Python core with Linux app
        run: |
          cp -r python_core composeApp/build/compose/binaries/main/app/PDFStudio/

      - name: Upload Linux Artifact
        uses: actions/upload-artifact@v4
        with:
          name: PDF-Studio-Linux
          path: composeApp/build/compose/binaries/main/app/PDFStudio

  build-windows:
    name: Build Windows Distributable
    runs-on: windows-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "17"

      - name: Set up Python 3.11
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"

      - name: Set up Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: "8.9"

      - name: Build Windows App Distributable
        run: gradle :composeApp:createDistributable --no-daemon

      - name: Bundle Python core with Windows app
        shell: pwsh
        run: |
          Copy-Item -Recurse -Force python_core composeApp/build/compose/binaries/main/app/PDFStudio/

      - name: Upload Windows Artifact
        uses: actions/upload-artifact@v4
        with:
          name: PDF-Studio-Windows
          path: composeApp/build/compose/binaries/main/app/PDFStudio
