<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:21384A,55:396685,100:79ADAD&height=220&section=header&text=Mizan&fontSize=64&fontColor=FFFFFF&fontAlignY=38&desc=Arabic%20Personal%20Finance%20%26%20Installments%20App&descAlignY=58&descSize=18&animation=fadeIn" width="100%" alt="Mizan Header Banner" />

<h3>⚖️ ميزان — Mizan (<code>comptition_first_project</code>)</h3>

<p>An Arabic (RTL) Flutter mobile application for onboarding personal financial profiles and tracking monthly installments offline with SQLite and SharedPreferences.</p>

<p>
  <img src="https://img.shields.io/badge/Flutter-Material%203-396685?style=for-the-badge&logo=flutter&logoColor=79ADAD&labelColor=21384A" alt="Flutter Material 3" />
  <img src="https://img.shields.io/badge/Dart-%5E3.6.0-396685?style=for-the-badge&logo=dart&logoColor=79ADAD&labelColor=21384A" alt="Dart ^3.6.0" />
  <img src="https://img.shields.io/badge/SQLite-sqflite%20%5E2.4.1-396685?style=for-the-badge&logo=sqlite&logoColor=79ADAD&labelColor=21384A" alt="sqflite ^2.4.1" />
  <img src="https://img.shields.io/badge/Storage-SharedPreferences%20%5E2.3.5-396685?style=for-the-badge&labelColor=21384A" alt="SharedPreferences ^2.3.5" />
  <img src="https://img.shields.io/badge/Responsive-ScreenUtil%20%5E5.9.3-396685?style=for-the-badge&labelColor=21384A" alt="flutter_screenutil ^5.9.3" />
  <img src="https://img.shields.io/badge/Locale-Arabic%20(RTL)-396685?style=for-the-badge&labelColor=21384A" alt="Arabic RTL" />
</p>

</div>

---

## 📖 Overview

**Mizan (ميزان)** is a Flutter competition project (`comptition_first_project`, version `1.0.0+1`) focused on Arabic-first personal finance management. The application runs completely offline, locks orientation to portrait mode, and uses `Locale('ar')` with Material 3 and responsive scaling (`flutter_screenutil` targeting a `360×690` base canvas).

On launch, the app checks locally persisted onboarding state via `shared_preferences` (`CacheHelper`) to route first-time users through profile setup (`DataEntry`) and returning users directly to the main dashboard (`HomePage`). Monthly installments are stored in a local SQLite database (`installment.db`) via `sqflite` (`DatabaseHelper`), enabling users to view, add, and swipe-to-delete commitments.

---

## ✨ Features

### ✅ Implemented in Code

- **🚀 Splash Screen & Automatic Session Routing** (`SplashScreen`): Displays the Mizan logo and Arabic title for 3 seconds, checks `CacheHelper` for a saved user name (`name`), and navigates to either `/register_screen` or `/`.
- **📝 Arabic Profile Onboarding** (`DataEntry`): Captures full name, email, monthly income (with visibility toggle), bank balance (with visibility toggle), and country selection across 21 Arab countries (`MyDropDownList`), saving all fields locally in `SharedPreferences`.
- **🏠 Personal Finance Dashboard** (`HomePage`): Presents the assistant banner (`MyBotWidget`) and four themed category cards (`SelectScreenButton`), with active navigation to the Installments screen.
- **📊 Monthly Installments Manager** (`InstallmentsScreen` + `DatabaseHelper`):
  - Displays saved installments in a 3-column bordered table (`القسط الشهري`, `الميعاد`, `ملاحظات`) via `DataOfTableWidget` and `MyCustomTable`.
  - Shows an animated empty state (`NotHaveInstallmentWidget`) when no installments are recorded.
  - Adds new installment records through an Arabic modal dialog (`FloatingActionButton` → `AlertDialog`) persisted in SQLite (`installment.db`).
  - Deletes installments with swipe-to-dismiss (`MyCustomDismissible` using Flutter's `Dismissible`) synced to SQLite.
  - Includes `updateNote` and `deleteAllNotes` methods in `DatabaseHelper` ready for future UI wiring.
- **🌐 Arabic RTL Localization & Custom Typography**: Configured with `flutter_localizations` (`Locale('ar')`) and five bundled fonts (`Gulzar`, `Handjet`, `Lemonada`, `ReadexPro`, `ReemKufi`).

### 🧩 Scaffolded / Planned Dashboard Sections (Present in UI & Constants)

The following items appear as visual cards on `HomePage` or static data in `lib/constants/given.dart`, but are not yet wired to navigation routes or dedicated screens:

- **Currency Converter to USD** (`حساب تحويل العملات الى الدولار`) — static USD conversion rates for 26 currencies are defined in `moneyFelow` (`lib/constants/given.dart`).
- **Monthly Expense Organization** (`تنظيم المصروفات بالنسبة لدخلك الشهرى`) — dashboard card rendered on `HomePage`.
- **Personal Data** (`البيانات الشخصية`) — dashboard card rendered on `HomePage`.

---

## 🛠️ Tech Stack

| Category | Technology / Package | Version / Detail | Purpose in Project |
| :--- | :--- | :--- | :--- |
| **Language** | Dart | `^3.6.0` | Application logic, models, extensions, and routing |
| **Framework** | Flutter | Material 3 (`useMaterial3: true`) | Cross-platform UI and navigation (`Navigator` / `onGenerateRoute`) |
| **Local Database** | `sqflite` | `^2.4.1` | Local SQLite storage (`installment.db`) for installment CRUD |
| **Path Utilities** | `path` | `^1.9.0` | Joining platform database directory paths |
| **Key-Value Storage** | `shared_preferences` | `^2.3.5` | Persisting user onboarding profile fields locally |
| **Responsive UI** | `flutter_screenutil` | `^5.9.3` | Responsive dimensions, font sizes, and radii (`360×690` design size) |
| **Localization** | `flutter_localizations` | Flutter SDK | Arabic (`ar`) RTL support for Material, Cupertino, and Widgets |
| **Icons & Fonts** | `cupertino_icons` + 5 TTF fonts | `^1.0.8` | Cupertino/Material icons; `Gulzar`, `Handjet`, `Lemonada`, `ReadexPro`, `ReemKufi` |
| **Linting & Testing** | `flutter_lints`, `flutter_test` | `^5.0.0`, Flutter SDK | Static analysis (`analysis_options.yaml`) and widget test harness |

---

## 📂 Project Structure

```text
comptition_first_project/
├── analysis_options.yaml                  # Flutter lints configuration
├── pubspec.yaml                           # Dependencies, assets, and custom font definitions
├── assets/
│   ├── fonts/                             # Bundled TTF fonts (Gulzar, Handjet, Lemonada, ReadexPro, ReemKufi)
│   └── images/                            # App logo (mizan.png), animated GIFs, and dashboard icons
├── lib/
│   ├── main.dart                          # Entry point, portrait lock, CacheHelper init, ScreenUtilInit, Arabic MaterialApp
│   ├── constants/
│   │   ├── given.dart                     # Theme colors, font family keys, country lists, static USD rate map
│   │   └── keys.dart                      # SharedPreferences key constants
│   ├── Extensions/
│   │   ├── device_size.dart               # BuildContext media query width/height helpers
│   │   └── navigation_ext.dart            # BuildContext Navigator helper methods
│   ├── Helper/
│   │   ├── spacing.dart                   # ScreenUtil verticalSpace / horizontalSpace helpers
│   │   └── Database/
│   │       ├── cache_helper.dart          # SharedPreferences wrapper (init, save, get, remove, clear)
│   │       └── database_helper.dart       # SQLite singleton for installment.db (CRUD queries)
│   ├── Models/
│   │   └── Installment_model.dart         # InstallmentModel (id, monthlyInstallment, deadTime, note)
│   ├── Routers/
│   │   ├── routes.dart                    # Named route constants
│   │   └── app_router.dart                # onGenerateRoute switch and fallback screen
│   └── presentation/
│       ├── screens/
│       │   ├── splash_screen.dart         # 3s splash screen and onboarding vs. home redirect
│       │   ├── data_entry.dart            # First-time Arabic profile & financial data entry form
│       │   ├── home_page.dart             # Main dashboard with assistant banner and category cards
│       │   └── Installments_screen.dart   # SQLite installment table, empty state, and add-installment dialog
│       └── Widgets/
│           ├── data_of_table_widget.dart  # Table header + dismissible installment rows container
│           ├── dismes.dart                # Swipe-to-delete Dismissible ListView wired to DatabaseHelper
│           ├── my_bot_widget.dart         # Assistant avatar and speech-bubble prompt
│           ├── my_drop_down_list.dart     # Styled country dropdown selector
│           ├── no_installment.dart        # Empty-state illustration widget
│           └── table.dart                 # 3-column bordered Table row widget
├── test/
│   └── widget_test.dart                   # Default Flutter template smoke test
└── android/ ios/ linux/ macos/ web/ windows/  # Platform scaffolding
```

---

## 🚀 Getting Started

### Prerequisites

- **Flutter SDK** with **Dart SDK `^3.6.0`** installed and on your `PATH`.
- **Mobile target**: An Android emulator/device (Android Studio / Android SDK) or iOS simulator/device (Xcode on macOS).
  > **Note:** Although desktop and web directories are scaffolded, the app depends on `sqflite` (`^2.4.1`) directly, which natively supports **Android, iOS, and macOS** without additional FFI/web database adapters.

### Setup & Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/omarek386/comptition_first_project.git
   cd comptition_first_project
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Run static analysis (optional)**
   ```bash
   flutter analyze
   ```

4. **Launch the application on a connected mobile device or emulator**
   ```bash
   flutter run
   ```

---

## 🔍 Code Review Notes

> The observations below are based strictly on inspecting the current source files. All recommendations are **suggestions only** — no application code was modified in this documentation update.

### ✅ Strengths

- **Clear layered layout**: Separates `constants`, `Extensions`, `Helper/Database`, `Models`, `Routers`, and `presentation` (`screens` and reusable `Widgets`).
- **Safe parameterized SQL**: `DatabaseHelper` uses a singleton instance with bound parameters (`where: "id = ?", whereArgs: [plan.id]`) rather than raw string interpolation.
- **Centralized named routing**: `AppRouter` maps all named routes in one place and provides a graceful fallback screen for unknown routes.
- **No exposed secrets**: No API keys, credentials, or tokens are hardcoded in the repository.

### ⚠️ Observed Risks & Issues

| Area | Location | Observed Behavior |
| :--- | :--- | :--- |
| **Unconditional error snackbar** | `lib/presentation/screens/data_entry.dart` | The `"من فضلك ادخل جميع البيانات"` `SnackBar` runs outside an `else` branch, so it still fires after valid submission and navigation. |
| **Hardcoded greeting & inactive cards** | `lib/presentation/screens/home_page.dart` | `MyBotWidget` displays a hardcoded name (`"اهلا بك في يا على"`) instead of the saved `nameKey`; 3 of the 4 dashboard cards have no `onTap` handler yet. |
| **Dismissible key & empty-state sync** | `lib/presentation/Widgets/dismes.dart` | Uses `Key(widget.items[index].toString())` (non-unique default `Instance of 'InstallmentModel'`) and mutates `widget.items` locally without notifying `InstallmentsScreen` when the list becomes empty. |
| **Mutable global & widget state** | `lib/constants/given.dart`, `Installments_screen.dart`, `dismes.dart` | `selectedCountry` is a top-level mutable variable; `installments` and `items` are untyped, mutable `List` fields on `StatefulWidget` classes (`// ignore: must_be_immutable`). |
| **Lifecycle & async context safety** | `splash_screen.dart`, `data_entry.dart`, `home_page.dart`, `Installments_screen.dart` | `TextEditingController`s are never disposed in `dispose()`, and `Navigator` is called across `await` boundaries without checking `mounted`. |
| **Validation & typing** | `Installments_screen.dart`, `Installment_model.dart`, `database_helper.dart` | New installments can be saved with empty fields; financial amounts are stored as `TEXT`/`String`; nullable `InstallmentModel` properties are passed to non-nullable `MyCustomTable` parameters. |
| **Tests, config & unused assets** | `test/widget_test.dart`, `android/app/build.gradle`, `assets/images/` | `widget_test.dart` is still Flutter's default counter test; Android release builds use debug signing and `com.example.comptition_first_project`; multiple images/utilities (`l1.png`–`l10.png`, `bank.jpg`, `ScreenSize`, `Navigation` extension) are currently unused. |

### 💡 Suggested Improvements *(Suggestions Only)*

- **Fix onboarding flow & dynamic greeting**: Wrap the `DataEntry` validation `SnackBar` in an `else` block, navigate with `pushReplacementNamed` so users cannot press back into onboarding, and read `CacheHelper.getData(key: nameKey)` on `HomePage`.
- **Strengthen state & widget lifecycle**: Replace untyped `List` with `List<InstallmentModel>`, pass `ValueKey(item.id)` to `Dismissible`, lift list deletion callbacks up to `InstallmentsScreen` (or introduce `Provider`/`Bloc`/`Riverpod`), dispose all `TextEditingController`s, and guard post-`await` navigation with `if (!context.mounted) return;`.
- **Add input validation & typed amounts**: Validate required fields and numeric inputs before writing to `SharedPreferences` or SQLite, make `InstallmentModel` fields non-nullable (or provide defaults), and consider storing numeric values as `REAL`/`double`.
- **Complete dashboard modules & test suite**: Connect the remaining three dashboard cards (leveraging or replacing the static `moneyFelow` rates with a live API if needed), replace the default counter test with unit/widget tests for `InstallmentModel` and `InstallmentsScreen`, prune unused assets, and configure a production Android `applicationId` and release signing before publishing.

---

## 👨‍💻 Author

<div align="center">

**Omar Khalifa**

<p>
  <a href="https://github.com/omarek386">
    <img src="https://img.shields.io/badge/GitHub-omarek386-396685?style=for-the-badge&logo=github&logoColor=79ADAD&labelColor=21384A" alt="GitHub" />
  </a>
  <a href="https://omarkhalifa.me">
    <img src="https://img.shields.io/badge/Website-omarkhalifa.me-396685?style=for-the-badge&labelColor=21384A" alt="Website" />
  </a>
  <a href="https://linkedin.omarkhalifa.me">
    <img src="https://img.shields.io/badge/LinkedIn-Omar%20Khalifa-396685?style=for-the-badge&labelColor=21384A" alt="LinkedIn" />
  </a>
  <a href="mailto:omar@omarkhalifa.me">
    <img src="https://img.shields.io/badge/Email-omar%40omarkhalifa.me-396685?style=for-the-badge&labelColor=21384A" alt="Email" />
  </a>
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:21384A,55:396685,100:79ADAD&height=120&section=footer&text=Built%20with%20Flutter%20by%20Omar%20Khalifa&fontSize=16&fontColor=FFFFFF&fontAlignY=68" width="100%" alt="Mizan Footer Banner" />

</div>
