# Mac-like Buttons (Zen / Sine mod)

Replaces Zen Browser's titlebar window buttons with macOS-style "traffic light" buttons.

## Behavior

- Default (active window): colored dots (close/minimize/maximize) with no glyphs
- Hovering a specific button (active window): shows that button's glyph only
- Pressed (active window): active state asset
- Inactive window: gray dots at rest; hovering a specific button shows a gray glyph for that button only (no color)

## Install (Sine)

1. Open Zen Settings -> Sine Mods.
2. Install from this repository URL (or place this folder in your profile's `chrome/sine-mods/`).
3. Enable the mod.

## Notes

- This mod is CSS-only (`chrome.css`) and uses the SVGs in `titlebuttons/`.
- Designed for Zen/Firefox titlebar button classes (`.titlebar-close/.titlebar-min/.titlebar-max/.titlebar-restore`).
- Spacing can be tweaked at the top of `chrome.css` (`.titlebar-buttonbox` gap/margins).
