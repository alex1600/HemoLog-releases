# HemoLog

Personal hemochromatosis phlebotomy & ferritin tracker for **Windows** and **Android** (Tauri v2 + React 19 + TypeScript + Vite + Tailwind v4). Offline-first with optional Supabase cloud sync. Bilingual FR / EN.

> HemoLog is a personal logbook, not a medical device. It does not replace advice from your physician.

## Features

- **Phlebotomy logger** — stopwatch, volume, practitioner, location, and real-photo arm puncture map.
- **Lab results** — ferritin, CST, hemoglobin, iron, hematocrit, MCV and custom markers; ECharts trend curve; local (offline) lab PDF auto-parser; PDF/photo vault.
- **Planner** — scheduled sessions, ordonnance (prescription) counter, pre-session checklist, `.ics` calendar export, reminders.
- **Doctor summary** — A4 PDF with ferritin chart, active prescription, labs and phlebotomy history.
- **Data portability** — CSV exports and full JSON backup / safe restore.
- **Offline-first** — local IndexedDB (Dexie), optional Supabase sync between PC and phone.

## Development

```bash
npm install
npm run dev          # web preview on http://localhost:1420
npm run build        # type-check + production bundle
npm run tauri dev    # desktop app
npm run tauri build  # desktop installers (.msi / .exe)
```

## Configuration

- Copy your Supabase credentials into `.env.local` (`VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`). This file is git-ignored and must never be committed. See [docs/SUPABASE_SETUP.md](docs/SUPABASE_SETUP.md).
- Android signing and 16 KB page alignment: see [docs/ANDROID_SIGNING.md](docs/ANDROID_SIGNING.md).

## Releases

CI (`.github/workflows/build.yml`) builds Windows installers and an Android APK on every push to `main`. Pushing a version tag also publishes a GitHub Release with all artifacts:

```bash
git tag v1.0.0
git push --tags
```

Set the `ANDROID_KEYSTORE_*` and `VITE_SUPABASE_*` repository secrets before tagging (tag builds fail if `ANDROID_KEYSTORE_BASE64` is missing, so a debug-signed APK is never published as a release).
