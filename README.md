# Kreeda-Ankana

A bold sporty Android app for village sports ground booking and match organization, built with Kotlin, Jetpack Compose, MVVM, Room, Firestore, Navigation Compose, Material 3, Coroutines, Repository Pattern, and StateFlow.

## Tech Stack

- Kotlin 2.2.21
- Android Gradle Plugin 9.0.0
- Compile SDK 36, Target SDK 36, Minimum SDK 24
- Jetpack Compose BOM 2026.04.01
- Material 3
- Navigation Compose
- Room 2.8.4
- Firebase Firestore with Firebase BoM 34.6.0
- Kotlin Coroutines and StateFlow

## Project Structure

```text
com.kreedaankana
├── data
│   ├── local
│   │   ├── dao
│   │   └── entity
│   ├── remote
│   └── repository
├── model
├── navigation
├── ui
│   ├── components
│   ├── screens
│   └── theme
├── utils
└── viewmodel
```

## Features

- Animated splash screen
- Home dashboard with sporty cards
- Bottom navigation
- Ground calendar with green available slots and red booked slots
- Double-booking prevention through a unique Room index on date and time slot
- Book slot form for team, sport, date, and time slot
- Firestore realtime challenge board with post and reply support
- Offline Score Wall using Room
- Team profile screen
- Dummy Room data for first run

## Android Studio Setup

1. Extract `Kreeda-Ankana.zip`.
2. Open the extracted folder in Android Studio.
3. Let Gradle sync finish.
4. Run the app on an emulator or Android device with API 24 or newer.

## Firebase Setup

1. Open [Firebase Console](https://console.firebase.google.com/).
2. Create a project named `Kreeda-Ankana`.
3. Add an Android app with package name:

```text
com.kreedaankana
```

4. Download `google-services.json`.
5. Place it at:

```text
app/google-services.json
```

6. Open `app/build.gradle.kts` and uncomment:

```kotlin
alias(libs.plugins.google.services)
```

7. Enable Firestore Database in Firebase Console.
8. Add the Firestore rules from `firestore.rules`.

The app initializes Firestore lazily, so the Room-based screens can be inspected before Firebase is connected.

## Firestore Collection

Collection name:

```text
challenges
```

Document fields:

```text
teamName: string
sportType: string
matchDate: string
description: string
replies: array<string>
createdAt: number
```

## Room Database

Database file:

```text
kreeda_ankana.db
```

Tables:

- `bookings`
- `scores`

The `bookings` table has a unique index on `date` and `timeSlot` to prevent double booking.

## Screenshots Placeholder

Add screenshots for your project report here:

- Splash Screen
- Home Dashboard
- Ground Calendar
- Book Slot
- Challenge Board
- Score Wall
- Profile

## Notes

- Date entry is plain text in `YYYY-MM-DD` format to keep the sample project dependency-light.
- Dummy bookings and scores are inserted on first launch.
- Challenge Board requires a valid Firebase project to show realtime data.
