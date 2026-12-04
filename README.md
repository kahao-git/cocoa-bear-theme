# Xiaomi Global Themes · Theme Portfolio

Five complete themes for Xiaomi Global (HyperOS 3 / HyperOS 2), each kept in its own folder with the same structure: preview frames, cover, README, verification record, layered PSD and the importable package.

## Index

| Folder | Theme | Direction | Preview |
| --- | --- | --- | --- |
| `主题/001 - 卡通 IP 形象主题` | Cocoa Bear | Plush bear IP, cream and maple-brown autumn palette | 640 × 1422 |
| `主题/002 - Moody Ocean 情绪海洋` | Moody Ocean | Cinematic grey-blue seascape, dynamic lock screen, frosted glass | 1080 × 2400 |
| `主题/003 - Siam Serenity` | Siam Serenity | Southeast Asian coastline, sunset coral and jungle emerald, dynamic lock screen with weather and calendar widgets | 1080 × 2400 |
| `主题/004 - Tropical Breeze` | Tropical Breeze | Dew drop macro on a lotus leaf, bokeh sea, emerald / ocean blue / coral / sand, single-dispatch lock screen taps | 1080 × 2400 |
| `主题/005 - Christmas Bear` | Christmas Bear | Hand-stitched felt Christmas: cocoa bear in a Santa hat, animated snow, 86 stitched icons, cream / berry / pine system skin, OS2 + OS3 builds | 1080 × 2400 |

```
主题/
├── 001 - 卡通 IP 形象主题/
│   ├── 01-lockscreen.jpg ~ 05-icons.jpg
│   ├── 封面.jpg
│   ├── README.md
│   ├── SUBMISSION_OS3.txt / checks.json / materials.json
│   └── cocoa-bear-theme_Layered_PSD.zip      # layered PSD archive
├── 002 - Moody Ocean 情绪海洋/
│   ├── 01-lockscreen.jpg ~ 05-icons.jpg
│   ├── 封面.jpg
│   ├── README.md
│   ├── Moody Ocean 情绪海洋.mtz                # importable theme package
│   └── Moody Ocean 情绪海洋_Layered_PSD.zip     # layered PSD archive
├── 003 - Siam Serenity/
│   ├── 01-lockscreen.jpg / 01b-lockscreen-quiet.jpg / 02-home.jpg
│   ├── 03-messages.jpg / 04-settings.jpg / 05-icons.jpg
│   ├── 封面.jpg
│   ├── README.md
│   ├── VERIFICATION.txt                        # nine-patch scan, inventory, limitations
│   ├── Siam Serenity.mtz                       # importable theme package, 8.9 MB
│   └── Siam Serenity_Layered_PSD.zip           # 4 layered PSDs
├── 004 - Tropical Breeze/
│   ├── 00-cover.jpg / 01-lockscreen.jpg / 01b-quiet-view.jpg
│   ├── 02-home.jpg / 03-messages.jpg / 04-settings.jpg
│   ├── 05-icons.jpg / 06-control-center.jpg
│   ├── README.md
│   ├── SUBMISSION_OS3.txt                      # copy-ready store text
│   ├── Tropical Breeze.mtz                     # importable theme package, 8.75 MB
│   └── Layered_PSD.zip                         # 5 layered PSDs
└── 005 - Christmas Bear/
    ├── 00-cover.jpg / 01-lockscreen.jpg / 01b-quiet-view.jpg
    ├── 02-home.jpg / 03-messages.jpg / 04-settings.jpg
    ├── 05-icons.jpg / 06-control-center.jpg
    ├── README.md
    ├── SUBMISSION_OS3.txt / SUBMISSION_OS2.txt   # copy-ready store text
    ├── Christmas Bear (OS3).mtz                  # importable package, 11.1 MB
    ├── Christmas Bear (OS2).mtz                  # importable package, 11.1 MB
    └── Christmas_Bear_Layered_PSD.zip            # 3 layered PSDs
```

## Notes

- All packages target the Global channel: `resourceType=theme`; 001–004 plus 005 (OS3) use `uiVersion=17`, `miuiAdapterVersion=3.3`, and 005 (OS2) ships a second build at `uiVersion=16`, `miuiAdapterVersion=2.1`.
- `.mtz` files are standard zip containers (root `description.xml` + module folders + `preview/`) without a signature, intended for local import and Theme Editor testing on HyperOS 3 Global.
- Layered PSDs are 8-bit RGBA at 1080 × 2400 (001 keeps its original 640 × 1422 export size) and open directly in Photoshop or Affinity Photo.
- 003 ships a dynamic MAML lock screen (time- and sensor-driven motion, second quiet page, live weather and calendar widgets), 53 store-spec icons over 86 package names, rebuilt system panels, and SMS bubbles.
- 004 ships a parallax lock screen driven by the gravity sensor with animated dew ripple and bokeh, a quiet second page, 86 icons on one ocean-to-sand gradient plate, 73 redrawn settings glyphs, and cream panel surfaces. Its lock screen routes every touch through one `tapZone` variable so a single tap opens exactly one app — torch, camera, weather, calendar or clock. Popups and dialogs are left to the system palette.
- 005 ships a hand-stitched felt system: a lock screen where nine snow sprites drift with the gravity sensor over an hour-driven warm light, live weather and calendar chips, a swipe-left quiet page, an unlock burst of snow and confetti, 86 app icons (68 designs) on stitched felt plates, 161 redrawn settings glyphs with no duplicates, rebuilt message bubbles, dial pad and control centre, and two importable packages (OS3 11.1 MB / OS2 11.1 MB) built from one source. Dialogs and popups stay native.

## License

Design and assets by kahao-git. For personal use and portfolio display; please do not resell or redistribute commercially.
