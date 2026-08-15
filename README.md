# ⬢ PerpyMacro — Macro Recorder & Player

A soft dark‑theme macro app with neon accents and 7 switchable colour themes.
Build keyboard/mouse macros, record real input, save/load macro files, and bind
saved macros to global hotkeys.

**No installation. No Python. Just download `PerpyMacro.exe` and double‑click it.**

---

## Heads-up: 
**Windows SmartScreen or antivirus sometimes flags freshly-built unsigned --onefile executables. That's a well-known false positive with PyInstaller, not anything in the code.**

Windows Defender and other antivirus programs often flag PyInstaller-packaged .exe files as viruses due to a few common reasons:

• Lack of Code Signing: No digital signature, Windows doesn't know who made the file, so it assumes it might be unsafe.

• The Bootloader Mechanism: Self-extracting container, The EXE hides the Python code and files inside a wrapper and unpacks them when run, which is a trick that malware also uses.

• Heuristic False Positives:Guilty by association, Hackers sometimes use PyInstaller for malicious scripts, so antivirus programs get overly cautious and block all files built with it.

You can check my App's score on [virustotal.com](https://www.virustotal.com/gui/home/search)
> App Hash: f7de0d8586e994aada633ce3cc27596408c8d52f54a3a2bf6c4761863e51b782


• If windows flags it, for the first boot just run it anyway.

---

## 🚀 Getting started

1. Download [**`PerpyMacro.exe`**](https://github.com/perpy08/PerpyMacroApp/releases).
2. Double‑click it.
3. Click **Yes** on the Windows admin prompt.

That's the whole setup. Everything the app needs is already inside the `.exe` —
there is nothing to install and nothing to configure.

> **Why does it ask for Administrator?**
> Windows blocks a normal program from sending keys and clicks to apps running
> with higher privileges. Without admin rights your macros would silently do
> nothing in many games and system apps. Click **Yes** and they work everywhere.

> **"Windows protected your PC" on first launch?**
> That's SmartScreen reacting to a new app it hasn't seen before, not a virus.
> Click **More info → Run anyway**. It only appears the first time.

The app remembers your chosen theme between runs in
`%APPDATA%\.perpymacro.json`.

---

## ✨ Features

### Top bar
| Button | What it does |
|--------|--------------|
| **＋ New** | Loads a blank canvas to build a new macro |
| **📂 Open** | Opens a saved `.macro` / `.json` file |
| **💾 Save As** | Saves the current macro to a new file |
| **💾 Save** | Saves to the current file (or prompts if new) |
| **👕 Themes** | Opens the theme picker (7 colour schemes) |
| **● ADMIN / USER** | Shows whether the app has admin rights |

### 👕 Themes
Click **👕 Themes** in the top bar and pick from seven palettes. The choice is
applied instantly and remembered between runs.

| Theme | Look |
|-------|------|
| **Neon Green** *(default)* | Soft dark mode with neon green — the original |
| **Cherry** | Soft dark pink with neon hot pink |
| **Lava** | Soft dark red with neon bright red |
| **Glacier** | Soft dark blue with neon ice blue |
| **Amethyst** | Soft dark violet with neon purple |
| **Voltage** | Soft dark olive with neon yellow |
| **Cocoa** | Soft dark brown with warm neon amber |

All seven themes are shown at once — the picker sizes itself to fit, so there is
nothing to scroll. The active theme is marked with a ● dot. Switching rebuilds
the window, so your macro steps, open file, keybinds and listening state all
carry over untouched.

### Macro Builder
Add any of these action types and arrange them into a sequence:
- **Key Press** – tap a key (`a`, `enter`, `f5`, `space`, `ctrl`, …)
- **Key Down / Key Up** – hold and release keys (for combos / holds).
  For all three, click **⌨ Click & press a key** and just hit the key you want
  instead of typing its name.
- **Type Text** – type a whole string
- **Mouse Move** – move the cursor to absolute X/Y (with 🎯 *Capture position*)
- **Mouse Click** – left/right/middle, single or multi‑click, optional X/Y
- **Mouse Scroll** – scroll horizontally / vertically
- **Focus Program** – bring another app's window to the front so the steps that
  follow land inside it
- **Delay / Wait** – pause between steps

Reorder (▲/▼), delete, clear, set **Repeat** count (`0 = run forever`),
plus **▶ RUN**, **■ STOP**, and **⏺ Record** (captures your real input live).

### 🎯 Capture position (press SPACE)
Click **🎯 Capture position** and the app arms a *global* listener instead of grabbing
the cursor immediately. Move your mouse anywhere on screen — over a game, another
window, wherever you actually want the click to happen — and press **SPACE**. The
coordinates under the cursor at that moment are written into the X/Y boxes.

- **SPACE** = capture now
- **Esc** = cancel
- Clicking the button again while it's armed also cancels
- The SPACE press is swallowed, so it won't leak into the app underneath
- Key auto‑repeat is ignored — holding SPACE captures exactly one position

### 🪟 Focus Program
Pick the window you want your macro to drive:

| Field | Meaning |
|-------|---------|
| **Window title or process** | Text to match, e.g. `Notepad`, `Chrome`, `notepad.exe` |
| **🔍 Pick open window…** | Lists every open window so you can click one instead of typing |
| **Match** | `contains` (case‑insensitive substring) or `exact` |
| **Launch command if not running** | Optional command to start the program when no window matches |
| **Settle delay** | Seconds to wait after focusing before the next step runs (default `0.35`) |

Put a **Focus Program** step at the top of a macro and everything after it is typed
and clicked into that program.

### Keybind Mode
Bind a saved macro **file** to a global **hotkey**. While *Listening* is active,
pressing the hotkey runs that macro even when another program is focused.

**You don't type the hotkey.** Click the **Hotkey** box and it starts listening —
press the combo you want and it's recorded exactly as pressed:

| You press | It records |
|-----------|------------|
| `M` | `m` |
| `Ctrl` + `Shift` + `M` | `<ctrl>+<shift>+m` |
| `F6` | `<f6>` |
| `Alt` + `1` | `<alt>+1` |
| `Alt` (alone, then release) | `<alt>` |

- **Esc** cancels and restores the previous hotkey
- Modifiers are normalised to a consistent order (`ctrl → alt → shift → cmd`)
- Existing binds are paused while you record, so an old hotkey can't fire mid‑capture

#### Numpad ≠ number row
The numpad is treated as its own set of keys, so `Num 1` and the `1` above the
letters are two independent binds — you get 10 extra hotkeys, plus `Num + - * /`
and `Num .`:

| You press | It records | Shown as |
|-----------|------------|----------|
| `1` (number row) | `1` | `1` |
| `1` (numpad) | `<num_1>` | `Num 1` |
| `Ctrl` + `5` (numpad) | `<ctrl>+<num_5>` | `Ctrl + Num 5` |

The box shows the friendly name (`Num 1`), so you can confirm at a glance that
the numpad actually registered.

This also applies to **Key Press / Key Down / Key Up** actions and to recording —
a recorded numpad press replays on the numpad.

With NumLock **off** the numpad genuinely sends navigation codes, so those bind
as `Home` / `End` / arrows / etc., matching what the hardware actually reports.

---

## 💡 Notes & troubleshooting

| Situation | What to do |
|---|---|
| **Macro does nothing in a game** | Check the top bar reads **● ADMIN**. If it says **USER**, close the app and reopen it, accepting the admin prompt. |
| **A macro is looping forever** | Click **■ STOP**. Repeat `0` means run until stopped. |
| **Hotkey doesn't fire** | Make sure **🎧 Start Listening** is active — binds only work while listening. |
| **SmartScreen warning** | **More info → Run anyway**. Normal for a new unsigned app. |
| **Antivirus flags the .exe** | A known false positive for apps bundled this way. Allow it, or add an exclusion. |

- **Macro files are plain JSON**, so you can hand‑edit them in Notepad if you like.
- **Old macro files keep working** — existing `.macro` files load unchanged.
- Every theme keeps text at readable contrast against its background.
- Recording captures clicks, scrolls and keystrokes. Mouse *movement* is ignored
  by default, because recording every pixel of travel makes macros huge and noisy.

---

*program made by perpy08*