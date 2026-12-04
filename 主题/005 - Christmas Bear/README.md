# Christmas Bear — 005

Delivery ID 005 · Published by **jvyiyv** (independent designer) · HyperOS 3 (OS3) **and** HyperOS 2 (OS2) global theme · v1.0

![Christmas Bear](00-cover.jpg)

A cocoa-brown felt bear in a knitted Santa hat, holding a mug of hot cocoa in front of a frosted window while the snow keeps falling outside. Christmas Bear is a warm craft-workshop theme: every surface is felt, every seam is stitched, and the interface stays cream and quiet so the bear keeps the stage. Built from a single hand-made design system — one palette, one stitch, one light source — across lock screen, wallpapers, 86 app icons, settings, messages, dial pad and the control centre.

## Store fields

**Title:** Christmas Bear

**Description (English copy):**

> A felt bear, a red knitted hat and a mug of cocoa by a frosted window. Christmas Bear is a warm HyperOS theme: a parallax lock screen where snow drifts with gravity and the room light warms as the evening goes on, a second quiet lock page one swipe to the left, a cream home wallpaper with room to breathe, 86 app icons stitched on felt plates, and message, dial pad, settings and control-centre surfaces in cream, berry red and pine. Christmas, slowly.

**Tags:** christmas, felt, handmade, bear, cosy, cream, red, winter, minimal

**Notes:** two builds — OS3 (uiVersion 17, miuiAdapterVersion 3.3) and OS2 (uiVersion 16, miuiAdapterVersion 2.1). Canvas 1080 × 2400. Dialog and popup colours are intentionally left to the system.

## System versions

| System | Version | Local package | Copy-ready text |
| --- | --- | --- | --- |
| OS3 (HyperOS 3) | 1.0 | `Christmas Bear (OS3).mtz` (11,085,145 bytes) | [SUBMISSION_OS3.txt](SUBMISSION_OS3.txt) |
| OS2 (HyperOS 2) | 1.0 | `Christmas Bear (OS2).mtz` (11,069,578 bytes) | [SUBMISSION_OS2.txt](SUBMISSION_OS2.txt) |

The two packages share one design source. The OS2 build drops the OS3-only drawables (`*_os3.png`), keeps the same lock-screen MAML, and declares the older adapter so the Theme Editor accepts it on HyperOS 2 devices.

## Files in this folder

- Design cover: `00-cover.jpg` (312,671 bytes)
- Lock screen: `01-lockscreen.jpg` (563,651 bytes)
- Lock screen, quiet page: `01b-quiet-view.jpg` (450,290 bytes)
- Home screen: `02-home.jpg` (458,002 bytes)
- Messages: `03-messages.jpg` (147,630 bytes)
- Settings: `04-settings.jpg` (157,454 bytes)
- Icons: `05-icons.jpg` (417,388 bytes)
- Control centre: `06-control-center.jpg` (165,021 bytes)
- OS3 package: `Christmas Bear (OS3).mtz` (11,085,145 bytes, 602 entries)
- OS2 package: `Christmas Bear (OS2).mtz` (11,069,578 bytes, 597 entries)
- Layered sources: `Christmas_Bear_Layered_PSD.zip` (12,418,864 bytes)

### Inside Christmas_Bear_Layered_PSD.zip

- `Christmas_Bear_Lockscreen.psd` (8,949,295 bytes) — 5 layers: background photograph, falling-snow sprite sheet, felt widget chips, torch and camera buttons, text safe-area guide
- `Christmas_Bear_Home.psd` (9,131,326 bytes) — 3 layers: wallpaper, clock widget 4×2, icon-grid guide
- `Christmas_Bear_Icon_Template.psd` (2,465,145 bytes) — 4 layers: soft shadow, felt plate, embroidered glyph, safe-area guide (1024 × 1024)

## What is inside

**Lock screen (dynamic, MAML).** A photographed lock backdrop with nine independently animated snow sprites (different sizes, speeds, drifts and parallax depths), fine dust motes on the second page, and a warm-light layer whose intensity follows the hour — cooler at noon, candle-warm after dark. Parallax is driven by the gravity sensor. Swipe up to unlock with a lift-and-fade transition: a veil, a warm glow, three expanding rings, a burst of snow, a spray of paper confetti and a rising "MERRY CHRISTMAS" line. Swipe left to a second, near-empty page — cream felt, the bear's ear and paw at the bottom edge, one short line of copy.

**Live widgets.** Two felt chips sit under the date. The left one reads the real weather provider (`content://weather/actualWeatherData/1`) and shows condition icon, temperature and city; the right one reads the calendar provider and shows day, month and weekday. Both are buttons: tapping the weather chip opens the weather app, tapping the calendar chip opens the calendar. The clock opens the clock, the torch and camera circles open torch and camera.

**Taps.** Every hit area is a `Button` with an explicit intent plus an `unlock` fallback, and every hit area carries a `page == 0/1` guard, so one tap produces exactly one action and second-page ghosts cannot fire behind the first page.

**Wallpapers.** Three 1080 × 2400 frames: the lock photo (bear at the window), the home frame (the same bear sitting small in the snow, four-fifths of the canvas left clean for icons and readable labels) and the quiet-page frame (cream felt, a paw and an ear at the bottom edge).

**Icons.** 86 package names, 68 unique designs, covering all 53 store-spec apps — 31 system, 10 overseas, 12 Google. One language: a felt rounded rectangle (radius 0.235 × size), a running stitch inset, a soft drop shadow, and a single embroidered glyph. Six plate colours assign by function — cream, snow, berry red, pine, cocoa, gold — so the grid reads as one quilt rather than 53 unrelated badges. Aliased package names share their plate on purpose; no two different apps share a glyph.

**Settings.** 161 `ic_*` and preference drawables redrawn in the same felt language; every function keeps its own glyph, and on/off pairs differ only by fill state, so nothing repeats. Group cards use a hairline and shadow only — the stitches stay on the icon plates, which keeps a long list calm.

**Messages, dial pad, contacts, control centre.** Cream received bubbles with a caramel hairline, berry-red sent bubbles, felt composer; the dial pad is cream felt keys on a soft snow texture with cocoa digits; the control centre and notification cards are cream with berry-red active toggles and a gold brightness/volume track.

**Palette.** Cream `#FFFBF2` · cream plate `#F7EAD5` · berry red `#B0443C` · pine `#3A6350` · cocoa `#3E2A1D` · caramel `#C5854A` · gold `#E0AD64`.

## Verification & notes

- Package: 602 entries (OS3) / 597 entries (OS2), 11.1 MB each, zip integrity verified, `description.xml` at the root, every `.9.png` passes a nine-patch scan (top and left stretch markers, bottom and right content markers present on all four edges), 0 failures.
- Modules shipped: `lockscreen` (37 files), `wallpaper` (3), `icons` (86), four clock widgets (`clock_2x2`, `clock_2x4`, `clock_3x4`, `clock_4x2`), `com.android.systemui`, `com.android.mms`, `com.android.settings`, `com.android.contacts`, `com.miui.home`, `com.miui.fliphome`, `framework-res`, `framework-miui-res`, `miui.systemui.plugin`.
- Status bar (signal, Wi-Fi, battery), notification shade, quick settings, brightness slider, dial pad, call screen, list headers and message bubbles are all re-tinted from the same palette; brightness is preserved while hue and saturation are remapped, so text contrast never drops below the system default.
- Popups, dialogs, menus, toasts and bottom sheets are left to the system palette on purpose — the theme never half-skins a system dialog.
- Lock-screen geometry was rendered from the shipped `manifest.xml` coordinates, so the preview frames follow the real layout rather than a mock-up.
- Not included in this build: always-on display (`aod`), dynamic wallpaper (`miwallpaper`), boot animation, fonts and ringtones.
- Preview frames are English-only by design (global channel); the theme itself contains no copy besides the lock-screen date, weather and calendar strings, which come from the system.
