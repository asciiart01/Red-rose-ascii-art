<h1 align="center">🌹 Rose.py</h1>
<p align="center">A red rose drawn with ASCII characters and animated in Python.</p>

<p align="center">
  <img src="rose-preview.gif" width="420" alt="Animated red rose with petals shaded in crimson and pink ASCII characters against a dark background">
</p>

<p align="center">
  <strong>192 × 128 characters</strong> · 24 colors · 594 frames · 30 FPS
</p>

## Run it in your terminal

Download [rose.py](rose.py), open a terminal in the same folder, and run it with Python 3. Terminal playback uses only the Python standard library. The animation data lives inside the script, so you can run it with just that one file.

```sh
python rose.py --terminal
```

On macOS or Linux, use `python3` if that's your Python 3 command. For the sharpest petals, use a dark background and zoom out until you have room for **192 columns and 128 rows**. The player scales the rose to fit smaller terminals.

## Open the desktop player

```sh
python rose.py
```

When launched from an interactive terminal, the script opens a resizable window. It tries to install **PySide6** with pip if the package is missing. If the window fails to start, playback falls back to the terminal.

Double-click the rose to maximize the window or restore its previous size.

## Playback

One loop takes **19.8 seconds** at the default speed. Press **Space** to pause or resume, **R** to restart, and **Q** to quit.

| Try this | Command |
| --- | --- |
| Watch one loop in the terminal | `python rose.py --terminal --once` |
| Study the petals at half speed | `python rose.py --terminal --speed 0.5` |
| Play twice as fast in the desktop window | `python rose.py --speed 2` |
| Print one pass as plain text without color | `python rose.py --plain --once` |

## How the petals take shape

Each frame pairs two grids. One picks a shade of red for each position. The other picks a character. A dot leaves most of the background visible, while a dense symbol like `@` fills more of the cell.

To see the effect, run at half speed and pause on a bright petal. Follow its edge into the shadows and watch how the characters thin out.

To grow a blue rose, find `COLORS` near the top of [rose.py](rose.py) and swap the red and blue values in each RGB triplet. For example, change the brightest pink from `[241, 77, 107]` to `[107, 77, 241]`.

## License

Released under the [MIT License](LICENSE).
