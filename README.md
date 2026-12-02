# CoinApp

An Android app (Java) for tracking cryptocurrency prices. It uses the public [CoinGecko API](https://www.coingecko.com/en/api), stores data in a local SQLite database so it works offline, refreshes it in the background, and sends notifications for the coins you mark as favourites.

I built it in about seven weeks (Dec 2022 – Jan 2023) as the final project for the *Mobile Application Development* course of the Computer Engineering degree at Universidad Politécnica de Madrid (UPM).

## Features

- **Market ranking with infinite scroll.** Coins are listed by market cap, 20 per page, and the next page loads when you reach the bottom of the list. Pull-to-refresh is supported.
- **Works offline.** Coin data is saved in SQLite. When there is no connection, the app shows the cached data (`ConnectionManager`, `CoinDatabaseHelper`).
- **Background sync.**
  - A `WorkManager` one-time job runs the first data load from the splash screen.
  - A `JobScheduler` periodic job refreshes prices every 15 minutes when a network is available.
- **Favourites and notifications.** You can star coins on the detail screen. A periodic job sends one notification per favourite with the coin logo, current price, 24h change and 24h low/high. The notifications are grouped and have two actions: *Share* and open the coin's detail screen.
- **Coin detail screen.** It shows full market data, has a share button (text summary through the Android share sheet), and links to the coin's CoinGecko page.
- **"Magic" screen (accelerometer).** A custom `View` draws hundreds of balls, and you shake the phone to knock them off the screen. When the last ball is gone, the app shows a randomly picked coin from the local database.
- **Local user accounts.** Register, log in and log out. You can edit your profile, including a profile photo taken with the camera or picked from the gallery (with runtime permission handling), and change your password. Passwords are hashed before they are stored.
- **Responsive resources.** The app has separate resources for night mode, landscape, and tablet widths (`w600dp`, `w1240dp`).

## Tech stack

| Area | Used |
|---|---|
| Language | Java 8 |
| Android | minSdk 26, target/compileSdk 32, Gradle |
| Architecture | MVVM with `ViewModel` + `LiveData` and ViewModel factories, a single-activity bottom navigation (Navigation component) with fragments |
| UI | Material Components, ConstraintLayout, ViewBinding / DataBinding, SwipeRefreshLayout, custom `View` drawn on a `Canvas` |
| Data | SQLite (`SQLiteOpenHelper`) for coins and users, SharedPreferences for the session and favourites |
| Networking | `HttpURLConnection` on worker threads with `Handler` callbacks, `org.json` parsing |
| Background | WorkManager, JobScheduler (`JobService`), notification channels and groups |
| Sensors | `SensorManager` accelerometer |

## Project structure

```
app/src/main/java/es/upm/etsiinf/dam/coinapp/
├── AsyncTask/          # Worker threads that call the CoinGecko API
├── database/           # SQLiteOpenHelpers + data-access classes (CoinDB, UserDB)
├── main/ui/ranking/    # Ranking list, adapter, ViewModel, coin detail screen
├── main/ui/magic/      # Accelerometer "magic" screen (BallView + ViewModel)
├── main/ui/profile/    # Profile, edit profile, change password
├── register/, ui/login # Register and login flows
├── services/           # JobScheduler jobs: price updates and notifications
├── modelos/            # Coin and User models
└── utils/              # Connectivity, dates, images, notifications, hashing
```

## How to run

1. Clone the repo and open it in Android Studio.
2. Let Gradle sync. The project uses the Gradle wrapper that is included in the repo.
3. Run the app on an emulator or device with Android 8.0 (API 26) or later.

No API key is needed, because the app uses CoinGecko's free public endpoints. Those endpoints have rate limits, so loading many pages very quickly may fail for a short while.

## What I would do differently today

- Use Retrofit/OkHttp + Room instead of hand-written `HttpURLConnection` and SQLite helpers.
- Keep Android `Context` and `View` objects out of ViewModels (some ViewModels currently hold them).
- Hash passwords with a salted key-derivation function (PBKDF2/Argon2) instead of plain SHA-256.
- Merge the duplicated login/register boilerplate and add real unit and UI tests.
- Migrate to Kotlin and Jetpack Compose, and update the target SDK.

## Credits

Market data from [CoinGecko](https://www.coingecko.com). This is a university project and is not financial advice.
