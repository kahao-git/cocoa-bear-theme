# Tropical Breeze — 004

Delivery ID 004 · Published by **jvyiyv** (independent designer) · HyperOS 3 (OS3) global theme · v1.0

![Tropical Breeze](00-cover.jpg)

A macro study of a single dew drop resting on a lotus leaf, with the sea dissolving into bokeh behind it. Emerald green, ocean blue, coral and wet sand set the palette; the interface stays quiet, cream and airy so the photograph keeps the stage.

## Store fields

**Title:** Tropical Breeze

**Description (English copy):**

> A dew drop on a lotus leaf, the sea blurred behind it. Tropical Breeze is a calm, photographic HyperOS 3 theme: a parallax lock screen that answers gravity and time of day, a second quiet lock page one swipe to the left, a low-contrast home wallpaper with plenty of room for icons, 86 app icons drawn on one ocean-to-sand gradient plate, and message, dial pad and control-centre surfaces in cream, jade and coral. Made for slow mornings.

**Tags:** nature, macro, tropical, minimal, emerald, ocean, sunrise

**Notes:** OS3 build only (uiVersion 17, module 0.0.2). Canvas 1080 × 2400. Dialog and popup colours are intentionally left to the system.

## System versions

| System | Version | Local package | Copy-ready text |
| --- | --- | --- | --- |
| OS3 (HyperOS 3) | 1.0 | `Tropical Breeze.mtz` (9,662,234 bytes) | [SUBMISSION_OS3.txt](SUBMISSION_OS3.txt) |
| OS2 | — | not provided, layout is built on the OS3 MAML schema | — |

## Files in this folder

- Design cover: `00-cover.jpg` (307,473 bytes)
- Lock screen: `01-lockscreen.jpg` (367,609 bytes)
- Lock screen, quiet page: `01b-quiet-view.jpg` (278,838 bytes)
- Home screen: `02-home.jpg` (334,747 bytes)
- Messages: `03-messages.jpg` (130,532 bytes)
- Settings: `04-settings.jpg` (149,370 bytes)
- Icons: `05-icons.jpg` (334,460 bytes)
- Control centre: `06-control-center.jpg` (193,929 bytes)
- Theme package: `Tropical Breeze.mtz` (9,662,234 bytes)
- Layered sources: `Layered_PSD.zip` (15,344,081 bytes)

### Inside Layered_PSD.zip

- `01_Lock_Screen.psd` (18,356,086 bytes) — 13 layers: background photo, veils, sun glow, bokeh, dew ripple, weather and calendar cards, controls, time, date, label, tagline, swipe hint
- `02_Home_Screen.psd` (17,767,758 bytes) — 6 layers: wallpaper, dock plate, app icons, labels, dock icons, status bar
- `03_Messages.psd` (10,823,014 bytes) — 12 layers, every bubble and the input bar separated
- `04_Settings.psd` (11,086,246 bytes) — 7 layers: cards, function icons, row labels
- `05_App_Icon.psd` (1,336,646 bytes) — 4 layers: gradient plate, inner highlight, palm watermark, glyph

## Verification & notes

- Package: 634 files, 9.21 MB, zip integrity verified, every .9.png passes the Theme Editor 9-patch check (transparent 1 px frame with valid top / left markers), `description.xml` present at the root, modules: lockscreen, wallpaper, icons, four clock widgets, com.android.systemui, com.android.mms, com.android.settings, com.android.contacts, com.miui.home, framework-res, framework-miui-res, miui.systemui.plugin.
- Lock screen taps: every hit area is routed through a single `tapZone` variable, so one tap produces exactly one action — torch, camera, weather, calendar or clock. The earlier "torch and camera open together" failure came from parallel `&&` chains on raw touch coordinates; the zones are now mutually exclusive by construction.
- Lock screen content: parallax driven by the gravity sensor, dew ripple and bokeh animated over time, weather and calendar cards read live data, swipe up to unlock with a fade-and-lift transition, swipe left for the second page.
- Icons: 86 packages rendered (53 required apps covered: 31 system, 10 overseas, 12 Google), one 38° ocean-to-sand gradient plate, white glyphs cropped to equal optical weight, 15% palm watermark. Settings module: 73 `ic_*` redrawn in the same language, no duplicated glyphs, focused state marked with a coral badge.
- Surfaces: cream control centre and notification cards on a light background (dark text stays readable), cream received bubbles and emerald sent bubbles, cream composer, jade/coral dial pad, cream dialer background.
- Popups, dialogs, menus and toasts are left to the system palette on purpose.
- Previews were rendered from the shipped `manifest.xml` with a small MAML parser, so the screenshots follow the real coordinates rather than a mock layout.
- Not included in this build: always-on display (`aod`) and dynamic wallpaper (`miwallpaper`) modules.
