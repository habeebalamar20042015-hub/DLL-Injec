
# 💀 InjectorX — Skull Needle

*A fast, minimal DLL injector for Windows, with a green-on-black GUI and CLI support.*  
*For authorised security testing only.*

![Python](https://img.shields.io/badge/Python-3.9+-lime?logo=python)
![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11-black)
[![License](https://img.shields.io/badge/License-MIT-lime.svg)](LICENSE)

---

## ✨ Features

- **Clean LoadLibrary injection** – allocates remote memory, writes DLL path, spawns a thread.
- **Architecture matching** – reads PE header to prevent 32‑bit vs 64‑bit mismatches.
- **Live process list** – search, sort by name/PID/memory, and see arch & path.
- **Green-on-black GUI** – custom `ttk` styling with a skull needle splash screen.
- **Built-in logging** – live log window + `injector.log` file.
- **DLL ejection** – unload a previously injected DLL via `FreeLibrary`.
- **CLI mode** – scriptable with `--pid`, `--name`, `--dll`, `--eject`.
- **Auto-elevation** – re-launches as Administrator if needed.

---

## 🚀 Quick Start

### Requirements
- Windows 10/11 (64‑bit recommended)
- Python 3.9+
- `psutil` (`pip install psutil`)
- `tkinter` (usually included with Python)

### Installation
```bash
git clone https://github.com/habeebalamar20042015-hub/DLL-Injec.git
cd DLL-Injec
pip install psutil
```

### GUI Mode
```bash
python injectorX.py
```
1. Wait for the skull splash (4 seconds).
2. Search for a process (e.g., `ReadyOrNot.exe`).
3. Select it, click **Inject DLL**, choose your DLL.
4. Watch the log for success/failure.
5. To unload: select process, click **Eject DLL**, type the DLL name.

### CLI Mode
```bash
# Inject by PID
python injectorX.py --pid 1234 --dll C:\path\to\payload.dll

# Inject by process name
python injectorX.py --name notepad.exe --dll C:\path\to\payload.dll

# Eject a DLL
python injectorX.py --pid 1234 --dll payload.dll --eject
```

---

## 🔧 How It Works

1. Opens target process with `PROCESS_ALL_ACCESS`.
2. Verifies DLL architecture matches the target process.
3. Allocates `PAGE_READWRITE` memory inside the process.
4. Writes the UTF-16LE DLL path to that memory.
5. Creates a remote thread starting at `LoadLibraryW`.
6. For ejection, locates the module base via `EnumProcessModules` and calls `FreeLibrary`.

---

## 📁 Logs

All activity is recorded in both the in‑GUI log panel and `injector.log` (timestamped).

---

## 📦 Download

The latest stable script (`injectorX.py`) is available on the [Releases page](https://github.com/habeebalamar20042015-hub/DLL-Injec/releases).

---

## ⚠️ Disclaimer

This tool is for **educational and authorised testing purposes only**.  
Do not use on systems you do not own or have explicit permission to test.  
The author is not responsible for any misuse or illegal activity.

---

## 📄 License

MIT – see [LICENSE](LICENSE) for details.

---

**Made by Habeeb 🇮🇶**  
*Skull Needle Protocol – Inject with precision.*
```
