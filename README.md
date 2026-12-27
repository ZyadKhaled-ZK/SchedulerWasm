<div align="center">
  <img src="docs/assets/banner.webp" alt="إدارة الدروس — Blazor WebAssembly PWA: light planner layout with the real weekly schedule and dashboard screenshots on a navy desk" width="100%">
</div>

<h1 align="center">إدارة الدروس · SchedulerWasm</h1>

<p align="center">
  <b>A .NET 9 Blazor WebAssembly PWA for private tutors: students, weekly and one-time lessons, an RTL Arabic dashboard, a weekly timetable and automatic clash detection — all stored in the browser, no server or account.</b>
</p>

<p align="center">
  <img alt=".NET 9" src="https://img.shields.io/badge/.NET-9-141a36?style=flat-square&logo=dotnet&logoColor=white">
  <img alt="Blazor WebAssembly" src="https://img.shields.io/badge/Blazor-WebAssembly-0d6efd?style=flat-square">
  <img alt="PWA" src="https://img.shields.io/badge/PWA-installable-198754?style=flat-square">
  <img alt="RTL Arabic" src="https://img.shields.io/badge/UI-RTL%20Arabic-ffc107?style=flat-square">
  <img alt="Backend" src="https://img.shields.io/badge/backend-none%20(offline)-e6ebf6?style=flat-square">
  <a href="https://zyadkhaled-zk.github.io/SchedulerWasm/"><img alt="Live demo" src="https://img.shields.io/badge/demo-live-0d6efd?style=flat-square"></a>
</p>

---

## الأسبوع في لمحة

| اليوم | الصفحة | الوظيفة |
|---|---|---|
| **الأحد** | `/` — لوحة التحكم | 4 stat cards (students, weekly lessons, today's lessons, conflicts) + today's table + quick actions |
| **الإثنين** | `/students` | List, add, edit, delete students (`/students/add`, `/students/edit/{id}`) |
| **الثلاثاء** | `/lessons` | List, add, edit, delete lessons — weekly or one-time (`/lessons/add`, `/lessons/edit/{id}`) |
| **الأربعاء** | `/schedule` | Weekly timetable, 08:00 – 21:00 × Saturday → Friday, one column per day |
| **الخميس** | `/calendar` | Week-by-week cards, previous / today / next navigation, detailed table |
| **الجمعة** | `/conflicts` | Every overlap between weekly lessons with the number of clashing minutes |

## Table of Contents

- [Overview](#overview)
- [Screenshots](#screenshots)
- [Features](#features)
- [How It Works](#how-it-works)
- [Pages & Routes](#pages--routes)
- [Quick Start](#quick-start)
- [Deployment](#deployment)
- [Testing & Verification](#testing--verification)
- [Honest Limits](#honest-limits)
- [Roadmap](#roadmap)
- [Author](#author)

## Overview

`SchedulerWasm` is a single Blazor WebAssembly client app (`SchedulerWasm.Client`, .NET 9, `Microsoft.AspNetCore.Components.WebAssembly 9.0.17`) for a tutor who runs lessons for a handful of students. Everything is local to the browser:

- **Students** — name, phone and notes. Deleting a student also deletes their lessons.
- **Lessons** — subject, student, type (`أسبوعي` weekly / `مرة واحدة` one-time), day of week, optional specific date, start time, duration in minutes and notes.
- **Persistence** — the whole state is serialised to `localStorage` under the key `scheduler_data` (students, lessons and the next-id counters) after every change.
- **Seed data** — on first launch the app creates 3 students and 5 weekly lessons. Three of those lessons deliberately overlap on Sunday so the conflict screens have something to show immediately.
- **Clash detection** — for every pair of weekly lessons on the same day, intervals `[start, start + duration)` are compared; an overlap of more than 0 minutes becomes a `Conflict` with the overlapping minutes, and the clashing lessons are highlighted on the schedule, calendar, lessons list and dashboard.

## Screenshots

Real Chromium captures of the published Blazor app served under `/SchedulerWasm/`, using the seeded sample data (the names are sample data: أحمد محمد، فاطمة علي، خالد عبدالله).

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="docs/screenshots/dashboard.webp"><img src="docs/screenshots/dashboard.webp" alt="RTL Arabic dashboard: 3 students, 5 weekly lessons, 3 lessons today, 2 conflicts, a red conflict alert, today's lessons table and quick actions"></a><br>
      <sub><b>Dashboard</b> — stat cards, conflict alert, today's lessons and quick actions.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="docs/screenshots/weekly-schedule.webp"><img src="docs/screenshots/weekly-schedule.webp" alt="Weekly timetable from 8:00 to 21:00 with coloured lesson blocks, conflict badges and a colour key"></a><br>
      <sub><b>Weekly timetable</b> — Saturday → Friday columns, today highlighted, conflicts badged.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="docs/screenshots/conflicts.webp"><img src="docs/screenshots/conflicts.webp" alt="Conflict page listing two clashes: رياضيات vs كيمياء 30 minutes overlap, and عربي vs كيمياء 30 minutes overlap"></a><br>
      <sub><b>Conflicts</b> — both seeded clashes with the overlapping pair and minutes.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="docs/screenshots/calendar.webp"><img src="docs/screenshots/calendar.webp" alt="Weekly calendar cards for each day with lesson badges and a detailed list below"></a><br>
      <sub><b>Calendar</b> — week cards, previous / today / next buttons and the detailed list.</sub>
    </td>
  </tr>
  <tr>
    <td width="34%" valign="top">
      <a href="docs/screenshots/mobile-dashboard.webp"><img src="docs/screenshots/mobile-dashboard.webp" alt="Dashboard at 390 px width with a hamburger toggle for the sidebar"></a><br>
      <sub><b>390 px mobile</b> — sidebar collapses behind a hamburger button.</sub>
    </td>
    <td width="66%" valign="top">
      The screenshots were taken after two small UI fixes: the <code>bootstrap-icons</code> font file now lives in <code>css/fonts/</code> where <code>bootstrap-icons.min.css</code> expects it (previously every icon rendered as an empty box), and <code>index.html</code> links <code>icon-192.png</code> as the favicon.
    </td>
  </tr>
</table>

## Features

- **Arabic RTL interface** — `<html lang="ar" dir="rtl">`, Bootstrap 5 grid and cards, all labels in Arabic.
- **Full CRUD for students and lessons** — separate add/edit forms with validation attributes, delete buttons with confirmation-free removal (see limits).
- **Two lesson types** — weekly (day of week) and one-time (specific date); both are stored and listed, only weekly lessons appear in the timetable/calendar.
- **Automatic conflict detection** — O(n²) pairwise check over weekly lessons, reported in minutes.
- **Six views** — dashboard, students, lessons, weekly timetable, weekly calendar, conflicts.
- **Offline PWA** — `manifest.json`, 9 PNG/SVG icon sizes, `sw.js` precaching the shell, assets and icons; registered from `index.html`.
- **No backend, no API keys, no database** — static files only, so it deploys to GitHub Pages.
- **Accessible colour coding** — each student gets a colour from a fixed palette, shown as a key under the timetable.

## How It Works

```text
Browser (Blazor WASM, .NET 9)
   │
   ├── Pages/*.razor        dashboard · students · lessons · schedule · calendar · conflicts · forms
   ├── DataService.cs       List<Student>, List<Lesson>, LoadAsync/SaveAsync → localStorage["scheduler_data"]
   │                        Add/Update/Delete + DetectConflicts() + GetStudentName()
   ├── Models.cs            Student, Lesson, LessonType (Weekly | OneTime), Conflict
   └── wwwroot/             index.html, app.css, bootstrap, bootstrap-icons, manifest.json, sw.js, icons
```

- **Startup:** `Program.cs` registers `DataService` as scoped; each page injects it and calls `LoadAsync()`, which reads `localStorage` once, or seeds sample data and saves it.
- **Conflict rule:**
  ```
  for each pair (a, b) of weekly lessons:
      same DayOfWeek and startA < endB and startB < endA
      → Conflict { A, B, OverlapMinutes = overlapEnd - overlapStart }
  ```
- **Schedule grid:** 14 hourly rows (08:00–21:00) × 7 day columns; a lesson is placed in every hour cell its interval touches, so a 09:30–10:30 lesson appears under both 9:00 and 10:00. Today's column gets a highlight class.
- **Storage shape:** `{ Students: [...], Lessons: [...], NextStudentId: n, NextLessonId: n }`.

## Pages & Routes

| Route | Component | Notes |
|---|---|---|
| `/` | `Home.razor` | Stat cards, conflict alert, today's weekly lessons, quick actions |
| `/students` | `Students.razor` | Table of students with lesson counts, edit/delete, add button |
| `/students/add`, `/students/edit/{Id:int}` | `StudentForm.razor` | Name, phone, notes |
| `/lessons` | `Lessons.razor` | Table with type badge, day, time, duration, conflict highlight |
| `/lessons/add`, `/lessons/edit/{Id:int}` | `LessonForm.razor` | Subject, student, type, day/date, start time, duration, notes |
| `/schedule` | `Schedule.razor` | Weekly grid + colour key |
| `/calendar` | `Calendar.razor` | Week cards (Sunday start), prev/today/next, detail table |
| `/conflicts` | `Conflicts.razor` | Clash cards or an "all clear" state |

All routes are relative to `<base href="/SchedulerWasm/" />`.

## Quick Start

Requires the **.NET 9 SDK** (built and published with SDK 9.0.315).

The published build is a static site whose `index.html` has `<base href="/SchedulerWasm/" />`, so it has to be served under that path. The flow below is the one that was tested:

```bash
git clone https://github.com/ZyadKhaled-ZK/SchedulerWasm.git
cd SchedulerWasm

dotnet publish SchedulerWasm.Client/SchedulerWasm.Client.csproj -c Release -o release \
  -p:RestoreSources="https://api.nuget.org/v3/index.json"

# Serve release/wwwroot under /SchedulerWasm/ with any static server, e.g.:
mkdir -p site/SchedulerWasm && cp -r release/wwwroot/. site/SchedulerWasm/
cd site && python -m http.server 8080
# open http://127.0.0.1:8080/SchedulerWasm/
```

> The `RestoreSources` flag works around a machine-level NuGet source (`Microsoft Visual Studio Offline Packages`) that points at a folder which may not exist on every machine; on a healthy setup plain `dotnet publish` is enough. `dotnet run --project SchedulerWasm.Client` is not documented here because the default dev host serves at `/` while this project's base path is `/SchedulerWasm/`.

**Live demo:** <https://zyadkhaled-zk.github.io/SchedulerWasm/> (GitHub Pages, deployed by `.github/workflows/deploy.yml`).

## Deployment

`.github/workflows/deploy.yml` runs on every push to `master`:

1. `dotnet publish SchedulerWasm.Client/SchedulerWasm.Client.csproj -c Release -o release --nologo`
2. Copies `release/wwwroot/index.html` to `release/wwwroot/404.html` so GitHub Pages can serve deep links such as `/SchedulerWasm/schedule` on refresh (Blazor's client-side router takes over from there).
3. Uploads `release/wwwroot` as the Pages artifact and deploys it.

The `<base href="/SchedulerWasm/" />` in `index.html` matches the project-page URL (`https://<user>.github.io/SchedulerWasm/`). For a user site or custom domain, change that one line.

## Testing & Verification

- **Build:** `dotnet publish … -c Release` succeeds with .NET SDK 9.0.315 (the publish step is also the build step in the deploy workflow).
- **Browser check:** the published output was served locally at `/SchedulerWasm/` and walked through in headless Chromium at 1440×900 and 390×844 — dashboard → schedule → calendar → conflicts → lessons → students, with zero console errors after the icon-font fix, and no horizontal overflow at 390 px.
- **Not automated:** there is no test project (no xUnit/bUnit) in the repository yet. The conflict algorithm in `DataService.DetectConflicts()` is only verified through the seeded sample (2 conflicts: رياضيات × كيمياء 30 min, عربي × كيمياء 30 min).

## Honest Limits

- **Data lives in one browser profile.** Clearing site data, using another browser or device, or opening a private window means starting from the seed again. There is no export/import, no sync and no account.
- **No authentication or roles.** Anyone with the browser gets full edit rights; that is fine for a personal tutor tool, not for a shared machine.
- **No undo or confirmation dialogs.** Deleting a student immediately removes the student and all their lessons from `localStorage`.
- **Conflicts are only computed between weekly lessons.** One-time lessons (specific date) are stored and listed on `/lessons` but are not placed on the timetable, calendar or conflict check.
- **The conflict check ignores dates and holidays** — two weekly lessons that clash on Sunday are flagged every week, even if one is only for a short period.
- **The timetable places lessons in every hour cell they touch**, so a 09:30–10:30 lesson is drawn twice (under 9:00 and 10:00) rather than as a positioned block.
- **No unit or component tests, no CI test job** — CI only builds and deploys.
- **The one-time dates are not shown as a calendar month**; `/calendar` is a week list, not a month grid.
- **Service worker updates can lag** — `sw.js` uses a fixed `CACHE_NAME = 'scheduler-v2'`; bump it when changing assets.
- **No license file** in the repository.

## Roadmap

- [ ] Add a bUnit/xUnit test project for `DetectConflicts`, CRUD in `DataService`, and form validation.
- [ ] Add JSON export/import (and optional IndexedDB) so data moves between devices.
- [ ] Position lesson blocks by real start/end time instead of placing them in every touched hour cell.
- [ ] Include one-time lessons on the calendar and in conflict checks using their specific date.
- [ ] Add delete confirmation and an undo toast.
- [ ] Optional Arabic/English toggle and a dark theme.

## Author

**Zyad Khaled** — [@ZyadKhaled-ZK](https://github.com/ZyadKhaled-ZK) · [Portfolio](https://zyadkhaled-zk.github.io/portfolio)

Built as a .NET 9 Blazor WebAssembly practice project: an offline-first, RTL-first planner that a tutor can open on a phone and use without a server.
