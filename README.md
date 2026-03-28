# Center App — Quran Memorization Center Management

A Flutter mobile application for managing Quran memorization centers: students, teachers, classes, courses, meetings, daily progress, commitments, testing, reports, and regional administration. The app talks to a backend REST API, supports **English and Arabic** localization, and uses **role-based dashboards** (super admin, city/region supervisors, teachers, and students).

---

## Table of contents

- [Features](#features)
- [Screens overview](#screens-overview)
- [Architecture](#architecture)
- [Folder structure](#folder-structure)
- [State management](#state-management)
- [API integration](#api-integration)
- [UI / UX design system](#ui--ux-design-system)
- [Prerequisites](#prerequisites)
- [Installation & setup](#installation--setup)
- [Running the app](#running-the-app)
- [Build instructions](#build-instructions)

---

## Features

- **Authentication** — Login and registration with persisted session (secure storage).
- **Role-based home** — Quick actions and navigation differ for admins, teachers, and students.
- **User management** — Admins can manage **students**, **teachers**, and other **admins** (where applicable).
- **Classes** — List, create, edit, and view class details; teachers use **my classes**; students see **my classes** entry points.
- **Courses & meetings** — Courses with nested **meetings** (list, create, detail screens).
- **Commitment** — Track commitment / attendance-style records per class.
- **Daily registration** — Daily memorization registration flows tied to classes.
- **Testing** — Testing records (create/edit) associated with classes.
- **Reports & statistics** — Reporting and statistics screens for oversight roles.
- **Geography** — **Cities** and **regions** management for supervisor workflows (e.g. city list hidden for region supervisors on the dashboard).
- **Profile** — User profile; deep links to profile for students/teachers from lists.
- **Localization** — `flutter gen-l10n` with ARB files for **English** and **Arabic**.
- **Navigation** — Declarative routing with auth redirects (logged-out users → login).

---

## Screens overview

| Area | Main screens |
|------|----------------|
| **Auth** | `LoginScreen`, `RegisterScreen` |
| **Home** | `DashboardScreen` (welcome card + role-based quick actions) inside `AppShell` |
| **Shell** | `AppShell` — gradient app bar, drawer navigation, profile shortcut |
| **Profile** | `ProfileScreen` (own profile or other user by ID) |
| **Courses** | `CourseListScreen`, `CreateCourseScreen`, `CourseDetailScreen`, `EditCourseScreen` |
| **Meetings** | `CourseMeetingsScreen`, `CreateMeetingScreen`, `MeetingDetailScreen` |
| **Classes** | `ClassListScreen`, `MyClassesScreen`, `ClassDetailScreen`, `CreateClassScreen`, `EditClassScreen` |
| **People** | `StudentListScreen`, `CreateStudentScreen`, `TeacherListScreen`, `CreateTeacherScreen`, `AdminListScreen`, `CreateAdminScreen` |
| **Operations** | `CommitmentScreen`, create/edit commitment; `DailyScreen`, create/edit daily; `TestingListScreen`, create/edit testing |
| **Insights** | `ReportScreen`, `StatisticsScreen` |
| **Geo** | `CityListScreen`, `RegionListScreen` |

Splash-style **startup** UI is shown in `main.dart` while auth is restored from storage.

---

## Architecture

- **Widget structure** — Screens under `lib/screens/` compose shared widgets from `lib/widgets/` and `lib/core/widgets/`. Feature-specific UI fragments may live under `screens/<feature>/widgets/`.
- **Navigation** — **`go_router`** with a `ShellRoute` for the main shell and **`Provider`-based `routerProvider`** so redirects react to `authProvider` state. Custom fade/slide page transitions are defined in `core/router.dart`.
- **State management** — **`flutter_riverpod`** (see below).
- **Service layer** — HTTP calls are encapsulated in `lib/services/*_service.dart` classes. They depend on a shared **`DioClient`** (`core/dio_client.dart`) for consistent timeouts, JSON handling, and auth headers.
- **Models** — JSON-serializable types in `lib/models/` map API payloads to Dart objects.
- **Cross-cutting core** — `core/` holds theme, constants, Dio client, storage, validators, API response wrappers, enums (roles, statuses), snack bars, and date helpers.

---

## Folder structure

The project follows a conventional layered layout under `lib/`:

```text
lib/
├── main.dart
├── core/
│   ├── api_response.dart
│   ├── api_exception.dart
│   ├── app_snack_bar.dart
│   ├── app_strings.dart
│   ├── constants.dart          # API base URL, timeouts, storage keys
│   ├── date_utils.dart
│   ├── dio_client.dart        # Dio + interceptors
│   ├── enums.dart             # UserRole, commitment/testing enums, etc.
│   ├── l10n_extensions.dart
│   ├── router.dart            # go_router + Riverpod
│   ├── storage_service.dart   # flutter_secure_storage
│   ├── surah_data.dart
│   ├── theme.dart             # AppTheme, AppSpacing, AppRadius, AppButtonSizes
│   ├── validators.dart
│   └── widgets/
│       └── app_button.dart
├── l10n/
│   ├── app_en.arb
│   ├── app_ar.arb
│   └── app_localizations*.dart  # generated
├── models/
│   ├── user.dart
│   ├── course.dart
│   ├── meeting.dart
│   ├── class_model.dart
│   ├── commitment.dart
│   ├── daily.dart
│   ├── testing.dart
│   ├── auth_data.dart
│   └── ...
├── providers/
│   ├── auth_provider.dart     # AuthNotifier + session
│   ├── core_providers.dart    # Dio + all service providers
│   └── locale_provider.dart
├── screens/
│   ├── auth/
│   ├── home/
│   ├── profile/
│   ├── courses/
│   ├── classes/
│   ├── students/
│   ├── teachers/
│   ├── admin/
│   ├── commitment/
│   ├── daily/
│   ├── testing/
│   ├── reports/
│   ├── statistics/
│   ├── cities/
│   └── regions/
├── services/
│   ├── auth_service.dart
│   ├── user_service.dart
│   ├── courses_service.dart
│   ├── class_service.dart
│   ├── student_service.dart
│   ├── teacher_service.dart
│   ├── admin_service.dart
│   ├── commitment_service.dart
│   ├── daily_service.dart
│   ├── testing_service.dart
│   ├── report_service.dart
│   ├── city_service.dart
│   ├── region_service.dart
│   ├── statistics_service.dart
│   └── services.dart          # barrel export
└── widgets/
    ├── app_card.dart
    ├── course_card.dart
    ├── meeting_card.dart
    ├── empty_state.dart
    ├── loading_overlay.dart
    ├── section_header.dart
    ├── user_avatar.dart
    └── ...
```

Asset configuration and dependencies are declared in **`pubspec.yaml`** at the project root.

---

## State management

The app uses **Riverpod 3**:

- **`ProviderScope`** wraps the app in `main.dart`.
- **`ConsumerStatefulWidget` / `ConsumerWidget`** read providers via `WidgetRef`.
- **`authProvider`** — `NotifierProvider<AuthNotifier, AuthState>`: login, register, logout, restore session from secure storage, and update cached user.
- **`routerProvider`** — `Provider<GoRouter>` watches `authProvider` for redirect logic (unauthenticated → `/login`, authenticated away from auth routes → `/`).
- **`core_providers.dart`** — `Provider` instances for `DioClient`, `StorageService`, and each **`*Service`** so screens and notifiers receive dependencies without manual wiring.
- **`localeProvider`** — drives `MaterialApp` / `MaterialApp.router` locale for i18n.

Local **`setState`** is still used where appropriate for self-contained UI animation or ephemeral UI state.

---

## API integration

- **Client** — [Dio](https://pub.dev/packages/dio) via **`DioClient`** (`lib/core/dio_client.dart`).
- **Base URL** — Set in **`lib/core/constants.dart`** as `AppConstants.baseUrl` (default example: `http://10.0.2.2:3000` for Android emulator → host loopback). **Change this** to your deployed API URL or use `--dart-define` if you add compile-time overrides.
- **Auth** — Bearer token from secure storage is attached on each request. **`onUnauthorized`** on the client can trigger logout (wired in `main.dart`).
- **Responses** — Typed **`ApiResponse<T>`** parsing in `core/api_response.dart`; errors surface as **`ApiException`** with message keys for localization.
- **Storage** — Tokens and serialized user JSON persist via **`flutter_secure_storage`** (`StorageService`).

---

## UI / UX design system

Defined primarily in **`lib/core/theme.dart`**:

- **Colors** — Teal / green brand palette (seed `#0D7C5F`), primary dark variant, secondary, accent (`#10B981`), light surfaces, white cards, semantic error red. **`ColorScheme`** derived from seed with Material 3 **`useMaterial3: true`**.
- **Gradients** — `AppTheme.headerGradient` and `AppTheme.primaryGradient` for app bar and highlighted cards.
- **Typography** — `ThemeData` text styles extend Material 3 defaults; app bars and buttons use explicit weights (e.g. w600) and slight negative letter spacing for titles.
- **Spacing** — **`AppSpacing`**: `xs`–`huge`, plus `pagePadding`, `cardPadding`, `sectionGap`, `fieldGap`, `itemGap`.
- **Radius** — **`AppRadius`**: sm/md/lg/xl/pill and pre-built `BorderRadius` helpers.
- **Components** — Shared **`AppPrimaryButton` / `AppIconButton`** (`core/widgets/app_button.dart`), **`AppCard`**, list widgets (`course_card`, `meeting_card`, etc.), **`SectionHeader`**, **`EmptyState`**, **`LoadingOverlay`**, **`UserAvatar`**, dialogs, and status helpers.
- **Fonts** — **Roboto** (variable) and **Amiri** are bundled under `assets/fonts/` in **`pubspec.yaml`** (suitable for Latin and Arabic script when wired into `TextTheme` as you extend the app).

---

## Prerequisites

- [Flutter SDK](https://docs.flutter.dev/get-started/install) (compatible with **Dart SDK ^3.10** as in `pubspec.yaml`)
- Android Studio / Xcode tooling for mobile targets
- A running backend compatible with this app’s API (optional for UI-only exploration)

---

## Installation & setup

From the **`center_app`** directory:

```bash
flutter pub get
```

Generate localizations (if ARB files changed or on a clean clone):

```bash
flutter gen-l10n
```

Point the app at your API by editing **`lib/core/constants.dart`** (`AppConstants.baseUrl`), or adopt environment-specific configuration as your team prefers.

---

## Running the app

```bash
cd center_app
flutter run
```

Select a device or emulator when prompted. For a specific target:

```bash
flutter run -d chrome          # web, if enabled for the project
flutter run -d <device_id>     # from `flutter devices`
```

---

## Build instructions

### Android

**APK (debug / local install):**

```bash
flutter build apk
```

**App bundle (Play Store):**

```bash
flutter build appbundle
```

Outputs appear under `build/app/outputs/`.

### iOS

Requires macOS with Xcode and CocoaPods set up.

```bash
cd ios && pod install && cd ..
flutter build ios
```

For release signing, open **`ios/Runner.xcworkspace`** in Xcode, configure signing & capabilities, then archive. Alternatively use:

```bash
flutter build ipa
```

(with provisioning and export options as documented in [Flutter iOS deployment](https://docs.flutter.dev/deployment/ios)).

---

## License

This project is marked **not for publication** in `pubspec.yaml` (`publish_to: 'none'`). Add your organization’s license if you open-source the repository.
"# abdismail4-Quranic-Education-Centers-Management---Flutter" 
