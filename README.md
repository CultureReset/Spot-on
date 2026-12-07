# Spot-on

**What it is.** A demonstration recreation of the SpotOn restaurant point-of-sale merchant dashboard, in two parts: a Next.js 15 web dashboard (React 19, Tailwind 4, TypeScript) and a native Android app (Kotlin, Jetpack Compose, Material 3). The authors state it is an independent design recreation, not affiliated with SpotOn Transact, LLC.

**What it does.** The web app has a four-step login (email, password, verification code, location) and 17 operator sections (Dashboard, Sales, Reporting, Orders, Menus, Team & labor, Reservations, Customers, Loyalty, Campaigns, Reviews, Online ordering, Gift cards, Statements, Devices, Dashboard users, Settings). The Android app has 33 screens covering the same sections. Both run entirely on seeded mock data. There is no backend, no API call and no real payment or order system.

**Status: design demo / snapshot, not a working product.** Four commits by Matthew Johnson on 2026-08-30, all on the same day. The README says the web app builds and every page was checked at three widths, and the Android app has 38 tests. I did not run any of that. The default branch is `claude/spot-on-dashboard-recreation-wki85d`. `main` holds only the initial commit (`.gitignore` and a short README).

## Where it fits

Standalone. It is a third-party-product look-alike (a POS merchant dashboard) and does not use the Ghost box, Paperclip, approvals, CyberCheck or GCR. The closest link in the product line is conceptual: restaurant operator screens like those that Gulf Coast Radar businesses might see. Nothing in the files connects them.

## How it works

1. **Web.** `app/layout.tsx` sets the Poppins font and wraps the app in `SessionProvider` (`lib/session.tsx`). It holds the user, chosen location and date range, saved in `localStorage` under `spoton.session.v1`. `app/login/page.tsx` runs the four steps. Any email works via "Use the demo account", any password of 6 or more characters, and a "Fill demo code" button.
2. `app/(dash)/layout.tsx` is an auth guard and the responsive shell (`components/shell/`: `Sidebar`, `TopBar`, `MobileNav`, `Logo`, `icons`). `lib/nav.ts` defines the navigation: six groups, 17 pages, and four mobile tabs.
3. Each `app/(dash)/<section>/page.tsx` renders its section from `lib/data.ts`. That file generates every figure from a seeded PRNG (mulberry32, seed 20260830) and a fixed "today" of 2026-08-30, so server and client output match. UI building blocks are in `components/ui/index.tsx` (Card, Stat, Button, Table, Tabs, Drawer, Toggle and so on). Charts are hand-written SVG in `components/charts/index.tsx` with no chart library.
4. **Android.** `MainActivity.kt` hosts `nav/SpotOnApp.kt` (a NavHost) with `nav/Destinations.kt`. `data/MockData.kt` is a Kotlin port of `lib/data.ts` with the same seed, so both apps show the same restaurant. `data/AppState.kt` holds session state. `ui/components/` has `Charts.kt` (Compose Canvas), `Common.kt` and `Shell.kt`. `ui/screens/` has `Login`, `Home`, `Sales`, `Orders`, `Menus`, `Team`, `Guests`, `Marketing`, `Operations`, `Business` and `Settings`. `ui/theme/` has the brand colors, type and Material 3 theme.

## What's inside

| Path | What it holds |
| --- | --- |
| `README.md` | Overview, design tokens, information architecture and verification claims for the web app. |
| `package.json`, `package-lock.json`, `next.config.mjs`, `postcss.config.mjs`, `tsconfig.json` | Web build config. Runtime dependencies are only `next` 15.1.6, `react` and `react-dom` 19.0.0. Scripts: `dev`, `build`, `start`, `lint`. |
| `app/` | `layout.tsx`, `globals.css` (design tokens), `icon.svg`, `login/page.tsx`, and `(dash)/` with `layout.tsx`, the home page and 16 section pages. |
| `components/` | `shell/` (5 files), `ui/index.tsx`, `charts/index.tsx`. |
| `lib/` | `data.ts` (668 lines of seeded mock data), `session.tsx`, `nav.ts`, `format.ts`. |
| `android/` | Gradle project: `build.gradle.kts`, `settings.gradle.kts`, `gradle.properties`, `gradle/libs.versions.toml` (Kotlin 2.0.21, AGP 8.7.3, Compose BOM 2024.12.01, Roborazzi), `README.md`, and `app/` with the manifest, 26 Kotlin files, 4 Poppins font files, icons and resources. Package `com.spoton.merchant`, min SDK 26, target SDK 35. |
| `android/app/src/test/` | `NavigationSmokeTest.kt` and `ScreenshotTest.kt` (Robolectric and Roborazzi, rendering each screen to PNG). |

## Run / deploy

```bash
# web
npm install
npm run dev            # http://localhost:3000, then use the demo account
npm run build && npm start

# android
cd android
echo "sdk.dir=/path/to/android-sdk" > local.properties
./gradlew assembleDebug
./gradlew testDebugUnitTest
```

No env vars, no ports other than 3000, no Docker, CI or hosting config. The Android instructions call `./gradlew`, but no Gradle wrapper (`gradlew`, `gradle-wrapper.jar`) is committed, so a local `gradle` install is needed.

## Last month

Nothing. No commits since 2026-11-07. The history is four commits on 2026-08-30 by Matthew Johnson: recreate the web dashboard, initial commit, add the Android app, and a merge of the baseline into the dashboard branch. A branch `claude/repo-code-analysis-y4n1k7` adds a README commit (2026-09-30) that I did not read in full.

## Gaps and risks

- Mock data only. Nothing is connected to a POS, payments, or a database, and the login accepts any credentials.
- It imitates a commercial product's look and name. The README includes a non-affiliation note, but check trademark and branding before publishing it.
- No Gradle wrapper committed. No lint or test setup for the web app.
- Unrelated to the product line. A candidate to archive.
- No secrets found.
