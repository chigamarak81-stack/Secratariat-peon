
name: Build Meghalaya Exam Prep APK

on:
  workflow_dispatch:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Extract Android project
        run: |
          unzip MeghalayaExamPrep_GitHubBuild.zip -d extracted

      - name: Install Gradle
        run: |
          wget https://services.gradle.org/distributions/gradle-8.9-bin.zip
          unzip gradle-8.9-bin.zip
          
      - name: Build APK
        run: |
          cd extracted/MeghalayaExamPrep
          ../../gradle-8.9/bin/gradle assembleDebug

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: MeghalayaExamPrep-APK
          path: extracted/MeghalayaExamPrep/app/build/outputs/apk/debug/app-debug.apk
