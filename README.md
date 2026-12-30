# HillSafe – Android App (Assignments 2, 3 and 4)

**Course:** Mobile Application Development · **Program:** BS(AI)-5C · SZABIST-ISB
**Student:** Arsalan Ahmad (24108114) · **Instructor:** Mr. Muhammad Azhar

HillSafe is the app from my project proposal: an offline-first, community-driven hazard reporting app for hilly areas, built in **Java + XML**.

- **Assignment 2** – common screens (Splash, Login, Register, Forgot/Reset Password, Dashboard, Profile). Authentication and password recovery are **simulated locally**.
- **Assignment 3** – the same app extended with a data source, adapters, menus, tabs and a navigation drawer (see [Assignment 3](#assignment-3--whats-new) below). All Assignment 2 screens still work.
- **Assignment 4** – offline support with cloud sync, a REST web service tested with Postman, a WebView mini browser, a hazard map, notifications and ML Kit text recognition (see [Assignment 4](#assignment-4--whats-new) below).


---

## Assignment 4 – what's new

Every Dashboard card now opens a real screen. The three required components are 1–3; 4–6 are the optional ones.

| # | Requirement | Where it is implemented |
|---|---|---|
| 1 | **Offline support: internal storage + cloud sync** | **SharedPreferences** – `SettingsStore.java` (server address, API key, switches, last sync, cached weather). **SQLite** – `HazardDbHelper.java`, database version 2 (adds `lat`, `lng`, `remote_id`, `sync_state`, `updated_at`; the A3 data is kept by `onUpgrade`). **Content Provider** – `ReportsContentProvider.java` (`content://com.arsalan.hillsafe.provider/reports`), used by `SyncActivity` to count pending changes. **Cloud sync** – `SyncManager.java`: uploads pending creates, edits and deletes, then downloads the server list. The newest copy wins and a pending local change is never overwritten. Works offline: changes wait as *pending* and upload later. |
| 2 | **Web services + Postman** | **Own REST API** – `backend/server.js` (Node.js, no packages). **Client** – `ApiClient.java` (`HttpURLConnection`, JSON with `org.json`, background thread). **Public API** – `WeatherActivity.java` calls Open-Meteo. **Postman** – `postman/HillSafe_API.postman_collection.json` (10 requests with test scripts) and an environment file. |
| 3 | **WebView mini browser** | `BrowserActivity.java` – address bar, progress bar, back / forward / reload / home, quick-link chips. Opens **my own mini website** `assets/safety_guide.html` (works offline, emergency numbers with `tel:` links, travel checklist saved with `localStorage`, a button that calls the app through `@JavascriptInterface`). |
| 4 | *(optional)* Map | `MapActivity.java` + `assets/map.html` (Leaflet + OpenStreetMap in a WebView). Java sends the reports as JSON with `evaluateJavascript`. *Use my location* in the report form reads the GPS position. The report popup menu has **Show on map**. |
| 5 | *(optional)* Notifications and broadcast | `NotificationHelper.show(...)` is the **one reusable function** for every notification. `HazardAlertReceiver.java` is a `BroadcastReceiver` for new HIGH-severity hazards (saved by the user or downloaded by sync). Sync results use a second channel. |
| 6 | *(optional)* AI | **Google ML Kit text recognition** (OCR). In the report form, **Scan text from photo** picks an image and writes the recognised text into the description (`AddEditReportActivity.recognizeText`). |

### How the offline sync works

```
  Phone (SQLite)                                   Server (backend/server.js)
  ─────────────                                    ──────────────────────────
  save / edit / delete  ──► row marked "pending"
                            (sync_state = 1 or 2)
  online? ──► SyncManager ──► POST / PUT / DELETE  ──► /api/reports
              1. push pending changes
              2. GET /api/reports ◄─────────────────── list of server reports
              3. newest updated_at wins; pending local changes are kept
```

Sync starts by itself after a save, edit or delete, when the Dashboard opens, and from **Sync & Settings → Sync now**.

### Run the server and the app

1. Install **Node.js 16+**. In a terminal: `cd backend` then `node server.js` (port 3000, API key `hillsafe-demo`). See `backend/README.md`.
2. Run the app on an **emulator**: the default address `http://10.0.2.2:3000` already points to your PC.
   On a **real phone** (same Wi-Fi as the PC): open *Sync & Settings* and enter `http://<PC IP address>:3000`. Allow Node.js through the Windows firewall if asked.
3. In the app: *Sync & Settings → Test connection → Sync now*.

The app works without the server; it only shows an error message when you sync.

### Test the API with Postman

1. Start the server. 2. In Postman: **Import** → `postman/HillSafe_API.postman_collection.json` and `postman/HillSafe_local.postman_environment.json`. 3. Select the environment **HillSafe local** (variables `baseUrl`, `apiKey`, `reportId`). 4. Open the collection and click **Run** (Collection Runner). Requests 1–9 test the local server (health, missing key = 401, list, create = 201, invalid body = 400, get, update, delete, get deleted = 404). Request 10 calls the public Open-Meteo API and needs internet.

### Permissions

`INTERNET` (web service, WebView, map) · `ACCESS_NETWORK_STATE` (online check) · `POST_NOTIFICATIONS` (Android 13+, asked once on the Dashboard) · `ACCESS_FINE_LOCATION` / `ACCESS_COARSE_LOCATION` (only when *Use my location* is tapped). `android:usesCleartextTraffic="true"` is set **only** so the app can talk to the plain-http test server; remove it for a real release.

### Notes and limits

- The weather API and the Leaflet map need internet. Offline, the weather screen shows the last saved forecast and the map screen shows a list of the reports.
- The backend is a learning server: one shared API key, no user accounts, data in `data.json`.
- ML Kit uses the bundled (on-device) model, so scanning works offline. Photos of printed or clear text work best.
- A sample OCR project was mentioned in the assignment. It was not available to me, so the OCR feature was written from scratch with the public ML Kit API.

---

### Screenshots (Assignment 4)

These images are rendered from the project's own layouts, strings and colours (not emulator captures). In `a4_05_weather` the numbers are sample values, `a4_09_map` is a drawn preview (the real map tiles load from OpenStreetMap), and the `pm_*` images are Postman-style views of the responses recorded from the local server run.

| Dashboard | Drawer | Sync & Settings | Weather |
|---|---|---|---|
| ![](docs/screenshots/a4_01b_dashboard_new_cards.png) | ![](docs/screenshots/a4_02_drawer.png) | ![](docs/screenshots/a4_03_sync.png) | ![](docs/screenshots/a4_05_weather.png) |

| Safety Guide (WebView) | Map | Report form (GPS + OCR) | Notifications |
|---|---|---|---|
| ![](docs/screenshots/a4_07_browser.png) | ![](docs/screenshots/a4_09_map.png) | ![](docs/screenshots/a4_10_add_report.png) | ![](docs/screenshots/a4_12_notifications.png) |

Postman: [create report 201](docs/screenshots/pm_1_create_201.png) · [missing key 401](docs/screenshots/pm_2_missing_key_401.png) · [validation 400](docs/screenshots/pm_3_validation_400.png) · [collection run](docs/screenshots/pm_4_runner.png)

---

## Assignment 3 – what's new

The Dashboard module **My Reports** (and **Nearby Alerts**, **Report Hazard**) now open real screens that store and show hazard reports.

### New features

| Requirement | Where it is implemented |
|---|---|
| **Data source – SQLite** | `HazardDbHelper.java` (`SQLiteOpenHelper`, database `hillsafe.db`, table `reports`). 10 sample reports are inserted on first run. Supports insert, update, delete, search (`LIKE`) and sorting. |
| **Custom adapter** | `ReportAdapter.java` – a `RecyclerView.Adapter` that turns `HazardReport` objects into report cards (`item_report.xml`). |
| **Default adapter** | `ArrayAdapter` fills the *Hazard type* drop-down in `AddEditReportActivity`. |
| **Options menu** | Toolbar of `ReportsActivity` (`menu_reports.xml`): **Search** (SearchView), **Sort by** sub-menu (newest, oldest, highest severity, title), **Add report**, **Reset sample data**. |
| **Context menu** | Long-press a report card → **Edit / Delete** (`menu_report_context.xml`, `ReportAdapter.onCreateContextMenu`). |
| **Popup menu** | Three-dot button on a report card → **Mark as resolved / Reopen, Share, View details** (`menu_report_popup.xml`, `PopupMenu`). |
| **Tab navigation** | `TabLayout` + `ViewPager2` with three tabs: **All**, **Active**, **Resolved** (`ReportPagerAdapter` → `ReportListFragment`). A `ReportsViewModel` shares the search/sort state between the tabs. |
| **Navigation drawer** | `DrawerLayout` + `NavigationView` (`menu_drawer.xml`, `nav_header.xml`) on the Dashboard and the Reports screen, shared by `DrawerHelper.java`. |
| **Click / menu handling** | Card click → details dialog; menu items → edit, delete (with confirm dialog), resolve, share (`Intent.ACTION_SEND`), sort, search, reset; drawer items → explicit Intents; Back closes an open drawer first. |
| **Consistent UI** | Same Material 3 theme, green header, card style and colours (light, dark and Urdu resources were extended: `values/arrays.xml`, new strings in English and Urdu, severity colours in `values-night`). |

### Data source

A local **SQLite** database (internal data, no network needed). Table `reports`:

`_id` · `title` · `description` · `type` (landslide, flood, road blocked, fallen tree, other) · `severity` (low/medium/high) · `location` · `status` (active/resolved) · `created_at` · `reporter`

New reports are added with the **+** button (or Dashboard → Report Hazard / drawer → Report a Hazard). Edit, delete and resolve change the database and every tab refreshes automatically. *Reset sample data* in the options menu restores the 10 original reports.

### Navigation flow

```mermaid
flowchart LR
    L[Login] -->|valid credentials| D[Dashboard]
    D -->|menu button| DR((Navigation drawer))
    DR --> D
    DR --> R[My Reports]
    DR --> AL[Nearby Alerts = Reports, Active tab]
    DR --> AD[Add / edit report]
    DR --> P[Profile]
    DR -->|Log out| L
    D -->|My Reports card| R
    D -->|Nearby Alerts card| AL
    D -->|Report Hazard card| AD
    R -->|tabs: All / Active / Resolved| R
    R -->|+ button, options menu, context menu Edit| AD
    AD -->|Save| R
```

### Screenshots (Assignment 3)

| Dashboard | Drawer | Reports – All | Reports – Active |
|---|---|---|---|
| ![](docs/screenshots/a3_01_dashboard.png) | ![](docs/screenshots/a3_02_drawer.png) | ![](docs/screenshots/a3_03_reports_all.png) | ![](docs/screenshots/a3_04_reports_active.png) |

| Options menu | Sort sub-menu | Context menu | Popup menu |
|---|---|---|---|
| ![](docs/screenshots/a3_06_options_menu.png) | ![](docs/screenshots/a3_07_sort_menu.png) | ![](docs/screenshots/a3_09_context_menu.png) | ![](docs/screenshots/a3_10_popup_menu.png) |

| Search | Add report | Details dialog | Dark mode |
|---|---|---|---|
| ![](docs/screenshots/a3_08_search.png) | ![](docs/screenshots/a3_11_add_report.png) | ![](docs/screenshots/a3_13_details_dialog.png) | ![](docs/screenshots/a3_15_dark_reports.png) |

> The images in `docs/screenshots` are design previews rendered from the project's resource files. Replace them with emulator screenshots if you prefer.

---

## Assignment 2 – common screens

## Screens and features

| # | Screen (Activity) | Layout used | What it does |
|---|---|---|---|
| 1 | Splash (`SplashActivity`) | ConstraintLayout | Logo + name, opens Login after 2.5 s or on **Get Started** |
| 2 | Login (`LoginActivity`) | LinearLayout | Email/username + password, **Login**, **Register**, **Forgot password?** |
| 3 | Register (`RegisterActivity`) | LinearLayout | Name, email, password, confirm password with validation |
| 4 | Forgot Password (`ForgotPasswordActivity`) | ConstraintLayout | Accepts an email and starts a simulated recovery (spinner + dialog) |
| 5 | Reset Password (`ResetPasswordActivity`) | ConstraintLayout | New password + confirm password with validation |
| 6 | Dashboard (`DashboardActivity`) | LinearLayout + **GridLayout** | Six module cards (icon + text) in a 2-column grid |
| 7 | Profile (`ProfileActivity`) | ConstraintLayout | User name/email/username/role, dark-mode switch, **Logout** |

## Navigation flow (explicit Intents)

```mermaid
flowchart LR
    A[Splash] --> B[Login]
    B -->|Register| C[Register]
    C -->|account created| B
    B -->|Forgot password?| D[Forgot Password]
    D -->|recovery code sent| E[Reset Password]
    E -->|password updated| B
    B -->|valid credentials| F[Dashboard]
    F -->|profile icon| G[Profile]
    G -->|Logout| B
```

## How the requirements are met

- **Default + alternative resources:** `values/strings.xml` (English), `values-ur/strings.xml` (Urdu), `values/colors.xml` (light) and `values-night/colors.xml` (night mode).
- **Layouts:** LinearLayout (Login, Register), GridLayout (Dashboard), ConstraintLayout (Splash, Forgot, Reset, Profile).
- **Input controls:** `TextInputEditText` with `textEmailAddress`, `textPersonName` and `textPassword` (show/hide eye icon).
- **Buttons + validation:** empty-field, email-format, name, password-strength and password-match checks (`FormUtils.java`); errors clear as the user types.
- **Explicit Intents:** `new Intent(this, XxxActivity.class)` for every transition, with extras (name, email) passed Login → Dashboard → Profile.
- **Consistent UI:** one theme (`Theme.HillSafe`, Material 3 DayNight), shared styles, green header band and the same button/field style on every screen.

## Demo account

| Email / username | Password |
|---|---|
| `arsalan@hillsafe.pk` or `arsalan` | `Hill@123` |

New accounts created on the Register screen are stored on the device (SharedPreferences, passwords hashed with SHA-256) and can be used to log in. Password recovery works for any registered email.
To reset the demo data, clear the app's storage.

## Run the project

1. Open the `HillSafe` folder in **Android Studio** (File → Open).
2. Let Gradle sync (accept the SDK / plugin update prompts if shown).
3. Run on an emulator or phone (Android 8.0 / API 26 or higher).

Libraries (Gradle): AppCompat, Material Components, ConstraintLayout, RecyclerView, ViewPager2, **ML Kit text recognition** (Assignment 4). The app runs without internet; the sync server, weather and map are optional extras (see Assignment 4).

## Screenshots

Output screens are in [`docs/screenshots`](docs/screenshots):

| Splash | Login | Register | Forgot password |
|---|---|---|---|
| ![](docs/screenshots/01_splash.png) | ![](docs/screenshots/02_login.png) | ![](docs/screenshots/03_register.png) | ![](docs/screenshots/04_forgot_password.png) |

| Reset password | Dashboard | Profile | Dark mode |
|---|---|---|---|
| ![](docs/screenshots/06_reset_password.png) | ![](docs/screenshots/07_dashboard.png) | ![](docs/screenshots/08_profile.png) | ![](docs/screenshots/15_dark_dashboard.png) |

## Project structure

```
app/src/main
├── java/com/arsalan/hillsafe   Activities, UserStore (local auth), FormUtils (validation)
│                               A3: HazardDbHelper, HazardReport, ReportAdapter, ReportsActivity,
│                                   ReportListFragment, ReportPagerAdapter, ReportsViewModel,
│                                   AddEditReportActivity, DrawerHelper
│                               A4: ReportsContentProvider, SettingsStore, ApiClient, SyncManager,
│                                   NetworkUtils, NotificationHelper, HazardAlertReceiver,
│                                   SyncActivity, WeatherActivity, BrowserActivity, MapActivity
├── assets                      A4: safety_guide.html (own mini site), map.html (Leaflet map)
├── res/layout                  screen layouts (A4: activity_sync, activity_weather,
│                               activity_browser, activity_map)
├── res/menu                    menu_reports, menu_report_context, menu_report_popup, menu_drawer
├── res/values                  strings, colors, dimens, themes, styles, arrays
├── res/values-night            night-mode colors
├── res/values-ur               Urdu strings
└── res/drawable                logo, icons, backgrounds
backend/                        A4: Node.js REST server (server.js) + README
postman/                        A4: Postman collection and environment
docs/screenshots                output screens (A2, A3, A4)
```
