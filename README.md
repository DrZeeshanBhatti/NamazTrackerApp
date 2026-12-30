# NamazTrackerApp

Developed by Dr. Zeeshan Bhatti

## Overview
`NamazTrackerApp` (package: `com.drzeeshan.namaztrackerapp`) is an Android Studio Java UI prototype/starter project for a daily Namaz (prayer) tracker interface.

## Learning Objectives
- Designing a prayer tracker screen layout in XML.
- Setting up an entry-point `AppCompatActivity` with Edge-to-Edge window insets.

## Technologies Used
- **Language:** Java (Java 11)
- **UI & Layouts:** XML, `ConstraintLayout`
- **AndroidX Libraries:** `appcompat`, `activity`, `constraintlayout`
- **Design:** Material Components (`com.google.android.material:material`)
- **Build System:** Gradle 8.13 (Kotlin DSL) with Android Gradle Plugin 8.11.2
- **Testing Dependencies:** JUnit 4, AndroidX JUnit, Espresso

## Project Features
- Single-activity UI prototype (`MainActivity.java` configures Edge-to-Edge display only; interactive persistence logic is not yet added).
- Layout `activity_main.xml` text elements: `Namaz Tracker`, `Fajar`, `Duhur`, `Asar`, `Maghrib`, `Isha`, `CheckAll`, `Reset`, `Save Information`.

## Project Structure
```text
NamazTrackerApp/
├── app/
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/drzeeshan/namaztrackerapp/MainActivity.java
│       └── res/layout/activity_main.xml
├── gradle/
│   ├── libs.versions.toml
│   └── wrapper/
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
├── gradlew
└── gradlew.bat
```

## Requirements
- **Android Studio:** Compatible with AGP 8.11.2 (exact version Not specified in project files)
- **JDK:** Java 11
- **Gradle:** 8.13 (configured via Gradle Wrapper)
- **Android SDK:** `minSdk 24`, `compileSdk 36`, `targetSdk 36`

## How to Run
1. Clone or download this repository.
2. Open **Android Studio** and select **Open**.
3. Choose the `NamazTrackerApp` folder.
4. Wait for Gradle Sync to finish and run on an emulator or device (API 24+).

## Educational Purpose
This project is an educational UI prototype for Android application development instruction.

## Author
Dr. Zeeshan Bhatti

GitHub:
https://github.com/DrZeeshanBhatti
