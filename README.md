
# Password Generator

A secure, interactive Python tool for quickly generating passwords with custom settings (length, character types, HIBP check, etc.).

## Features
- Interactive terminal menu for all parameters
- Generate multiple passwords at once
- Optional HIBP leak check ("Have I Been Pwned")
- Easy to use via double-click or command line

## Requirements
- Python 3.10 or newer (Python 3.13 is also supported)
- Python package: `requests`
- Internet access is only required for the optional HIBP check

No browser, ExifTool, Docker, or other external program is required.

## Installation

### Windows PowerShell

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### Linux and macOS

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

## Usage

Start the script from the activated virtual environment:

```powershell
python passwort_generator.py
```

Follow the interactive menu, or pass command-line options directly. For example:

```powershell
python passwort_generator.py --length 20 --count 3 --check-pwned
```

---

## Notes
- HIBP check requires an internet connection.
- HIBP receives only the first five characters of each password's SHA-1 hash (k-anonymity), not the password itself.
- Passwords are not saved.
- The script works on Windows, Linux, and macOS.
