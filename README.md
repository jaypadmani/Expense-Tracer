<div align="center">

# Expense Tracer

**A Flutter app to record income and expenses and see your balance at a glance.**

![Framework](https://img.shields.io/badge/Framework-Flutter-02569B?logo=flutter&logoColor=white)
![Language](https://img.shields.io/badge/Language-Dart-0175C2?logo=dart&logoColor=white)
![Auth](https://img.shields.io/badge/Auth-Firebase-FFCA28?logo=firebase&logoColor=black)
![Storage](https://img.shields.io/badge/Storage-Hive-orange)

</div>

## About

Expense Tracer keeps a simple record of money coming in and going out. You sign in with email, add transactions, and the home screen shows your total balance and recent entries. Transactions are stored on the device.

## Features

- **Accounts:** sign up, sign in and password reset by email with Firebase Authentication
- **Transactions:** add an amount, note, type (income or expense) and date
- **Balance:** total balance with your recent transactions below it
- **Delete:** long-press a transaction to remove it
- **Local storage:** transactions saved on the device with Hive
- **Settings:** change your display name or log out
- **Animated splash screen** made with Lottie

## Tech stack

| Area | Used |
|---|---|
| App | Flutter, Dart |
| Authentication | Firebase Authentication |
| Local storage | Hive, SharedPreferences |
| Animation | Lottie, animated_splash_screen |

## Getting started

**You need:** a Flutter SDK that matches the version range in `pubspec.yaml`, and a device, emulator or browser to run on.

```bash
git clone https://github.com/jaypadmani/Expense-Tracer.git
cd Expense-Tracer
flutter pub get
flutter run
```

To use your own Firebase project, turn on email and password sign-in and replace `android/app/google-services.json`.

## Project structure

```text
lib/
├── controllers/          Hive and SharedPreferences helper
├── model/                Transaction model
├── resusable_widgets/    Shared fields, buttons and dialogs
├── screens/              Sign-in, sign-up, home, add transaction, settings
├── utils/                Colours
└── main.dart
```

## Contributing

Ideas, bug reports and pull requests are welcome.

## Author

**Jay Padmani** · [GitHub](https://github.com/jaypadmani)
