# StudyForge

Turn lecture notes into flashcards, practise with spaced repetition and work through legal hypotheticals. StudyForge runs on Windows 10 and 11.

[Download a Windows build](https://github.com/wenbinio/studyforge/releases/tag/latest)

| Download | Choose this if you want |
| --- | --- |
| **StudyForge.exe** | The full desktop app with interleaved practice |
| **StudyForge_v2.exe** | A streamlined desktop app with a first-run setup wizard |

Run the downloaded executable directly. Both versions bundle Python. The Android prototype is frozen and available as source in [studyforge_flutter](studyforge_flutter/).

## Repository contents

### `study_app/` — Full-Featured Version
The complete production-ready version with PyInstaller build support:
- Download pre-built `.exe` from [Releases](../../releases) — no Python needed
- Build standalone Windows `.exe` with `build.bat` via PyInstaller
- Comprehensive feature set including interleaved practice
- Detailed documentation
- See [study_app/README.md](study_app/README.md) for complete setup instructions

### `study_app_v2/` — Streamlined Version  
A simplified version with first-run setup wizard:
- Download pre-built `.exe` from [Releases](../../releases) — no Python needed
- `StudyForge.bat` for running from source (auto-downloads Python if needed)
- Build your own `.exe` with `build.bat` via PyInstaller
- In-app configuration via setup wizard and Settings tab
- See [study_app_v2/README.md](study_app_v2/README.md) for quick start guide

### `studyforge_flutter/` — Flutter Rebuild (Mobile Track)
A Flutter rewrite in a separate top-level folder for Android/iOS delivery:
- Native Flutter UI with all major StudyForge modules as tabs
- SQLite local-first data layer and SM-2 scheduling logic ported to Dart
- Android APK build support via `flutter build apk`
- See [studyforge_flutter/README.md](studyforge_flutter/README.md) for setup and build instructions

## Key Features

- **Pomodoro Timer** — Configurable work/break intervals with session tracking
- **Flashcards + SRS** — Anki-style spaced repetition using SM-2 algorithm
- **Active Recall Quiz** — AI-generated quiz questions from lecture notes
- **Notes Manager** — Import and manage `.txt`, `.md`, `.pdf`, `.docx` files with rich markdown editing, preview, and focus mode
- **Essays** — Essay writing with rubric upload and AI grading
- **Hypotheticals** — AI-generated legal hypothetical scenarios from your notes
- **Class Participation** — AI-generated discussion questions for class prep
- **Claude AI Integration** — Auto-generate flashcards, quizzes, and explanations
- **Dashboard** — Daily stats, streak tracking, review forecasts

## Quick Start

### Option 1: Download Pre-Built App (Recommended)
1. Go to [Releases](../../releases)
2. Download `StudyForge.exe` or `StudyForge_v2.exe`
3. Double-click to run — that's it!

### Option 2: Run from Source (with auto Python setup)
```bash
cd study_app_v2
StudyForge.bat
```
> If Python isn't installed, the launcher will offer to download a portable copy automatically.

### Option 3: Run from Source (manual)
```bash
cd study_app
pip install -r requirements.txt
python main.py
```

## Building the .exe Yourself

Both versions include build scripts that produce standalone `.exe` files via PyInstaller:

```bash
cd study_app    # or study_app_v2
build.bat
```

## Build and release policy

Pull requests and manual runs build both Windows variants for testing. A successful push to `main` updates the **Latest Build** pre-release. A push of a `v*` tag creates a versioned release. Both release paths require both executables.

The separate [Android workflow](.github/workflows/android.yml) runs on manual request only. Its APK is a workflow artifact. Windows releases are independent of the Android build.

## Requirements

- Windows 10 or 11 for the desktop downloads
- Python 3.10 or newer for development
- A provider API key for AI features
