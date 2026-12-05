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
