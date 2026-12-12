# Dawri (دوري) — Smart Queue Management App

> A cross-platform mobile app that lets people book their place in line and follow it in real time at clinics, restaurants, banks, cafés, and events, with built-in priority for the elderly and people with special needs.

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-green)

Graduation project, Bachelor of Software Engineering, University of Hafr Al-Batin (2025).

## The Problem

Waiting in physical queues wastes time, makes crowds hard to manage, and is especially difficult for elderly people and people with special needs. Dawri moves the queue to the phone: users book remotely, see accurate wait estimates, and get notified when their turn is near. Aligned with Saudi Vision 2030's digital transformation goals.

## Demo

[▶️ Watch the live demo](https://drive.google.com/file/d/1M1HkChIGRLkLATgeTXBzpBWctz1Luyvp/view?usp=drivesdk)

## Screenshots

| Home | Reservations | Notifications |
|------|--------------|---------------|
| <img src="images/PHOTO-2025-05-05-21-59-08.jpeg" width="200"> | <img src="images/PHOTO-2025-05-05-22-05-21.jpeg" width="200"> | <img src="images/PHOTO-2025-05-05-21-58-47.jpeg" width="200"> |

| Rating |
|--------|
| <img src="images/PHOTO-2025-05-05-21-47-58.jpeg" width="200"> |

## Features

- **Priority for special cases:** equitable access for the elderly and people with special needs.
- **Accurate wait-time estimates:** real-time data to help users plan and reduce cancellations.
- **Real-time queue notifications:** live updates on queue progress and position.
- **Service quality feedback:** users rate their experience, and average ratings help evaluate service.
- **Three roles:** regular users, business owners (manage queues, add/edit locations, send notifications), and a system administrator.

## Tech Stack

| Layer | Technology |
|-------|------------|
| Mobile framework | Flutter (Dart) |
| Backend & real-time sync | Firebase |
| Authentication | Firebase Authentication |
| Tooling | Android Studio / VS Code, Git & GitHub |

## Project Structure

```
lib/
├── admin/      # Screens and logic for the system administrator
├── owner/      # Business owner screens: manage queues, locations, notifications
├── services/   # Shared services (Auth, Firebase)
├── main.dart   # App entry point
└── ...         # User-facing pages: Home, Login/Signup, Onboarding,
                # Reservations, Notifications, Rating & Feedback, Settings
```

Key files:

- `Home.dart`: main user navigation
- `ReservPage.dart` / `UpdatePage.dart` / `CReservPage.dart`: book, update, and confirm a queue spot
- `My_reservation_page.dart`: the user's current reservation
- `Notifications_page.dart`: queue notifications
- `RatePage.dart` / `FeedBackPage.dart` / `DetailsReview.dart`: ratings, feedback, and average rating calculation
- `firebase_options.dart`: Firebase configuration

## Getting Started

### Prerequisites

- [Flutter SDK](https://docs.flutter.dev/get-started/install)
- Dart
- Android Studio or VS Code
- A Firebase project (free tier is enough)

### Installation

```bash
git clone https://github.com/Nouraaltayyar/Dawri_App.git
cd Dawri_App
flutter pub get
```

### Firebase Setup

The app needs a Firebase project to run:

1. Create a project in the [Firebase Console](https://console.firebase.google.com/).
2. Enable **Authentication** (Email/Password) and the database used by the app.
3. Connect the app to your project:

```bash
dart pub global activate flutterfire_cli
flutterfire configure
```

This regenerates `lib/firebase_options.dart` for your own project.

### Run

```bash
flutter run
```

## How to Use

1. Launch the app and sign in or create an account.
2. Browse available queues for nearby places.
3. Book your place in line with a single tap.
4. Follow your position through real-time notifications.
5. Use the special-case option if applicable.
6. After service, submit a rating and feedback.

## What I Built

- Designed and developed the Flutter app and its Firebase integration.
- Implemented real-time queue synchronization and notification workflows.
- Built priority handling for the elderly and people with special needs.
- Built the rating system with average-rating calculation.

## Future Improvements

- Estimated wait time based on historical service data
- Arabic / English language switching
- Push notifications via Firebase Cloud Messaging

## License

Distributed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Contact

**Norah Saleh Altayar** · Naaltayyar@outlook.com