<div align="center">

# 🔴 ASTRA AI

**Desktop-Assistent für lokale Sprachmodelle.**

Die Desktop-App streamt Antworten von einem lokalen [Ollama](https://ollama.ai)-Server und speichert Chatverläufe und Erinnerungen in SQLite. Die optionale Websuche übermittelt Suchbegriffe an einen Suchdienst. Die Updateprüfung fragt die GitHub Releases ab.

[![Python 3.13+](https://img.shields.io/badge/Python-3.13+-blue?logo=python&logoColor=white)](https://python.org)
[![Tests](https://github.com/Voyeger12/Astra_KI/actions/workflows/python-tests.yml/badge.svg)](https://github.com/Voyeger12/Astra_KI/actions/workflows/python-tests.yml)
[![Security](https://img.shields.io/badge/Security-CodeQL-brightgreen?logo=github-actions&logoColor=white)](https://github.com/Voyeger12/Astra_KI/security/code-scanning)
[![PyQt6](https://img.shields.io/badge/UI-PyQt6-green?logo=qt)](https://pypi.org/project/PyQt6/)
[![Ollama](https://img.shields.io/badge/LLM-Ollama-black?logo=ollama)](https://ollama.ai)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

</div>

---

## ✨ Features

| Feature | Beschreibung |
|---------|-------------|
| 🚀 **Streaming-Antworten** | Text erscheint in Echtzeit, Chunk für Chunk |
| 🧠 **Langzeitgedächtnis** | Merkt sich Namen, Vorlieben, Fakten über `[MERKEN:]`-Tags |
| 🔍 **Internet-Suche** | DuckDuckGo-Integration für aktuelle Infos (Wetter, News, etc.) |
| 🎮 **Auto GPU-Erkennung** | Erkennt Grafikhardware und leitet einen möglichen Ollama-Backend-Typ ab |
| 💬 **Multi-Chat** | Mehrere Chat-Sitzungen mit getrennten Verläufen |
| ✏️ **Chat-Umbenennung** | Doppelklick oder F2 zum Umbenennen von Chats |
| 🎨 **Rich Formatting** | Markdown-Rendering, Code-Highlighting mit Pygments (Monokai-Theme) |
| 📥 **System-Tray** | Läuft beim Schließen des Fensters im Infobereich weiter |
| 🔄 **Auto-Update** | Prüft GitHub-Releases automatisch auf neue Versionen |
| ⌨️ **Keyboard Shortcuts** | Strg+N, Strg+E, Strg+D, F2, Esc — für schnelles Arbeiten |
| 🩺 **Health-Check** | 7-Kategorien-Systemcheck beim Start (Module, DB, Ollama, GPU, Pakete) |
| ⚙️ **Konfigurierbar** | Modell, Temperatur, Textgröße, Suche und Gedächtnis über den Einstellungsdialog |
| 🔒 **Sicherheit** | Eingabevalidierung, Rate-Limiting und parametrisierte Datenbankabfragen |
| 📦 **Standalone EXE** | Kann als Windows-EXE gebaut werden (keine Python-Installation nötig) |

---

## 🚀 Quick Start

### Voraussetzungen

- **Python 3.13+**
- **Ollama** installieren und lokal unter `http://localhost:11434` starten. [Ollama](https://ollama.ai)
- Das voreingestellte Modell herunterladen.
  ```bash
  ollama pull qwen2.5:14b    # Empfohlen (~9 GB)
  ```

### Installation unter Windows (PowerShell)

```powershell
# Repository klonen
git clone https://github.com/Voyeger12/Astra_KI.git
cd Astra_KI

# Virtuelle Umgebung erstellen
python -m venv venv

# Abhängigkeiten installieren
.\venv\Scripts\python.exe -m pip install -r requirements.txt
```

### Starten

```powershell
.\venv\Scripts\python.exe main.py
```

Alternativ führt `.\start.bat` den Health-Check aus und startet die App. Wenn Git verfügbar ist, versucht der Launcher vorher, den Checkout mit `git pull --ff-only` zu aktualisieren.

---

## ⌨️ Keyboard Shortcuts

| Shortcut | Aktion |
|----------|--------|
| `Strg+N` | Neuer Chat |
| `Strg+,` | Einstellungen öffnen |
| `Strg+E` | Chat exportieren |
| `Strg+D` | Chat löschen |
| `Strg+F` | Eingabefeld fokussieren |
| `F2` | Chat umbenennen |
| `Esc` | Generierung stoppen |

---

## 🎮 GPU-Unterstützung

ASTRA nutzt `nvidia-smi` und unter Windows PowerShell/WMI zur Hardware-Erkennung. Daraus leitet die App folgende Backends ab.

| GPU | Backend | Automatisch |
|-----|---------|-------------|
| Erkannte NVIDIA-GPU | CUDA | ✅ |
| AMD-Modelle aus der ROCm-Liste im Quellcode | ROCm | ✅ |
| Weitere erkannte AMD-GPUs | Vulkan | ✅ |
| Erkannte Intel-GPU | Vulkan | ✅ |
| Keine passende GPU erkannt | CPU | ✅ |

Die Statusleiste zeigt das Ergebnis der lokalen Erkennung. Der separat laufende Ollama-Server bestimmt, welches Backend er tatsächlich verwendet.

---

## 🩺 Health-Check

Der Windows-Launcher `start.bat` führt vor dem App-Start den Health-Check in sieben Kategorien aus.

```
  --- Module ---        7 kritische Module (DB, Memory, Ollama, UI, GPU, ...)
  --- Dateisystem ---   Verzeichnisse und Konfigurationsdateien
  --- Config ---        Ollama-Host, Modell, Timeouts
  --- Datenbank ---     SQLite-Tabellen und Zugriff
  --- Ollama ---        Server-Erreichbarkeit + Modell-Verfügbarkeit
  --- Hardware ---      GPU-Erkennung (z.B. AMD RX 9070 XT → VULKAN)
  --- Pakete ---        PyQt6, Pygments, Requests, DDGS
```

Ergebnisse: `[OK]` / `[WARN]` / `[FAIL]` / `[INFO]` — bei kritischen Fehlern wird Force-Start angeboten.

---

## 📁 Projektstruktur

```
Astra_KI/
├── main.py                         # Einstiegspunkt mit Crash-Recovery
├── config/
│   ├── __init__.py                 # Zentrale Konfiguration
│   ├── persona.py                  # Persona-Vorgaben
│   └── settings.json              # Lokale Benutzereinstellungen (bei Speicherung erstellt)
├── start.bat                       # Windows-Launcher mit Health-Check
├── requirements.txt                # Python-Dependencies
├── build_exe.py                    # PyInstaller → Standalone EXE
│
├── modules/
│   ├── database.py                 # SQLite mit WAL-Journaling
│   ├── memory.py                   # Langzeitgedächtnis (MERKEN-Tags)
│   ├── ollama_client.py            # LLM-Streaming mit adaptiven Timeouts
│   ├── gpu_detect.py               # Auto GPU-Erkennung & Konfiguration
│   ├── logger.py                   # Strukturiertes Logging (14-Tage-Rotation)
│   ├── utils.py                    # Security, Rate-Limiting, Suche, HealthCheck
│   ├── updater.py                  # Auto-Update Checker (GitHub Releases)
│   └── ui/
│       ├── main_window.py          # Hauptfenster + System-Tray + Shortcuts
│       ├── chat_display.py         # Chat-Bubbles & Streaming-Anzeige
│       ├── rich_formatter.py       # Markdown → HTML + Pygments Code-Highlighting
│       ├── settings_dialog.py      # Einstellungs-Dialog
│       ├── settings_manager.py     # JSON-basierte Settings (Debounced Save)
│       ├── workers.py              # QThread-Worker (LLM, Suche, Health)
│       ├── styles.py               # Modernes Qt Stylesheet (Pill-Buttons, etc.)
│       └── colors.py               # Farbkonstanten
│
├── data/                           # SQLite-Datenbank & Backups
├── logs/                           # Log-Dateien (14-Tage-Rotation)
├── tests/run_tests.py              # unittest-Testsuite
└── assets/                         # Icons & SVG-Assets
```

---

## ⚙️ Konfiguration

### Settings-Dialog (in der App)

Über das Zahnrad-Icon in der UI einstellbar:
- **Modell** — LLM-Modell wechseln (z.B. qwen2.5:14b, llama3.2, mistral)
- **Temperatur** — Kreativität der Antworten (0.0 = präzise, 1.0 = kreativ)
- **Textgröße** — Schriftgröße im Chat
- **Internet-Suche** — Ein/Aus
- **Gedächtnis** — Ein/Aus

### `config/__init__.py` (für Entwickler)

```python
OLLAMA_HOST = "http://localhost:11434"
DEFAULT_MODEL = "qwen2.5:14b"

# Performance-Tuning
OLLAMA_PERFORMANCE = {
    "keep_alive": "30m",    # Modell im VRAM behalten
    "num_ctx": 4096,        # Context-Window
    "num_batch": 512,       # Batch-Größe
}
MAX_CHAT_HISTORY_MESSAGES = 20  # Kontext-Limit
```

---

## 🧪 Tests

```powershell
.\venv\Scripts\python.exe tests/run_tests.py

# Verbose-Modus
.\venv\Scripts\python.exe tests/run_tests.py -v
```

Die Suite enthält 110 Testfälle in 17 Klassen. Sie deckt unter anderem SQLite und Backups, Gedächtnis, den Ollama-Client, Textformatierung, Eingabeprüfung und den Health-Check ab. Der GitHub-Workflow ist für Python 3.13 auf Linux mit `QT_QPA_PLATFORM=offscreen` konfiguriert. [Testquellcode](tests/run_tests.py) · [Test-Workflow](.github/workflows/python-tests.yml)

---

## 🔧 Troubleshooting

| Problem | Lösung |
|---------|--------|
| 🔴 Offline-Status | Ollama starten: `ollama serve` |
| 🐢 Langsame Antworten | In Ollama prüfen, ob das geladene Modell die GPU nutzt |
| Kein Modell verfügbar | `ollama pull qwen2.5:14b` |
| ModuleNotFoundError | `pip install -r requirements.txt` |
| Database locked | App neustarten |
| Suche liefert nichts | Internet-Verbindung prüfen |
| Health-Check FAIL | Fehlende Pakete nachinstallieren |
| Tray-Icon nicht sichtbar | Systemtray-Überlauf in Windows-Einstellungen prüfen |

---

## 📦 Build (Windows EXE)

```powershell
cmd /c "venv\Scripts\activate.bat && python build_exe.py"
# Ergebnis: dist/ASTRA AI.exe
```

---

## 🔄 Auto-Update

ASTRA prüft beim Start automatisch auf neue GitHub-Releases. Bei verfügbaren Updates erscheint:
- Tray-Benachrichtigung
- Dialog mit Release-Notes und Download-Link

---

## 🛡️ Sicherheit

- **Eingabevalidierung** — begrenzt und bereinigt Eingaben
- **SQLite-Abfragen** — übergeben Eingabewerte als gebundene Parameter
- **Rate-Limiting** — Max. 30 Nachrichten pro Minute (thread-safe)
- **SQLite WAL** — Write-Ahead Logging mit Thread-Locking für den Datenbankzugriff
- **Ollama-Client** — bis zu drei Versuche bei vorübergehenden Verbindungsfehlern
- **Chat-Name Validation** — Nur sichere Zeichen erlaubt

---

## 📄 Lizenz

MIT License — Frei zur Verwendung und Modifikation.
