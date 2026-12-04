 🛡️ MyAntivirus

A simple, beginner-friendly antivirus scanner written in Python. One file, no setup headaches.
It works on **Android (Pydroid 3)**, **Windows**, **Linux** and **macOS**.

> **Credits:** Made by **X Studios** — Projects Head: **ARSHDEEP "AX"**

---

## ✨ Features

- Scans a whole folder, including subfolders
- Detects files using **SHA-256 fingerprints** and **content signatures**
- Simple touch-friendly app screen (Kivy) **or** a terminal mode
- Built-in safe test using the **EICAR** test file
- Single file: `myantivirus.py`
- Easy to extend with your own signatures

## ⚠️ Important

This is a **learning project**. It only detects what is in its signature list (currently the harmless EICAR test file). It is **not** a replacement for a real, up-to-date antivirus.

---

## 📦 Requirements

- Python 3.8 or newer
- *(Optional)* [Kivy](https://kivy.org) for the app screen: `pip install kivy`

Without Kivy, the program automatically runs in terminal mode.

---

## 🚀 How to Run

### 📱 Android (Pydroid 3)

1. Install **Pydroid 3** from the Play Store.
2. Open this repository on GitHub, download `myantivirus.py`.
3. Open the file in Pydroid 3 (**Menu → Open**).
4. Open **Menu → Pip**, search `kivy`, and install it.
5. Press the **Run (▶)** button, then tap **SCAN NOW**.
6. Allow storage permission if asked. By default it scans your `Download` folder.

### 💻 Windows / Linux / macOS

```bash
# 1. Download the file (or clone the repo)
git clone https://github.com/YOUR-USERNAME/YOUR-REPO.git
cd YOUR-REPO

# 2. (Optional) install Kivy for the app screen
pip install kivy

# 3. Run
python myantivirus.py
```

### ⌨️ Terminal commands

| Command | What it does |
|---|---|
| `python myantivirus.py` | Opens the app (or terminal mode if Kivy is missing) |
| `python myantivirus.py --cli` | Scans the default folder in the terminal |
| `python myantivirus.py /path/to/folder` | Scans a specific folder |
| `python myantivirus.py --test` | Creates a safe EICAR test file and scans it |

---

## 🧪 Test it (safe)

Run:

```bash
python myantivirus.py --test
```

You should see:

```
!!! DANGER - VIRUS FOUND !!!
.../eicar_test.txt -> EICAR-Test-File (harmless test virus)
```

The EICAR file is **not** a real virus. Antivirus programs around the world use it to check that they work.

Some real antivirus apps may also flag the test file. That is normal.

---

## ➕ Add your own signatures

Open `myantivirus.py` and edit these two sections near the top:

```python
# By SHA-256 hash of the whole file
VIRUS_HASHES = {
    "put-sha256-hash-here": "VirusName",
}

# By text found inside a file
SIGNATURES = {
    b"some-bad-text": "VirusName" 
}
```

---

## 🧠 How it works

1. Opens each file in the folder.
2. Creates its **SHA-256 fingerprint** and searches for known **signatures**.
3. If it matches the list, the file is reported as a virus. Otherwise it is marked clean.

---

## ❓ Troubleshooting

| Problem | Fix |
|---|---|
| `ModuleNotFoundError: kivy` | Run `pip install kivy`, or just use terminal mode |
| Scans 0 files on Android | Give Pydroid 3 storage permission in phone settings |
| Folder not found | Pass a folder path: `python myantivirus.py /path/to/folder` |

---

## 📜 Credits

**X Studios**
Projects Head: **ARSHDEEP "AX"**

## 📄 License
"X studios" 
