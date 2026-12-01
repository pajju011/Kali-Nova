# Kali-Nova

[![Version](https://img.shields.io/badge/Version-1.3.1-00f0ff.svg)](debian/changelog)
[![Platform](https://img.shields.io/badge/Platform-Kali%20Linux-blue.svg)](https://www.kali.org/)
[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![GUI Framework](https://img.shields.io/badge/GUI-PyQt6-green.svg)](https://www.riverbankcomputing.com/software/pyqt/)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)

**Kali-Nova** is a PyQt6 desktop security control center for ethical penetration testing and vulnerability assessment workflows on **Kali Linux**. It unifies raw command-line security tools into a guided, multi-panel workspace with real-time telemetry streaming, inter-tool artifact handoffs, an offline-capable Softmax ML Scenario Advisor, a multi-provider AI Copilot for CVSS scoring and code remediation, animated network topology radar visualization, SQLite history persistence, and multi-format audit reporting.

> Detailed internal module notes and contributor guidelines are also available in [kalinova/README.md](kalinova/README.md) and [.agents/AGENTS.md](kalinova/.agents/AGENTS.md).

---

## Table of Contents

- [Key Features](#key-features)
- [Tech Stack](#tech-stack)
- [Integrated Security Tools](#integrated-security-tools)
- [Architecture & System Overview](#architecture--system-overview)
  - [Directory Structure](#directory-structure)
  - [Runtime & Data Flow](#runtime--data-flow)
  - [ML Scenario Advisor & AI Copilot](#ml-scenario-advisor--ai-copilot)
  - [Database Schema](#database-schema)
- [Prerequisites](#prerequisites)
- [Quick Start & Installation](#quick-start--installation)
  - [1. One-Line Automated Installer (Kali Linux)](#1-one-line-automated-installer-kali-linux)
  - [2. Official APT Repository (Kali Linux)](#2-official-apt-repository-kali-linux)
  - [3. Build & Install `.deb` Package from Source](#3-build--install-deb-package-from-source)
  - [4. Windows Quick Launch](#4-windows-quick-launch)
  - [5. Local Development Setup (Virtual Environment)](#5-local-development-setup-virtual-environment)
- [Configuration & Environment Variables](#configuration--environment-variables)
  - [User-Isolated Storage Paths (v1.3.1+)](#user-isolated-storage-paths-v131)
  - [Environment Variables Reference](#environment-variables-reference)
- [Usage, Modes & Shortcuts](#usage-modes--shortcuts)
- [Testing](#testing)
- [Research Documentation & Figures](#research-documentation--figures)
- [Maintainer Packaging & APT Publishing](#maintainer-packaging--apt-publishing)
- [Troubleshooting](#troubleshooting)
- [Ethical Use & Disclaimer](#ethical-use--disclaimer)
- [Authors & Contributors](#authors--contributors)
- [License](#license)

---

## Key Features

- **27 Integrated Security Tool Panels**: Structured GUI forms with flag helpers, browse dialogs, and input validation across Reconnaissance & Forensics, Web Testing, Authentication & Hash Analysis, and Network / Wireless / SSL auditing.
- **Non-Blocking Execution & Simulation Fallback**: `CommandThread` (`QThread`, `shell=False`) streams subprocess output live into multi-tab terminal consoles, supports interactive `stdin` forwarding, and enters an automatic Simulation Mode when a CLI binary is absent locally (for Windows demos or offline testing).
- **Automated Inter-Tool Pipeline Handoff**: `PipelineManager` parses raw stdout via regex extractors to propagate discovered hosts, open ports, URLs, parameterized endpoints, emails, and hashes into `AppState` for downstream tools.
- **ML Scenario Advisor**: A zero-dependency, pure-Python Softmax ensemble (`core/ml/model_engine.py`) evaluates 44 state features in `<1 ms` on CPU to recommend the next security tool, confidence score, flags, and target.
- **Multi-Provider AI Copilot & Remediation Engine**: Supports **Google Gemini API**, **OpenAI API**, **Ollama** (local offline), and an offline **Heuristic Rules** fallback that assesses CVSS v3 severity and synthesizes concrete Python and Node.js remediation snippets.
- **Live Cyber HUD & 20 FPS Topology Radar**: Dashboard with composite risk gauge, port status chips, next-step cards, and an animated concentric `NetworkTopologyWidget` sweep.
- **Privilege Elevation Management**: Automatic root detection and configurable `pkexec` (PolicyKit) or `sudo` escalation for raw-socket and wireless monitor-mode tools.
- **Persistent SQLite History & Dossier Exports**: Stores scan telemetry and AI chat history in `kalinova.db`, with **Markdown (`.md`)** and **HTML (`.html`)** audit dossier exports from `ReportsPage` plus ReportLab **PDF** generation via `ReportGenerator`.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Language** | Python 3.10+ |
| **Desktop GUI** | PyQt6 (`PyQt6`, `PyQt6.QtSvg` SVG icon rendering) |
| **ML & Decision Logic** | Pure-Python Softmax Ensemble (`scenario_model.json`) + Deterministic CVSS Rules |
| **LLM Integrations** | Google Gemini API, OpenAI API, Local Ollama (`localhost:11434`), Offline Heuristic Fallback |
| **Persistence** | SQLite 3 (`kalinova.db`), XDG / AppData JSON config (`config.json`) |
| **Reporting & Assets** | ReportLab (PDF), native HTML/Markdown dossier exporters, Pillow, Pygments |
| **Testing** | `pytest` / `unittest` (headless-compatible via `QT_QPA_PLATFORM=offscreen`) |
| **Packaging** | Debian `.deb` (`dpkg-deb`), static APT repository (`apt-repo/`), GitHub Pages CI (`.github/workflows/deploy-apt.yml`) |

---

## Integrated Security Tools

Tool modules are organized strictly by category inside [`kalinova/ui/`](kalinova/ui/):

| Category | UI Module | Integrated Tools |
| :--- | :--- | :--- |
| **Reconnaissance & Forensics** | [`ui/recon_page.py`](kalinova/ui/recon_page.py) | **Nmap** (with `PortAdvisorWidget` scan profiles), **Whois**, **theHarvester**, **Metagoofil**, **Amass**, **Photon**, **Autopsy** |
| **Web Testing** | [`ui/web_page.py`](kalinova/ui/web_page.py) | **Nikto**, **SQLmap**, **Gobuster**, **Wfuzz**, **WhatWeb** |
| **Authentication & Hashes** | [`ui/auth_page.py`](kalinova/ui/auth_page.py) | **Hydra**, **Ncrack**, **John the Ripper**, **Hashcat**, **Hash Identifier**, **HashID** |
| **Network, Wireless & SSL/TLS** | [`ui/network_page.py`](kalinova/ui/network_page.py) | **Netcat**, **Wireshark**, **Wifite**, **Wash**, **Reaver**, **Sparrow-WiFi**, **SSLScan**, **SSLyze**, **TLSSLed** |

---

## Architecture & System Overview

![Kali-Nova System Architecture](docs/figures/system_architecture.png)

### Directory Structure

```text
Kali-Nova/
├── .github/workflows/
│   └── deploy-apt.yml              # GitHub Actions deployment for GitHub Pages APT repo
├── apt-repo/                       # Signed static APT repository (Packages, Release, InRelease, pool/)
├── debian/                         # Debian packaging metadata (changelog, control, copyright, rules)
├── docs/
│   ├── figure_generators/          # Matplotlib B&W and color diagram generator scripts
│   ├── figures/                    # 35 publication-ready PNG figures (160 DPI)
│   ├── ieee_conference_paper.md    # IEEE conference specification manuscript (Markdown)
│   └── ieee_conference_paper.tex   # IEEE conference paper (LaTeX source)
├── Kali-Nova-Figures-Folder/       # Synchronized copy of all 35 publication PNG figures
├── kalinova/
│   ├── main.py                     # PyQt6 entry point (launches MainWindow maximized)
│   ├── config.py                   # Per-user config loader/saver & API key resolution
│   ├── requirements.txt            # Python runtime & test dependencies
│   ├── README.md                   # Internal developer & AI collaboration guide
│   ├── core/
│   │   ├── ml/
│   │   │   ├── models/
│   │   │   │   └── scenario_model.json # Exported Softmax ensemble weights (6,000 samples, 44 features)
│   │   │   ├── training/
│   │   │   │   ├── generate_dataset.py # Synthetic pentest state generator
│   │   │   │   └── train_model.py      # Offline gradient-descent Softmax trainer
│   │   │   ├── feature_extractor.py    # Encodes AppState into normalized 44-dim vector
│   │   │   ├── ml_advisor.py           # Next-step recommendation & confidence calibrator
│   │   │   └── model_engine.py         # Zero-dependency Softmax forward-pass inference engine
│   │   ├── ai_copilot.py           # Gemini/OpenAI/Ollama/Heuristic copilot & CVSS diagnostics
│   │   ├── app_state.py            # Global AppState singleton & pipeline artifact registry
│   │   ├── database.py             # SQLite persistence layer (scans & ai_chat_history)
│   │   ├── executor.py             # Async CommandThread subprocess runner & parser
│   │   ├── log_manager.py          # Daily session stdout/command file logger
│   │   ├── pipeline_manager.py     # Cross-tool regex artifact extraction & target handoff
│   │   ├── port_advisor.py         # Curated port profiles (FAST_TRIAGE, WEB_SERVICES, etc.)
│   │   ├── port_parser.py          # Open-port parser helper
│   │   ├── report_generator.py     # ReportLab PDF assessment report builder
│   │   ├── risk_engine.py          # Dynamic port + event risk calculator (LOW/MEDIUM/HIGH)
│   │   ├── suggestion_engine.py    # Combines MLAdvisor, PortAdvisor, and event alerts
│   │   ├── system_utils.py         # Root checks, pkexec/sudo wrapping, NIC & wordlist discovery
│   │   └── tool_guide.py           # Input regex validators & per-tool CLI flag guides
│   ├── resources/                  # SVG tool/navigation icons & brand logo (kalinova.svg)
│   ├── tests/                      # Automated pytest/unittest suite (8 modules, 95 tests)
│   └── ui/
│       ├── components/             # Reusable widgets (next_step_card, port_advisor_widget, tool_helper_widget)
│       ├── ai_copilot_drawer.py    # Sliding Markdown-rendered AI assistant sidebar
│       ├── auth_page.py            # Authentication & hash cracking deck
│       ├── console.py              # Live output console & interactive stdin bar
│       ├── dashboard_page.py       # Cyber HUD, risk gauge, port chips & radar container
│       ├── icon_manager.py         # SVG icon cache & resolution helpers
│       ├── main_window.py          # TopBar, Sidebar, Workspace splitter, tabs & shortcuts
│       ├── network_page.py         # Network, wireless & SSL/TLS tools deck
│       ├── recon_page.py           # Reconnaissance & forensics deck
│       ├── reports_page.py         # Scan dossier viewer, MD/HTML exporter & session delete
│       ├── settings_page.py        # AI provider, API key, mode & elevation configuration
│       ├── sidebar.py              # Left navigation panel
│       ├── tool_icon_button.py     # Interactive tool selection cards
│       ├── tool_template.py        # Base scrollable form & execution card builder
│       ├── topbar.py               # Header bar, mode selector, output & risk controls
│       ├── topology_widget.py      # 20 FPS QPainter radar sweep & monitored-port visualizer
│       ├── web_page.py             # Web testing deck
│       └── workspace.py            # QStackedWidget page router
├── build_deb.sh                    # Builds kalinova_1.3.1_all.deb (supports --install)
├── generate_chapter4_figures.py    # Generates 9 empirical Chapter 4 PNG figures & syncs docs
├── install_kali.sh                 # Automated 5-step Kali Linux system installer
├── kalinova.desktop                # Linux desktop menu launcher entry
├── optimize_figures.py             # PNG optimizer & paper figure alias helper
├── run.bat                         # Windows Command Prompt quick launcher
├── run_windows.ps1                 # Windows PowerShell quick launcher
├── update_apt_repo.sh              # Builds .deb, regenerates APT indices & GPG-signs Release
└── LICENSE                         # GNU General Public License v3.0
```

### Runtime & Data Flow

1. **Initialization**: [`kalinova/main.py`](kalinova/main.py) initializes `DatabaseManager` (creating `kalinova.db` tables on import), starts `QApplication`, and opens `MainWindow` maximized.
2. **Command Construction**: Selecting a tool card in [`Workspace`](kalinova/ui/workspace.py) validates inputs via `ToolGuide` and emits the constructed command string to `MainWindow`.
3. **Privilege & Execution**: `CommandThread` ([`core/executor.py`](kalinova/core/executor.py)) checks `system_utils.wrap_with_privilege_escalation()` if elevated privileges are required, logs the command via `LogManager`, and executes with `subprocess.Popen(..., shell=False)` (or Simulation Mode if the binary is not installed).
4. **Telemetry & Artifact Handoff**: Live stdout streams to the active `Console` tab in real time while `PipelineManager` and `PortParser` populate `app_state.open_ports`, `app_state.events`, and `app_state.pipeline_artifacts`.
5. **Scoring, ML Advice & Persistence**: `RiskEngine` recomputes the threat score, `SuggestionEngine` queries `MLAdvisor` for next-step tool directives, `NetworkTopologyWidget` animates active port nodes on the dashboard radar, and `DatabaseManager.save_scan()` persists the completed session to SQLite.
6. **Diagnostics & Reporting**: Analysts can inspect historical dossiers, request real-time or LLM-backed remediations in `AICopilotDrawer` / `ReportsPage`, and export formatted **Markdown**, **HTML**, or **PDF** audit artifacts.

### ML Scenario Advisor & AI Copilot

- **ML Scenario Advisor (`core/ml/`)**:
  - `FeatureExtractor` encodes `AppState` into **44 normalized features** (20 common port flags, 8 security events, 10 one-hot `last_tool` indicators, plus 6 risk/artifact signals).
  - `MLModelEngine` runs a pure-Python Softmax dot-product forward pass using [`scenario_model.json`](kalinova/core/ml/models/scenario_model.json) (trained on **6,000 synthetic scenarios** across **10 classes**: `nmap`, `nikto`, `gobuster`, `sqlmap`, `hydra`, `sslscan`, `whois`, `theharvester`, `john`, `remediate`) with zero runtime ML library overhead.
  - To retrain and re-export model weights locally:
    ```bash
    cd kalinova
    python3 -m core.ml.training.train_model
    ```
- **AI Copilot (`core/ai_copilot.py`)**:
  - Supports **Google Gemini** (`gemini-2.0-flash` default), **OpenAI** (`gpt-4o-mini` suggested), local **Ollama** (`http://localhost:11434`, `llama3:8b`), and an **offline Heuristic Rules engine**.
  - If a cloud API key is missing or a network error occurs, `AICopilot.query_llm()` gracefully falls back to the offline heuristic advisory engine rather than failing silently.

### Database Schema

Stored in `kalinova.db` via [`core/database.py`](kalinova/core/database.py):

```text
scans
├── id           INTEGER PRIMARY KEY AUTOINCREMENT
├── target       TEXT NOT NULL
├── tool_name    TEXT NOT NULL
├── command      TEXT NOT NULL
├── stdout       TEXT NOT NULL
├── parsed_ports TEXT NOT NULL
├── risk_score   INTEGER NOT NULL
├── threat_level TEXT NOT NULL
└── timestamp    TEXT NOT NULL

ai_chat_history
├── id           INTEGER PRIMARY KEY AUTOINCREMENT
├── role         TEXT NOT NULL
├── message      TEXT NOT NULL
└── timestamp    TEXT NOT NULL
```

---

## Prerequisites

- **Target OS**: Kali Linux (recommended for full native security tool execution) or Windows 10/11 (GUI & simulation testing)
- **Python**: Python `3.10+`
- **Python Libraries** (see [`kalinova/requirements.txt`](kalinova/requirements.txt)):
  - `PyQt6==6.11.0`, `PyQt6-Qt6==6.11.1`, `PyQt6_sip==13.12.0`
  - `reportlab==5.0.0`, `pillow==12.3.0`, `Pygments==2.20.0`
  - `pytest==9.1.1` (for running the test suite)
- **System / Security Binaries** (recommended on Kali Linux):
  - `polkitd`, `pkexec` (for GUI privilege prompts)
  - `nmap`, `sqlmap`, `nikto`, `hydra`, `gobuster`, `wifite`, `john`, `hashcat`, `wireshark`, plus optional tools (`whois`, `theharvester`, `metagoofil`, `amass`, `photon`, `autopsy`, `wfuzz`, `whatweb`, `ncrack`, `hashid`, `netcat`, `wash`, `reaver`, `sparrow-wifi`, `sslscan`, `sslyze`, `tlssled`)

---

## Quick Start & Installation

### 1. One-Line Automated Installer (Kali Linux)

Installs APT dependencies, clones the repository, deploys application files to `/usr/share/kalinova`, creates the `/usr/bin/kalinova` launcher, and registers the desktop entry and SVG icon:

```bash
curl -sSL https://raw.githubusercontent.com/pajju011/Kali-Nova/main/install_kali.sh | bash
```

*Or with `wget`:*

```bash
wget -qO- https://raw.githubusercontent.com/pajju011/Kali-Nova/main/install_kali.sh | bash
```

Launch after installation:

```bash
kalinova
```

---

### 2. Official APT Repository (Kali Linux)

Install and receive updates directly from the GitHub Pages APT repository:

```bash
# 1. Import the Kali-Nova archive signing key
curl -fsSL https://pajju011.github.io/Kali-Nova/kalinova-archive-keyring.asc | sudo tee /etc/apt/trusted.gpg.d/kalinova.asc > /dev/null

# 2. Add the APT repository source
echo "deb https://pajju011.github.io/Kali-Nova/ stable main" | sudo tee /etc/apt/sources.list.d/kalinova.list

# 3. Update package index and install
sudo apt update
sudo apt install -y kalinova
```

Launch from any terminal with `kalinova` or from the desktop menu under **Security / Penetration Testing**.

---

### 3. Build & Install `.deb` Package from Source

```bash
git clone https://github.com/pajju011/Kali-Nova.git
cd Kali-Nova
chmod +x build_deb.sh
./build_deb.sh --install
```

To build `kalinova_1.3.1_all.deb` without installing immediately, omit `--install` and later run:

```bash
sudo apt install ./kalinova_1.3.1_all.deb
```

---

### 4. Windows Quick Launch

Windows setups automatically detect `kalinova/venv/Scripts/python.exe` if present, or fall back to system `python`:

- Double-click [`run.bat`](run.bat), or
- Run from PowerShell:
  ```powershell
  .\run_windows.ps1
  ```

> **Note:** On systems without Kali CLI tools in `PATH`, `CommandThread` automatically runs missing tools in Simulation Mode so UI workflows, telemetry parsing, topology radar updates, and AI Copilot diagnostics remain interactive.

---

### 5. Local Development Setup (Virtual Environment)

```bash
# 1. Clone the repository and enter the package root
git clone https://github.com/pajju011/Kali-Nova.git
cd Kali-Nova/kalinova

# 2. Create and activate a virtual environment
python3 -m venv venv
source venv/bin/activate       # Linux / macOS
# or: venv\Scripts\activate    # Windows

# 3. Install Python dependencies
pip install -r requirements.txt

# 4. Run the test suite
pytest tests/

# 5. Launch Kali-Nova
python3 main.py
```

---

## Configuration & Environment Variables

Settings can be configured in the **Settings** view (`ui/settings_page.py`) or by editing the per-user JSON configuration file directly.

### User-Isolated Storage Paths (v1.3.1+)

When installed system-wide at `/usr/share/kalinova`, runtime artifacts are written strictly to user-writable XDG / Windows AppData locations to prevent `PermissionError`:

| Artifact | Linux Default | Windows Default |
| :--- | :--- | :--- |
| **Config (`config.json`)** | `$XDG_CONFIG_HOME/kalinova/config.json` (`~/.config/kalinova/config.json`) | `%APPDATA%\kalinova\config.json` |
| **SQLite DB (`kalinova.db`)** | `$XDG_DATA_HOME/kalinova/kalinova.db` (`~/.local/share/kalinova/kalinova.db`) | `%LOCALAPPDATA%\kalinova\kalinova.db` |
| **Session Logs** | `$XDG_DATA_HOME/kalinova/logs/YYYY-MM-DD_session.txt` | `%LOCALAPPDATA%\kalinova\logs\YYYY-MM-DD_session.txt` |
| **PDF Reports** | `$XDG_DATA_HOME/kalinova/reports/YYYY-MM-DD_HH-MM_report.pdf` | `%LOCALAPPDATA%\kalinova\reports\YYYY-MM-DD_HH-MM_report.pdf` |

Default keys in `config.json` ([`kalinova/config.py`](kalinova/config.py)):

```json
{
    "ai_provider": "gemini",
    "api_key": "",
    "model": "gemini-2.0-flash",
    "ollama_url": "http://localhost:11434",
    "app_mode": "Professional",
    "auto_elevate_root": true,
    "elevation_method": "auto"
}
```

### Environment Variables Reference

| Variable | Description | Default / Example |
| :--- | :--- | :--- |
| `GEMINI_API_KEY` / `GOOGLE_API_KEY` | Fallback API key when `ai_provider` is `"gemini"` and `api_key` is blank in Settings | `""` |
| `OPENAI_API_KEY` | Fallback API key when `ai_provider` is `"openai"` and `api_key` is blank in Settings | `""` |
| `KALINOVA_DB_PATH` | Override SQLite database file path | User data dir (`kalinova.db`) |
| `KALINOVA_LOG_DIR` | Override session log output directory | User data dir (`logs/`) |
| `KALINOVA_REPORT_DIR` | Override ReportLab PDF export directory | User data dir (`reports/`) |
| `QT_QPA_PLATFORM` | Set to `offscreen` for headless GUI test runs in CI/SSH environments | Auto-detected by Qt |

---

## Usage, Modes & Shortcuts

- **Execution Modes**:
  - Switch between **Beginner** and **Expert** in the `TopBar` dropdown (or **Beginner** / **Professional** in **Settings**). For example, `Beginner` mode locks out potentially disruptive scans such as Nmap Aggressive (`-A`).
- **Privilege Escalation**:
  - Configured in **Settings** (`auto`, `pkexec`, `sudo`, `none`). Tools requiring raw sockets or monitor mode (e.g., `nmap -sS/-sU/-O`, `wifite`, `wash`, `reaver`, `wireshark`, privileged `netcat` listeners) automatically prompt via PolicyKit (`pkexec`) or `sudo` on Linux.
- **Keyboard Shortcuts** ([`ui/main_window.py`](kalinova/ui/main_window.py)):
  - `F9` or `Ctrl+O` — Toggle the side **Tool Output** multi-tab console panel
  - `F11` — Toggle Full Screen / Maximized window mode
  - `Esc` — Exit Full Screen mode

---

## Testing

The automated test suite lives in [`kalinova/tests/`](kalinova/tests/) and covers **95 test cases** across 8 test modules:

| Test File | Coverage Focus | Tests |
| :--- | :--- | :---: |
| `test_ai_integration.py` | Config resolution, env fallback, Gemini/Heuristic routing, chat persistence | 10 |
| `test_executor_behavior.py` | Async subprocess command flow, port/event parsing, risk updates | 4 |
| `test_interactive_executor.py` | Interactive `stdin` forwarding and process control | 4 |
| `test_main_window_behavior.py` | Navigation, output tabs, AI drawer, splitter & window shortcuts | 11 |
| `test_ml_scenario_advisor.py` | Feature extraction, Softmax inference, pipeline handoff, MLAdvisor | 13 |
| `test_professional_suite.py` | Report generation, tool advice & professional suite flows | 4 |
| `test_system_utils.py` | Privilege checks, `pkexec`/`sudo` wrapping, NIC & wordlist discovery | 8 |
| `test_tool_ui_behavior.py` | Command generation & input validation across UI tool panels | 41 |

Run the entire suite headlessly:

```bash
cd kalinova
QT_QPA_PLATFORM=offscreen pytest tests/ -v
```

On Windows PowerShell (also useful in restricted/sandboxed environments by isolating DB/AppData to temp):

```powershell
cd kalinova
$env:QT_QPA_PLATFORM = "offscreen"
$env:KALINOVA_DB_PATH = "$env:TEMP\kalinova_test.db"
$env:APPDATA = $env:TEMP
$env:LOCALAPPDATA = $env:TEMP
pytest tests/ -v
```

---

## Research Documentation & Figures

The repository includes academic documentation and publication-ready architecture/results diagrams:

- **Manuscripts**: [`docs/ieee_conference_paper.md`](docs/ieee_conference_paper.md) and [`docs/ieee_conference_paper.tex`](docs/ieee_conference_paper.tex)
- **Generated Figures (35 PNGs, 160 DPI)**: [`docs/figures/`](docs/figures/) and synchronized [`Kali-Nova-Figures-Folder/`](Kali-Nova-Figures-Folder/)
- **Regenerate All Clean B&W Figures**:

```bash
python3 docs/figure_generators/generate_bw_figures_part1.py
python3 docs/figure_generators/generate_bw_figures_part2.py
python3 docs/figure_generators/generate_bw_figures_part3.py
python3 generate_chapter4_figures.py
python3 optimize_figures.py
```

---

## Maintainer Packaging & APT Publishing

To package a new release and publish it to the GitHub Pages APT repository (`apt-repo/`):

1. Update `PKG_VERSION` in [`build_deb.sh`](build_deb.sh) and add an entry to [`debian/changelog`](debian/changelog).
2. Rebuild the `.deb`, refresh `Packages` / `Packages.gz` / `Release`, and GPG-sign `InRelease` & `Release.gpg`:
   ```bash
   chmod +x update_apt_repo.sh
   ./update_apt_repo.sh
   ```
3. Commit and push `apt-repo/` to `main` — [`.github/workflows/deploy-apt.yml`](.github/workflows/deploy-apt.yml) automatically deploys `./apt-repo` to GitHub Pages.

---

## Troubleshooting

- **Qt display plugin error over SSH or CI (`Could not load the Qt platform plugin "xcb"`)**:
  Run tests or headless verification with `QT_QPA_PLATFORM=offscreen`. For GUI sessions on Linux, ensure `DISPLAY` is exported and `python3-pyqt6` + `python3-pyqt6.qtsvg` are installed.
- **`PermissionError` or `unable to open database file`**:
  Verify write permissions to `~/.local/share/kalinova` / `~/.config/kalinova` (Linux) or `%LOCALAPPDATA%\kalinova` / `%APPDATA%\kalinova` (Windows), or set `KALINOVA_DB_PATH`, `KALINOVA_LOG_DIR`, and `KALINOVA_REPORT_DIR` explicitly.
- **AI Copilot shows missing API key warning**:
  Choose your provider in **Settings**, paste an API key or export `GEMINI_API_KEY` / `OPENAI_API_KEY`, or switch to **Ollama (Local Offline)** / **Heuristic Rules (Offline)** for air-gapped usage.
- **Permission denied for SYN scans or wireless tools (`nmap -sS`, `wifite`, `wash`, `reaver`)**:
  Install `polkitd` and `pkexec`, and ensure **Privilege Escalation** is not set to `Disabled (Direct Execution)` in **Settings**.

---

## Ethical Use & Disclaimer

Kali-Nova is intended strictly for **authorized security assessments, academic research, and educational penetration testing**. Do not execute scans or exploitation modules against hosts or networks for which you do not hold explicit, documented authorization. The authors assume no liability for misuse.

---

## Authors & Contributors

- **Shravyashree M S**
- **Pooja**
- **Shreyank**
- **Prajwal R Poojary**

---

## License

Copyright (C) 2026 Shravyashree M S, Pooja, Shreyank, Prajwal R Poojary.

This project is licensed under the **GNU General Public License v3.0** — see [LICENSE](LICENSE) for full details.
