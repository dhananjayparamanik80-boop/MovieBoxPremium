.github/workflows/android.yml

name: Build Movie Box APK

on:
  workflow_dispatch:
  push:
    paths:
      - 'MovieBoxPremium-Android-Source.zip'
      - '.github/workflows/android.yml'

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Setup Android SDK
        uses: android-actions/setup-android@v3

      - name: Setup Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'

      - name: Extract source
        run: |
          unzip -q MovieBoxPremium-Android-Source.zip -d MovieBoxPremium

      - name: Build APK
        run: gradle -p MovieBoxPremium assembleDebug

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: MovieBoxPremium-APK
          path: MovieBoxPremium/app/build/outputs/apk/debug/app-debug.apk
          
