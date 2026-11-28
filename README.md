# Jumble Clock

An iOS home-screen widget: the current time sits on top of a pile of scattered, tilted numbers. Built with [Scriptable](https://scriptable.app/) and drawn entirely in native code (no WebView, so it refreshes properly as a widget).

Rebuilt from a design I saw on Instagram, traced 1:1 — every number's position, angle, size, and the faint graph-paper grid.

<!-- Add a screenshot here: widget on the home screen, next to the reference. -->
<!-- ![Jumble Clock on the home screen](screenshot.png) -->

## Install

1. Install **Scriptable** from the App Store (free).
2. Open Scriptable → tap **+** → paste the contents of [`JumbleClock.js`](JumbleClock.js) → name it **Jumble Clock** → Done.
3. Long-press your home screen → **+** → search **Scriptable** → pick the **Small** size → Add Widget.
4. Long-press the new widget → **Edit Widget** → choose **Jumble Clock**.

> iOS only updates widgets every few minutes, so the time may lag slightly — tap it to refresh instantly.

## How it works

- **Everything is drawn with `DrawContext`**, not a WebView — WebViews don't refresh reliably inside widgets.
- **Rotated numbers.** `DrawContext` can't rotate drawn text, and every number is tilted, so the IBM Plex Mono glyph outlines are baked into the script as vector paths and rotated as shapes. Same typeface as the design, at any angle.
- **The time on the pile.** The hour is right-anchored and rests on top of the number pile. Two-digit hours (10/11/12) shrink slightly so they keep the same edge and still sit neatly on the pile.
- **The grid** is rebuilt from the design's own geometry — same cell size, line weight, and centre-weighted fade — so it stays crisp at the phone's native scale instead of blurring like an exported PNG.
- **Refresh** is aligned to the minute boundary, so the time is correct whenever iOS redraws.

## Customise

A couple of knobs near the top of `JumbleClock.js`:

- `GRID_FX` — `"static"` (the original pattern) or `"wave"` / `"ripple"` / `"weave"` to bend the grid lines.
- `GRID.a` — grid brightness (`0.1` by default; lower it to dim the background).

## Credit

The visual concept is from a widget I saw on Instagram; this is an independent recreation built as a technical exercise. Font: [IBM Plex Mono](https://github.com/IBM/plex) (OFL).
