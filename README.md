<div align="center">

<img src="assets/pin.png" alt="Tacky" width="88">

# Tacky

**A pinboard that slides down from the top of your screen.**<br>
Pin text, screenshots, images and files. Grab them again the moment you need them.

<br>

[![Download for Windows](https://img.shields.io/badge/Download-Windows%2010%20%7C%2011-d62839?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/C0ding-Craze/tacky/releases/latest)

![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776ab?style=flat-square&logo=python&logoColor=white)
![PySide6](https://img.shields.io/badge/Built%20with-PySide6-41cd52?style=flat-square&logo=qt&logoColor=white)
![Local only](https://img.shields.io/badge/Privacy-100%25%20local-6366f1?style=flat-square)
![MIT](https://img.shields.io/badge/License-MIT-2ea44f?style=flat-square)

<br>

<img src="assets/preview/hero.png" alt="Tacky's board open at the top of a Windows desktop, holding notes, a screenshot, a file and a photo" width="920">

</div>

<br>

<table>
<tr>
<td width="33%" valign="top">

### Pin
Select something and press <kbd>Win</kbd> + <kbd>C</kbd>. Snip a screenshot. Drop a file. It lands on the board.

</td>
<td width="33%" valign="top">

### Peek
Rest your mouse at the top of the screen, or press <kbd>Win</kbd> + <kbd>Alt</kbd> + <kbd>S</kbd>. The board slides down.

</td>
<td width="33%" valign="top">

### Reuse
Click a card to copy it. Drag it into any app. Tacky tidies up after itself.

</td>
</tr>
</table>

<br>

<div align="center">

<img src="assets/preview/demo.gif" alt="Animated demo: the board slides down, a card is hovered and copied, then the board tucks away" width="760">

<sub>Slide down, hover, click to copy, and it tucks itself away.</sub>

</div>

<br>

## See it in action

### It stays out of sight until you want it

Tacky lives in the system tray. Move to the top edge, wait a beat, and the board flips down. Move away and it tucks itself back.

<img src="assets/preview/reveal.png" alt="Three frames: mouse at the top edge, the board mid-flip, the board fully open" width="100%">

<br>

### Pin anything, in one key press

<table>
<tr>
<td width="38%" valign="middle">

**Text, files and images**

Select it in any app and press <kbd>Win</kbd> + <kbd>C</kbd>. Tacky pins it as a sticky note, a file card or a picture, and puts your clipboard back the way it was.

</td>
<td width="62%">

<img src="assets/preview/pin-text.png" alt="Selected text in a notes app pinned to the board as a new sticky note" width="100%">

</td>
</tr>
<tr>
<td width="38%" valign="middle">

**Screenshots, automatically**

Snip with <kbd>Win</kbd> + <kbd>Shift</kbd> + <kbd>S</kbd> or <kbd>PrintScreen</kbd>. The snip appears on the board without another step.

</td>
<td width="62%">

<img src="assets/preview/pin-screenshot.png" alt="A screen snip selection and the resulting screenshot card on the board" width="100%">

</td>
</tr>
</table>

<br>

### Take it back out

<table>
<tr>
<td width="50%" valign="top">

**Click to copy**

One click puts a card's content on your clipboard. Hover a card to lift it and see it larger.

<img src="assets/preview/click-copy.png" alt="A card lifted on hover with a Copied toast beneath it" width="100%">

</td>
<td width="50%" valign="top">

**More actions on right-click**

Keep, Copy, Edit or Open, Show in Explorer, or Unpin.

<img src="assets/preview/context-menu.png" alt="The card context menu with Keep, Copy, Open, Show in Explorer and Unpin" width="100%">

</td>
</tr>
</table>

**Drag it straight into another app**

Pick a card up and drop it into a document, an email or a chat. Text, images and files all go where you put them.

<img src="assets/preview/drag-out.png" alt="A sticky note being dragged from the board into a document" width="100%">

<br>

### Notes you can actually edit

Text pins are paper notes. Double-click one to open the editor, then press <kbd>Ctrl</kbd> + <kbd>Enter</kbd> to save.

<img src="assets/preview/note-editor.png" alt="The sticky note editor open over the desktop" width="100%">

<br>

### Self-cleaning, with an off switch

Cards start to fade after **4 days** and expire after **7**. Right-click and choose **Keep** to star a card and protect it for good.

<img src="assets/preview/lifecycle.png" alt="Five cards showing fresh, fading, almost expired and a starred card that never expires" width="100%">

<br>

### Make it yours

Pick from four velvet colours or cork, and choose how fast the board reveals itself.

<img src="assets/preview/board-styles.png" alt="Board styles: green, blue, burgundy and charcoal velvet, and cork" width="100%">

<table>
<tr>
<td width="46%" valign="middle">

Everything else lives in the tray menu: reveal speed, board style, screenshot pinning, start with Windows, and clearing the board.

Right-click the pin icon near the clock.

</td>
<td width="54%">

<img src="assets/preview/tray-menu.png" alt="The tray menu with the Board style submenu open" width="100%">

</td>
</tr>
</table>

<br>

## Get started

> [!NOTE]
> Requires Windows 10 or 11 (64-bit). The ZIP needs no Python.

1. Download `Tacky-Windows.zip` from the [latest release](https://github.com/C0ding-Craze/tacky/releases/latest).
2. Extract it anywhere and run `Tacky.exe`.
3. Find the red pin in the system tray, then press <kbd>Win</kbd> + <kbd>Alt</kbd> + <kbd>S</kbd>.

On a fresh board you will see a short hint:

<img src="assets/preview/empty-board.png" alt="An empty board showing the hint text" width="720">

<details>
<summary><b>Run from source instead</b> (Python 3.10+)</summary>

<br>

```bash
git clone https://github.com/C0ding-Craze/tacky.git
cd tacky

python -m venv .venv          # optional
.venv\Scripts\activate

pip install PySide6
python tacky.py               # or: pythonw tacky.py  (no console window)
```

PySide6 (Qt 6) is the only third-party dependency. It handles the interface, tray icon, drag and drop, and clipboard. Everything else is standard library, and Windows APIs are called through `ctypes`.

</details>

<br>

## Shortcuts

| Shortcut | What it does |
|---|---|
| <kbd>Win</kbd> + <kbd>Alt</kbd> + <kbd>S</kbd> | Show or hide the board |
| <kbd>Win</kbd> + <kbd>C</kbd> | Pin the selected text, file or image |
| <kbd>Win</kbd> + <kbd>Alt</kbd> + <kbd>C</kbd> | Fallback pin shortcut, used if <kbd>Win</kbd> + <kbd>C</kbd> can't be captured |
| <kbd>Win</kbd> + <kbd>Shift</kbd> + <kbd>S</kbd> or <kbd>PrintScreen</kbd> | Take a screenshot (Tacky pins it) |
| <kbd>Esc</kbd> | Hide the board |
| <kbd>←</kbd> <kbd>→</kbd> or mouse wheel | Scroll the board sideways |

<details>
<summary><b>More controls</b></summary>

<br>

| On a card | Result |
|---|---|
| Click | Copies its content |
| Drag out | Drops the text, image or file into another app |
| Double-click | Opens the file, or edits the note |
| Right-click | Keep, Copy, Edit or Open, Show in Explorer, Unpin |

| On the board | Result |
|---|---|
| Edge arrows | Click to step, hold to scroll |
| Right-click the wooden frame | Clear the **whole** board, including kept cards |
| <kbd>Ctrl</kbd> + <kbd>Enter</kbd> in a note | Save (Cancel discards) |

Keyboard keys work while the board has focus, which is the case when you open it with the shortcut or the tray icon. Left-clicking the tray icon toggles the board.

</details>

<details>
<summary><b>What you can pin, and how</b></summary>

<br>

| Pin | With the keyboard | By dragging |
|---|---|---|
| Text | Select it, press <kbd>Win</kbd> + <kbd>C</kbd> | Drag the selection onto the board |
| Files | Select in Explorer, press <kbd>Win</kbd> + <kbd>C</kbd> | Drag onto the board |
| Images | Select an image in an app that copies it with <kbd>Ctrl</kbd> + <kbd>C</kbd>, then <kbd>Win</kbd> + <kbd>C</kbd> | Drag the image file onto the board |
| Screenshots | Automatic after a snip | Not needed |

New pins appear at the left end of the board, which pops open briefly to show them.

</details>

<br>

## Your data stays yours

Tacky works entirely on your machine and sends nothing over the network.

| | Location |
|---|---|
| Board and settings | `%APPDATA%\Tacky\board.json` |
| Pinned images | `%APPDATA%\Tacky\items\` |
| Log file | `%APPDATA%\Tacky\tacky.log` |

- Set `TACKY_HOME` to use a different data folder.
- Files you pin by dragging are only **referenced**, never copied. Removing a card never touches the original.
- Images Tacky saved itself (snips and pasted pictures) go to the Recycle Bin when their card is removed or expires.
- If `board.json` is ever corrupted, Tacky keeps a copy as `board.bad` and starts with an empty board.

<br>

## Troubleshooting

<details>
<summary><b>The board doesn't appear when I move to the top</b></summary>

<br>

Rest the pointer at the very top edge, in the middle part of your **main** screen, for a moment. You can also use <kbd>Win</kbd> + <kbd>Alt</kbd> + <kbd>S</kbd> or click the tray icon.

</details>

<details>
<summary><b><kbd>Win</kbd> + <kbd>C</kbd> doesn't pin anything</b></summary>

<br>

Make sure something is selected first. Tacky sends <kbd>Ctrl</kbd> + <kbd>C</kbd> to the active app, so a "Nothing selected" message means that app didn't respond. If Tacky can't capture <kbd>Win</kbd> + <kbd>C</kbd>, it switches to <kbd>Win</kbd> + <kbd>Alt</kbd> + <kbd>C</kbd> and tells you.

</details>

<details>
<summary><b>A snip wasn't pinned</b></summary>

<br>

Check that **Pin snips** is on in the tray menu. Tacky reads the clipboard right after a snip, and also watches your `Pictures\Screenshots` folder for new images.

</details>

<details>
<summary><b>Tacky says a shortcut is already in use</b></summary>

<br>

Another program has registered the same shortcut. Close it, or use the tray menu instead.

</details>

<details>
<summary><b>Tacky won't start a second time</b></summary>

<br>

Only one copy can run at once. Find the pin in the tray and quit it from there if needed.

</details>

<details>
<summary><b>Something else is wrong</b></summary>

<br>

Open `%APPDATA%\Tacky\tacky.log` and attach it to an issue.

</details>

<br>

## For developers

<details>
<summary><b>Project structure</b></summary>

<br>

```text
tacky.py                    entry point
assets/                     pin.ico, pin.png
app/
  main.py                   start-up, single-instance lock, tray and hotkey wiring
  board/
    window.py               the sliding board: reveal, scrolling, drag and drop
    flipper.py              show / hide animation
    boardart.py             frame and background drawing
    textures.py             velvet and cork
    overlay.py              overlay helper
  cards/
    card.py                 card widget: hover, click, drag, menu, fade
    cardface.py             renders each card's face
    actions.py              pin, copy, open, keep, remove, expire
  core/
    config.py               paths, colours, board styles, expiry
    store.py                items and settings in board.json
    log.py                  rotating log and error hooks
    startup.py              start with Windows (registry Run key)
    memory.py               memory trimming
  system/
    winkeys.py              global shortcuts and the Win + C hook
    capture.py              text pinning and screenshot detection
    tray.py                 tray icon and menu
  ui/
    theme.py                stylesheets
    icon.py                 app icon
    painting.py             pins, stars, easing
    paperdialog.py          sticky-note editor
    widgets.py              scroll bar, edge arrows, styled menus
```

</details>

<details>
<summary><b>How it works</b></summary>

<br>

| Area | Approach |
|---|---|
| Shortcuts | <kbd>Win</kbd> + <kbd>Alt</kbd> + <kbd>S</kbd> is a registered hotkey. <kbd>Win</kbd> + <kbd>C</kbd> uses a low-level keyboard hook, with <kbd>Win</kbd> + <kbd>Alt</kbd> + <kbd>C</kbd> as the fallback. |
| Text pinning | Saves your clipboard, sends <kbd>Ctrl</kbd> + <kbd>C</kbd> to the active app, reads the result, then restores the clipboard. |
| Screenshots | After a snip shortcut, watches the clipboard for an image. Also polls `Pictures\Screenshots` and ignores duplicates within five seconds. |
| Storage | One JSON file, written atomically. A card that fails to load is skipped without losing the rest. |
| Tuning | Fade and expiry days, board colours, pin colours and note colours are constants in `app/core/config.py`. |

</details>

> [!NOTE]
> Tacky is built for Windows. Global hotkeys, screenshot hooks and **Start with Windows** rely on Windows APIs and are unavailable on other platforms.
>
> The images above were captured from the real app running on a mock desktop.

### Contributing

Issues and pull requests are welcome. For larger changes, please open an issue first so we can talk it through.

1. Fork the repository
2. Create a branch: `git checkout -b my-feature`
3. Commit your changes
4. Push the branch and open a pull request

<br>

<div align="center">

Released under the **MIT License**. See [`LICENSE`](LICENSE).

<sub>Made with a red pin and too many sticky notes.</sub>

</div>