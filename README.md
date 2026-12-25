**English** | [Русский](README.ru.md)

<div align="center">

<img src="assets/readme-banner.png" alt="AIDOTA — voice-enabled AI coach for Dota 2" width="100%">

# AIDOTA

**Voice-enabled AI coach for Dota 2.** Astra and Jarvis use Game State Integration (GSI) to follow the match, provide targeted guidance, review past games, and help players learn from their first last hits through advanced timings.

[![License: MIT](https://img.shields.io/badge/license-MIT-a855f7.svg)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.10–3.15-38bdf8.svg)](requirements.txt)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-0ea5e9.svg)](#requirements)
[![Version](https://img.shields.io/badge/version-1.2.0-f59e0b.svg)](CHANGELOG.md)
[![UI: Minimalist Dark](https://img.shields.io/badge/ui-minimalist%20dark-6366f1.svg)](#features)

[Installation](#installation) · [Features](#features) · [Screenshots](#screenshots) · [Voice commands](#voice-commands) · [Development](#development) · [Installer build](#installer-build)

</div>

The current voice recognition model, coach personas, and many interface labels are Russian-language. English documentation does not imply that the app has been localized into English.

## Installation

1. Check [GitHub Releases](https://github.com/jimmysan98/aidotocoachtest/releases) for `AIDOTA_Setup.exe`, or build it using [docs/BUILD.md](docs/BUILD.md).
2. Run the installer. Administrator privileges are not required according to the project documentation. You can add a desktop shortcut and startup entry.
3. Launch AIDOTA. On first launch, it creates `config.json`; the compact Russian Vosk recognition model is included in the installer.
4. Under Settings («Настройки»), select the microphone, speakers, skill level and, optionally, an AI API key. The app also provides a fallback AI preset.
5. In Diagnostics («Диагностика»), connect Dota 2 via GSI («Подключить к Dota 2 (GSI)») and optionally add the app to Steam.

The installer is built without user-specific `config.json`. Credentials and settings must not be included in a distribution or committed.

## Screenshots

| Live match: hero, net worth, items and purchase advice |
|---|
| ![Live match and item recommendations](assets/screenshot-live-match.png) |

| Dashboard | AI chat |
|---|---|
| ![AIDOTA dashboard](assets/screenshot-dashboard.png) | ![AI chat](assets/screenshot-chat.png) |

| Settings and skill level |
|---|
| ![AIDOTA settings](assets/screenshot-settings.png) |

## Features

- **Context-aware coach:** tactical GSI briefing (stage, role, hero, gold, inventory, threats, power spikes, objectives and mistakes), relevant knowledge retrieval, tool-assisted reasoning and safeguards against hallucinations. The coach persona favors short, direct responses in Russian.
- **Four skill levels:** beginner, amateur, experienced and pro, with progressively deeper tactical explanations.
- **Hero and patch knowledge base:** the documented database covers 127 heroes and patches 7.36 / 7.37, including counter-items, counter-picks, synergies, skill builds, item timings and neutral objectives. Patch-specific information may become outdated.
- **Hybrid speech synthesis (HumanTTS):** Edge-TTS in-memory streaming (`ru-RU-DmitryNeural` / `ru-RU-SvetlanaNeural`), static phrase caching, priority queue, interruption for high-priority alerts, pronunciation dictionary for Dota terms and pre-recorded fillers. Includes offline and Piper/SAPI fallback paths and an RVC hook.
- **Voice input:** push-to-talk or open microphone using offline Russian Vosk recognition.
- **Game overlay:** translucent card with animations and listening indicator; hide/show with `Alt+Z`.
- **GSI context:** HTTP keep-alive, packet merging, snapshot caching, hero facets and active status/debuff tracking.
- **Match review:** OpenDota and AI for farming, KDA, item timings, benchmarks, build comparisons and advice.
- **Draft guidance:** hero recommendations and explanations for the opposing lineup and selected role.
- **Live HUD:** hero, level, gold, net worth, KDA, match time, inventory and ultimate cooldown via GSI.
- **Item recommendations:** suggested next purchase, its cost, gold still required and the reasons for choosing it.
- **Diagnostics:** microphone, audio, Vosk model, GSI ports, Dota 2 and API connectivity.
- **Rust/Python bridge:** can fall back to Python when a native accelerator is missing or incompatible, including Windows Bad Image cases.
- **Local memory:** stores coaching feedback and frequent mistakes across matches.
- **Minimalist dark interface:** SVG icons, high-DPI support, glass-like panels, animations and reduced-motion preference.

## Skill levels

| Level | Coaching style |
|---|---|
| Beginner | Explains terminology and suggests a simple step with a short reason. |
| Amateur | Balances explanations with tactical advice and timings. |
| Experienced | Focuses on power spikes, tempo, wards and smoke timings. |
| Pro | Covers draft windows, buyback economy, objective control and decisions in depth. |

## Requirements

| Component | Purpose |
|---|---|
| Windows 10 / 11 | Overlay, SAPI, global hotkeys, WebView2 |
| Dota 2 + Steam | Match integration via GSI |
| Internet | Online voices, OpenDota and cloud AI |
| AI API key (DeepSeek / OpenRouter / Groq / OpenAI / Gemini) or Ollama | AI coaching and match review; a fallback preset is available |
| Python 3.10–3.15 | Source development and building |
| Vosk `vosk-model-small-ru-0.22` (~87 MB) | Offline speech recognition, included in installer |

## Voice commands

Use the coach's name (**Астра** or **Джарвис**). The following Russian examples reflect the current voice interface.

| Phrase | Action |
|---|---|
| «Астра привет» / «Джарвис, ты тут?» | Greeting and connection check |
| «Что такое БКБ?» / «Объясни, что значит байбек» | Explain terminology |
| «Что купить на пуджа» / «Сборка на сфа» | Build, skills and tactics |
| «Что купить дальше» | Suggest next item |
| «Кого мне пикнуть» | Hero suggestions |
| «Разбор матча» / «Последний матч» | Review past match via OpenDota and AI |
| «Мои ошибки» | Analyze the current match from GSI |
| «Совет» / «Как играть» / «Ситуация» | Evaluate current game |
| «Драфт» / «Кого банить» | Draft guidance |
| «Мета» / «Топ героев» | Meta information |
| «Статус» / «Что по игре» | Time, score, hero, KDA, items, objectives |
| «Я мид» / «Я тройка» | Change playing role |
| «Скрой окно» / «Покажи окно» | Hide/show overlay |
| «Настройки» | Settings |
| «Замолчи» / «Стоп» / «Включи голос» | Turn speech output off/on |
| «Выход» / «Пока» | Exit |

## Hotkeys

| Key | Action |
|---|---|
| `Alt+Z` | Hide/show the game overlay (configurable) |
| `V` | Hold to speak (configurable) |
| Minimize / Settings buttons | Minimize the overlay or open settings |

## Architecture

| Path | Purpose |
|---|---|
| `main.py`, `run.bat` | Entry point and Windows launcher |
| `build_exe.py`, `installer.iss`, `AIDOTA.spec` | PyInstaller and Inno Setup packaging |
| `config.example.json`, `default_preset.json` | Example and default configuration |
| `aidota/gui_app.py`, `web_app.py`, `web/` | Desktop window, bridge and web dashboard |
| `aidota/app.py`, `beginner.py`, `coach.py`, `coach_brain.py`, `coach_memory.py` | Orchestration, skill levels, provider logic, context and local memory |
| `aidota/meta_db.py`, `commands.py`, `context.py`, `gsi.py`, `live_advice.py` | Hero knowledge, parser, match context and item advice |
| `aidota/hotkeys.py`, `overlay.py`, `tts.py`, `audio.py`, `rust_bridge.py` | Hotkeys, overlay, speech and optional native acceleration |
| `aidota/config.py`, `doctor.py`, `settings_gui.py`, `windows_icon.py`, `logging_setup.py` | Configuration, diagnostics and Windows integration |
| `aidota/dota_api.py`, `dota_install.py`, `skills/`, `roles.py`, `heroes.py`, `vision.py` | Game integration, timers, roles and hero lookup |
| `data/`, `hero_icons/`, `assets/`, `tests/` | Fixtures, assets, screenshots and tests |
| [docs/BUILD.md](docs/BUILD.md) | Build and release instructions |

## Development

```bat
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements-dev.txt
.venv\Scripts\python.exe main.py
.venv\Scripts\python.exe main.py --text
.venv\Scripts\python.exe main.py --doctor
.venv\Scripts\python.exe main.py --doctor --online
.venv\Scripts\python.exe main.py --install-gsi
.venv\Scripts\python.exe main.py --add-to-steam
.venv\Scripts\python.exe main.py --fetch-icons
.venv\Scripts\python.exe main.py --update-data
.venv\Scripts\python.exe clean_project.py
```

### Tests and quality

```bat
.venv\Scripts\python.exe -m unittest discover -s tests -t .
```

The source README records a 731-test suite (one skipped) and Windows CI with Python 3.12/3.13. See the current [Actions results](https://github.com/jimmysan98/aidotocoachtest/actions) for actual run status. Tests include native bridge, GSI, item recommendations, TTS, web API, Windows integration, coach, metadata and release readiness. They use fixtures and mock sessions without live network calls.

### Installer build

```bat
.venv\Scripts\python.exe build_exe.py
```

The script builds `dist\AIDOTA\AIDOTA.exe`, includes the Vosk model and runs Inno Setup (`installer.iss`) to generate `AIDOTA_Setup.exe`. The version comes from `aidota/__init__.py`. See [docs/BUILD.md](docs/BUILD.md).

## Configuration and privacy

- `config.json` is created at first launch from `default_preset.json`; see `config.example.json`.
- API keys are stored locally, obfuscated on saving, and not included in the repository or installer. Never commit your own keys.
- Coaching memory (`data/coach_memory.json`) and player profile (`data/player_profile.json`) are local files.
- Knowledge base and timers work offline; internet access is needed for neural online voices, OpenDota and cloud AI.

## Troubleshooting

| Problem | What to check |
|---|---|
| No speech output | Select the output device and check Edge-TTS connectivity; offline SAPI is available. |
| Coach cannot see match | Run GSI setup in Diagnostics, restart Dota 2 and check `-gamestateintegration` in Steam launch options. |
| Hero recognition fails | Use borderless windowed mode; exclusive fullscreen may block capture. |
| Speech recognition fails | The compact Vosk model is bundled. The larger `vosk-model-ru-0.22` can be installed through the app. |
| AI key errors | Update the key or select a fallback preset in Settings. |
| Bad Image 0xc0e90002 (aidota_rust.dll) | Version 1.2.0 documents a Python fallback and suppression of critical loader dialogs. |
| Development cache cleanup | Run `.venv\Scripts\python.exe clean_project.py` to remove caches, logs and temporary build files and optimize hero icons. |

## License and acknowledgments

MIT — [LICENSE](LICENSE). Third-party components are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Dota 2 and related materials are trademarks of Valve Corporation; this project is not affiliated with Valve. Thanks to [OpenDota](https://www.opendota.com/), [Vosk](https://alphacephei.com/vosk/), [Edge TTS](https://github.com/rany2/edge-tts) and [CustomTkinter](https://github.com/TomSchimansky/CustomTkinter).

If this project is useful to you, feedback and GitHub stars are welcome.
