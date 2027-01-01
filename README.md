# CareRoute

CareRoute is a web and Android demonstration app for preparing planned hospital visits. It helps families and coordinators organise visit details, review missing steps and keep related notes and references together.

## Key Features

- Visit plans with dates, checklists, statuses and readiness indicators.
- A guided demo with fictional records and coordinator and patient views.
- Consultation notes, unsigned prescription drafts, patient visit briefs and follow-up tasks.
- A source-linked Pune directory and first-aid references.
- Local export and deletion controls, web downloads and Android sharing.
- Responsive themes, offline support and browser workflow tests.

CareRoute is a demonstration. Prescription drafts are unsigned and not valid for dispensing; the software does not recommend medicines or doses. It has no clinical validation or hospital partnership. Do not use it with real care records until the controls in the production plan are implemented and release checks are complete.

## Tech Stack

- **Web:** React, TypeScript, Vite
- **Android:** Capacitor, Android project, Capacitor Filesystem and Share plugins
- **Data:** local browser storage, a SQL migration in `drizzle/`, and a Worker API for the hosted visit planner
- **Testing:** Vitest and Playwright
- **PWA:** Vite PWA plugin

## Repository Structure

- `src/domain/` — visit graph, validation, readiness, operations and calendar export
- `src/demo/` — fictional records and local demo store
- `src/features/` — planner, knowledge, landing page, resources and themes
- `src/data/` — directory data and sourced health references
- `src/platform.ts` — browser downloads and Android file sharing
- `worker/` — hosted account and visit-planner endpoints
- `drizzle/` — SQL migration and schema metadata
- `android/` — native Capacitor project
- `tests/` — real-browser workflow tests
- `docs/` — user guide, source notes, release checks and production plan
- `scripts/` — site build and data utilities

## Local Setup & Scripts

Requires Node.js 24 and npm.

```sh
npm ci
npm run dev
```

Available scripts:

- `npm run dev` — start Vite on localhost
- `npm run build` — type-check and build the web app
- `npm run build:site` — build the web app and connected site package
- `npm run preview` — preview the build
- `npm test` — run Vitest
- `npm run test:e2e` — run Playwright browser tests
- `npm run android:sync` — build the web app and sync Capacitor Android assets

For Android builds, use JDK 21 and Android SDK platform 36 with build tools 36.0.0. Run `npm run android:sync`, then build from the `android/` project with Android Studio or Gradle. The generated APK is a debug build for evaluation, not a Play Store release.

## CI & Build Status

The initial **Check CareRoute** run on 17 November 2026 passed the web job and failed the Android job during Android SDK setup. Later **Check CareRoute** runs, including the 20 November run, passed both jobs. No application or workflow fix was made as part of this README update.

## Deployment & Limitations

The public demo is available at [waradasare11.github.io/careroute](https://waradasare11.github.io/careroute/). Its records are fictional. The hosted planner and the local demo have distinct storage and deployment requirements; see `docs/USER-GUIDE.md`, `docs/RELEASE.md` and `docs/PRODUCTION-PLAN.md`.

Hindi labels are a partial draft, not a reviewed translation. The app does not claim clinical validation, a hospital partnership or commercial results. Third-party code and fonts retain their own licences.

## Author

**Warad Amol Asare** — COEP Technological University, B.Tech. Electrical Engineering ('30)  
[LinkedIn](https://www.linkedin.com/in/warad-amol-asare) · [GitHub](https://github.com/waradasare11)
