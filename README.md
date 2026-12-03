<p align="center">
  <img src="assets/showcase/cover.png" alt="Little Hafiz: Quran memorisation for children" width="100%">
</p>

<h1 align="center">Little Hafiz · الحافظ الصغير</h1>

<p align="center">
  Quran memorisation for children: listen, repeat, record, play, and let parents follow the progress.<br>
  One Flutter codebase for Android, iOS and the web.
</p>

<p align="center">
  <img alt="Flutter" src="https://img.shields.io/badge/Flutter_3.29-02569B?logo=flutter&logoColor=white">
  <img alt="Dart" src="https://img.shields.io/badge/Dart_3.7-0175C2?logo=dart&logoColor=white">
  <img alt="Platforms" src="https://img.shields.io/badge/platforms-Android%20%7C%20iOS%20%7C%20Web-22a6c9">
  <img alt="Arabic RTL" src="https://img.shields.io/badge/UI-Arabic_RTL-904d13">
  <img alt="PWA" src="https://img.shields.io/badge/web-PWA-5A0FC8">
</p>

---

## Overview

Little Hafiz turns Quran memorisation into a path a child can see. Surahs are laid out as cards in the order children usually learn them, Al-Fatiha first and then the short surahs from the end of the Quran (114, 113, 112 …). Each surah unlocks when the one before it is memorised and passed, and earns up to three stars.

A child reads and listens verse by verse, repeats, records their own recitation, and plays three games built from the surahs they know. Parents unlock a PIN-protected area to see the stars and memorised surahs, listen to their child's recordings, and adjust the reading style and reciter.

The whole interface is in Arabic, right to left.

## Key features

- **Memorisation path**: surah cards from Al-Fatiha onwards, locked until earned, with up to three stars each and running totals of stars and three-star surahs.
- **Reading and listening**: the full Mushaf text for all 114 surahs (from the offline `quran` package), verse-by-verse playback with highlighting, repeat counts, and a "memorised" badge on surahs the child has passed.
- **Listen and repeat**: a searchable list of every surah with its verse count.
- **Recitation recording**: the child records a surah and the recording is kept for the parent to review.
- **Three games**, each played on surahs the child chooses:
  - **Memory game** (لعبة الذاكرة): match verse pairs, with attempts and pairs counters.
  - **Verse order** (ترتيب الآيات): drag a surah's shuffled verses back into order and check.
  - **Pick the answer** (اختر الإجابة): which verse comes next, multiple choice.
- **Parent mode** behind a 4-digit PIN: progress tracking (stars, memorised surahs, recordings), display settings (reading style, reciter, dark mode, animations) and PIN change.
- **Rewards**: confetti, stars and a trophy count as surahs are completed.

## Visual showcase

> The captures run the web build with a realistic learner's progress, loaded through the app's own `shared_preferences`: Al-Fatiha and surahs 114–108 memorised and passed, 107–106 unlocked, 21 stars and 5 three-star surahs. The app is phone-first; the desktop captures show the same layouts at 1440px.

### Walkthrough videos

| Desktop | Mobile |
| :---: | :---: |
| [▶ Desktop walkthrough (45s)](assets/showcase/demo-desktop.mp4) | [▶ Mobile walkthrough (44s)](assets/showcase/demo-mobile.mp4) |
| Home → memorisation path → a memorised surah → games → quiz → parent PIN → progress | Same flow on a 390×844 phone |

### Child screens

| Screen | Mobile (390×844) | Desktop (1440×900) |
| --- | :---: | :---: |
| **Home** | <img src="assets/showcase/mobile-home.png" width="180"> | <img src="assets/showcase/desktop-home.png" width="420"> |
| **Memorisation path** | <img src="assets/showcase/mobile-memorize-path.png" width="180"> | <img src="assets/showcase/desktop-memorize-path.png" width="420"> |
| **A memorised surah** | <img src="assets/showcase/mobile-memorized-surah.png" width="180"> | <img src="assets/showcase/desktop-memorized-surah.png" width="420"> |
| **Listen and repeat: surah list** | <img src="assets/showcase/mobile-listen-surah-list.png" width="180"> | <img src="assets/showcase/desktop-listen-surah-list.png" width="420"> |
| **Reading: Al-Baqara** | <img src="assets/showcase/mobile-listen-reading.png" width="180"> | <img src="assets/showcase/desktop-listen-reading.png" width="420"> |
| **Games** | <img src="assets/showcase/mobile-games.png" width="180"> | <img src="assets/showcase/desktop-games.png" width="420"> |
| **Memory game** | <img src="assets/showcase/mobile-game-memory.png" width="180"> | <img src="assets/showcase/desktop-game-memory.png" width="420"> |
| **Verse order** | <img src="assets/showcase/mobile-game-verse-order.png" width="180"> | <img src="assets/showcase/desktop-game-verse-order.png" width="420"> |
| **Pick the answer** | <img src="assets/showcase/mobile-game-quiz.png" width="180"> | <img src="assets/showcase/desktop-game-quiz.png" width="420"> |

### Parent screens

| Screen | Mobile (390×844) | Desktop (1440×900) |
| --- | :---: | :---: |
| **PIN** | <img src="assets/showcase/mobile-parent-pin.png" width="180"> | <img src="assets/showcase/desktop-parent-pin.png" width="420"> |
| **Parent mode** | <img src="assets/showcase/mobile-parent-mode.png" width="180"> | <img src="assets/showcase/desktop-parent-mode.png" width="420"> |
| **Progress tracking** | <img src="assets/showcase/mobile-parent-progress.png" width="180"> | <img src="assets/showcase/desktop-parent-progress.png" width="420"> |
| **Display settings** | <img src="assets/showcase/mobile-display-settings.png" width="180"> | <img src="assets/showcase/desktop-display-settings.png" width="420"> |

## Tech stack

| Concern | Choice |
| --- | --- |
| Framework | Flutter 3.29, Dart 3.7, Material 3, Arabic locale only |
| Quran text | [`quran`](https://pub.dev/packages/quran) (offline text and metadata for all 114 surahs) |
| Audio | `just_audio` + `just_audio_background` for recitation; verse timings in `assets/audio/timings.json` |
| Recording | `record`, `permission_handler`, `path_provider` |
| State and storage | `provider` (theme), `shared_preferences` (progress, stars, PIN, settings) |
| UI | `google_fonts`, `flutter_svg`, `confetti`, `delayed_display`, native splash and launcher icons |

## Getting started

> [!IMPORTANT]
> Use **Flutter 3.29.x**. On Flutter 3.32 and later the app does not compile: `CardTheme` must become `CardThemeData` in `lib/main.dart`, and `google_fonts` 6.2.1 no longer builds. The committed `pubspec.lock` matches 3.29.

### With Flutter 3.29 installed

```bash
git clone https://github.com/tellihatem/Little_Haffiz.git
cd Little_Haffiz
flutter pub get
flutter run              # an attached Android or iOS device
flutter run -d chrome    # the web version
```

### With Docker (no local Flutter)

Build the web version with the matching SDK, then serve it:

```bash
docker run --rm -v "$PWD":/app -w /app ghcr.io/cirruslabs/flutter:3.29.3 \
  bash -c "flutter pub get && flutter build web --release"
python3 -m http.server 8080 --directory build/web
```

Then open <http://localhost:8080>. On a fresh install there is no PIN yet: parent mode opens directly, and the PIN is set from there (تغيير الرمز السري). After that, parent mode asks for it every time.

### Platform notes

- **Recordings are a mobile feature.** They are saved as `.m4a` files on the device and listed from the file system, which a browser doesn't have, so the web build shows "no recordings yet".
- The web build ships a manifest (`web/manifest.json`) and Flutter's generated service worker, so it can be installed as a PWA.

## Project structure

```
lib/
├── main.dart                         # App, theme, Arabic locale
├── main_screen.dart                  # Home: memorise, listen, games, parent mode
├── hifz_screen.dart                  # The memorisation path
├── surah_selection_screen.dart       # Listen and repeat: all surahs
├── surah_reading_screen.dart         # Reading, playback, repeat, record
├── screens/surah_recording_test_screen.dart
├── games/                            # Memory game, verse ordering, quiz
├── parent_control_screen.dart        # Parent mode (behind the PIN)
├── parent_progress_screen.dart       # Stars, memorised surahs, recordings
├── widgets/                          # Surah cards, PIN dialog, settings
├── providers/theme_provider.dart
└── services/shared_prefs_service.dart
assets/
├── audio/timings.json                # Verse timings for playback
├── background/ cards/ games/ hafiz/ logo/ font/
└── showcase/                         # Screenshots, videos and cover for this README
```

---

<p align="center">Built by <a href="https://thodz.com">THODZ SOLUTIONS</a> · case study: <a href="https://thodz.com/en/work/little-hafiz">thodz.com/en/work/little-hafiz</a></p>
