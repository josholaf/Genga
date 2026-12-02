<div align="center">

<img src="assets/images/app_logo.png" alt="Genga app icon" width="104" />

# Genga

### Personal finance, made practical.

Track everyday spending, mobile money fees, and shared budgets — all from one place.

<p>
  <a href="https://github.com/josholaf/Genga"><img src="https://img.shields.io/badge/platform-Android%20%7C%20iOS-3DDC84?logo=android&logoColor=white" alt="Android and iOS" /></a>
  <a href="https://flutter.dev"><img src="https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter&logoColor=white" alt="Flutter" /></a>
  <a href="https://dart.dev"><img src="https://img.shields.io/badge/Dart-3.x-0175C2?logo=dart&logoColor=white" alt="Dart" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-blue.svg" alt="Apache 2.0 license" /></a>
</p>

</div>

<p align="center">
  <img src="docs/screenshots/home.png" width="23%" alt="Genga home screen" />
  <img src="docs/screenshots/add-transaction.png" width="23%" alt="Add a transaction" />
  <img src="docs/screenshots/analytics.png" width="23%" alt="Spending analytics" />
  <img src="docs/screenshots/settings.png" width="23%" alt="App settings" />
</p>

## Overview

Genga is a mobile-first personal finance tracker designed around the way people manage money day to day. Keep track of cash, bank accounts, and mobile money wallets; record income and expenses; understand mobile money charges; and organise shared finances with separate spaces.

The app is local-first: personal financial records are stored on the device using SQLite. Optional shared spaces can connect to the app's cloud backend for collaboration.

## Features

### Wallet and account management
- Keep multiple mobile money and bank accounts in one wallet.
- View balances, monthly spending, and recent activity.
- Hide balances when you need privacy.
- Reconcile an account by adjusting its balance.

### Fast transaction entry
- Record expenses, income, and transfers.
- Use the calculator-style amount keypad and category shortcuts.
- Add notes, choose an account, and configure recurring transactions.
- Preview the resulting account balance before saving.
- Review, edit, or delete transaction details.

### Mobile money support
- Include applicable mobile money transaction fees in spending records.
- View the fee alongside the original transaction.
- Use USSD shortcuts to check supported wallet and bank balances.
- Configure SMS-based transaction capture where supported by the device and automation setup.

### Reports and export
- Review weekly, monthly, and yearly activity.
- Compare income, expenses, net totals, and fees.
- Explore spending by category.
- Export transaction records as CSV.

### Spaces and shared finances
- Separate personal, household, trip, or other budgets into spaces.
- Switch between spaces without mixing their records.
- Invite collaborators to supported shared spaces using a link or QR code.

### Everyday tools
- Schedule recurring transactions and reminders.
- Customise the default categories.
- Add a home-screen widget for balance and recent activity.
- Pay contacts using supported device integrations.

## Screenshots

<p align="center">
  <img src="docs/screenshots/accounts.png" width="28%" alt="Wallet accounts" />
  <img src="docs/screenshots/momo-fee.png" width="28%" alt="Mobile money fee prompt" />
  <img src="docs/screenshots/transaction-detail.png" width="28%" alt="Transaction details" />
</p>

<p align="center">
  <img src="docs/screenshots/auto-capture.png" width="28%" alt="Automatic transaction capture setup" />
  <img src="docs/screenshots/about.png" width="28%" alt="About Genga" />
</p>

## Technology

| Layer | Technology |
| --- | --- |
| Language | **Dart** |
| Mobile framework | **Flutter** |
| State management | Riverpod |
| Navigation | go_router |
| Local database | SQLite with Drift |
| Preferences | shared_preferences |
| Notifications | flutter_local_notifications |
| Home-screen widgets | home_widget |
| QR codes | qr_flutter |
| Deep links and sharing | app_links, share_plus |
| Backend for shared spaces | Firebase Authentication and Cloud Firestore |
| Build and dependency tooling | Flutter SDK, Dart Pub, build_runner |

## Architecture

The codebase is organised by application layer and feature:

```text
lib/
├── app/          # Application shell, theme, and routing
├── core/         # Database, models, providers, and shared services
├── features/     # Home, transactions, analytics, pay, settings, onboarding
└── shared/       # Reusable widgets, animations, icons, and brand assets
```

The app uses Riverpod for dependency and state management, go_router for navigation, and Drift as the persistence layer over SQLite.

## Getting started

### Requirements

- Flutter SDK compatible with the constraint in `pubspec.yaml`
- Dart SDK provided by Flutter
- Android Studio or another configured Android toolchain
- Xcode for iOS development (macOS only)

### Clone and run

```bash
git clone https://github.com/josholaf/Genga.git
cd Genga
flutter pub get
dart run build_runner build --delete-conflicting-outputs
flutter run
```

### Run tests

```bash
flutter test
```

### Build an Android APK

```bash
flutter build apk --release
```

The generated APK is available under `build/app/outputs/flutter-apk/`.

## Project status

Genga is under active development. Features, supported integrations, and platform behaviour may change between releases. The Android release should be tested on physical devices before wider distribution.

## Contributing

Contributions, bug reports, and focused suggestions are welcome.

1. Check the existing issues before starting substantial work.
2. Open an issue to discuss larger changes.
3. Create a focused branch and keep changes scoped.
4. Run `flutter test` before submitting a pull request.
5. Include screenshots or reproduction steps for user-interface changes and bug fixes.

Please do not include real financial information, account credentials, or private transaction data in issues or pull requests.

## License

Genga is distributed under the [Apache License 2.0](LICENSE).

## Credits

This repository is a fork of [Prince-Mukunzi/Genga](https://github.com/Prince-Mukunzi/Genga). See the upstream project for its original history and attribution.
