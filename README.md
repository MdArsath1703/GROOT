# G R O O T

### A cross-platform personal AI assistant that hears, sees, speaks and operates your computer.

**Created and maintained by [Md_Arsath](https://github.com/MdArsath1703)**

---

## What is G R O O T?

G R O O T is a real-time voice assistant for Windows, macOS and Linux. It listens to you, answers in a natural voice, watches your screen when you ask, and controls your computer through tools — opening apps, managing windows, browsing the web, handling files, setting reminders, running routines and far more.

It runs on the Gemini Live API for native audio streaming, and it can also run fully local or through any OpenAI-compatible provider if you prefer your data to stay on your machine.

---

## Features

- **Real-time voice** — low-latency spoken conversation, with microphone device selection, echo protection and optional wake word.
- **Living HUD** — a modern animated interface with the Arc Core centrepiece, panels, dock and an Appearance panel for colours, motion and layout.
- **Computer control** — open applications by name, move/snap/minimise/close windows, control the browser, type, click, capture the screen and run system commands.
- **Tools** — file operations, web search, weather, YouTube playback, reminders, messaging, flight lookup, game updates and more.
- **Background tasks** — long work such as research and drafting runs in the background and reports progress on screen.
- **Deep research** — plans questions, gathers evidence, verifies quotes in code and produces a report.
- **Routines** — one engine for briefings, check-ins, news watch and reminders, with quiet hours.
- **Goals** — multi-step plans persisted to disk: the assistant marks each step, tracks progress and checks before calling a goal finished.
- **Lessons** — short notes about mistakes, successes and preferences are saved and reused in future work.
- **Memory** — remembers facts, preferences, projects, relationships and past sessions; can forget specific facts on request.
- **Plugins** — drop a single `.py` file into `plugins/` and it is enabled automatically next launch.
- **Phone dashboard** — a secured local web dashboard for checking in from your phone.
- **Face Lock & PIN** — optional camera lock screen that keeps the computer locked until it recognises you, with a PIN fallback.
- **Choice of engine** — Gemini Live, local models (Ollama / LM Studio / any OpenAI-compatible endpoint), Whisper speech recognition, Piper / system / ElevenLabs voices.
- **Cross-platform** — Windows, macOS and Linux, with platform-appropriate setup and graceful fallbacks.

---

## Installation

### Option 1 — Run with `GROOT.exe` (easiest)

All you need is **Python 3.13 or newer** installed from [python.org](https://www.python.org/downloads/) (tick **"Add python.exe to PATH"** during installation).

Go to [Releases]

1. Download or clone this repository, keeping `GROOT.exe` in the same folder as `main.py`.
2. Double-click **`GROOT.exe`**.
3. **First launch:** `GROOT.exe` automatically finds Python, creates a private `.venv` folder, runs `setup.py` in a console window to install the required dependencies, and then opens GROOT. The first setup needs an internet connection and can take a few minutes.
4. **Every launch after that:** setup is skipped and `GROOT.exe` opens GROOT straight away. (If an update changes `requirements.txt`, setup runs one more time automatically.)

### Option 2 — Run from source

```bash
git clone https://github.com/MdArsath1703/GROOT.git
cd GROOT
python setup.py
python main.py
```

`setup.py` installs only the dependencies needed for your operating system and checks your Python version up front. You can also install manually:

```bash
pip install -r requirements.txt
python main.py
```

On first launch, enter your API key (or configure a local engine that needs none).

---

## Requirements

| Requirement | Details |
| --- | --- |
| **OS** | Windows 10/11, macOS or Linux |
| **Python** | 3.13 or newer (3.11–3.12 also work) |
| **Microphone & speakers** | Required for voice interaction |
| **API key** | A Gemini API key for the Gemini engine; a fully local setup needs no key |
| **GPU** | Not required — UI, speech recognition and neural voices run on CPU |
| **Linux** | Full features on X11; Wayland restricts desktop automation and the app says so |
| **macOS** | Accessibility and Screen Recording permissions needed for automation and screen capture |
| **Webcam** *(optional)* | Only for camera plugins; models ship in `models/` |
| **Wake word** *(optional)* | One-click local install from inside the app |

---

## Project Structure

```
GROOT/
├── main.py              # Core loop: session, audio I/O, tool dispatch
├── ui.py                # GrootUI facade passed to tools and plugins
├── gui/                 # HUD, panels, overlays, themes and animations
├── core/                # Tasks, routines, goals, lessons, memory, providers glue
├── actions/             # Built-in tools (browser, desktop, files, weather, ...)
├── agents/              # Background agent instructions (Markdown)
├── providers/           # Optional engine adapters: LLM, STT, TTS
├── plugins/             # Drop-in plugins, auto-enabled
├── dashboard/           # Phone dashboard (local web UI)
├── models/              # Bundled face/hand detection models
├── locales/             # Interface translations
├── tests/               # Unit and smoke tests
├── check.py             # Run the full test suite
└── setup.py             # OS-aware installer
```

---

## Testing

```bash
python check.py
```

This runs the unit and smoke tests (goals, lessons, memory, imports, action discovery and more).

---

## Privacy & Your Data

Everything stays on your computer. There is no telemetry, no account and no G R O O T server.

- `config/api_keys.json` stores your API key and settings locally (plaintext — treat it like a password file).
- Memory files under `memory/`, logs, dashboards certificates and local runtime state are excluded from git via `.gitignore`.
- With the Gemini engine, voice audio streams to Google while a session is open. Choose a local engine and nothing leaves your machine.

---

## License

Copyright (c) 2026 Md_Arsath. Licensed under [Creative Commons BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) — personal and non-commercial use. See `LICENSE` for the full text.
