# Prava Labs brand system

The identity is generated, not hand-cut. One glyph drawing + one tokens entry per
product; everything else — tiles, variants, every size — is produced by the generator.

## The system

- **Mark:** the "Core P" — a geometric P holding a solid core dot (your data, inside,
  never leaving). Only the studio mark carries the full spectrum.
- **Palette (the Prava Spectrum):** teal `#00D4AA` → cyan `#00B8FF` → blue `#3A92FF`
  → violet `#7C5CFC`.
- **The dot names the kind, not the product.** Every product declares a `kind` in
  `tokens.json`, and the kind supplies the core dot's colour:

  | Kind | Core | Products |
  |---|---|---|
  | `app` — Everyday App | teal `#00D4AA` | TradeSocial · BoatNavi · Waypoint · Mavee · Pravida · Timekeeper · EchoBridge · PrintRelay · ScreenShare · Capsule Studio |
  | `tool` — Developer Tool | cyan `#00B8FF` | Toolport · SwiftMind |
  | `enterprise` — Enterprise Platform | violet `#A78BFA` | — |

  **The kind is who the product is for, never what it does or where it runs.** Everyday
  apps are for anyone with an Apple device — a Mac utility like PrintRelay included; developer
  tools are for people who build software. App Store categories (Utilities, Productivity …)
  belong in each page's JSON-LD, not in a colour: per-category hues are how the family once
  drifted into four near-identical violets. Devices are not a kind either — Mavee and Pravida
  run on four platforms each — so the site's device filters stay neutral, not teal and cyan
  (Nov 2026: PrintRelay and ScreenShare moved from `tool` to `app` on this rule).
  A reader can tell what a product *is* before reading its name. Products are told
  apart by their glyph, which is the part actually drawn for them. The three hues sit
  29° and 58° apart, so no two kinds read as one colour; blue `#3A92FF` is unassigned
  and held for a fourth kind. The studio mark is the exception: it carries the full
  spectrum gradient, and no kind.
- **Icon rules:** navy squircle, white line-work on a shared 256 grid (stroke ≈ 17–20,
  round caps), one core dot per glyph. **The tile belongs to the kind, not the product** —
  everyday apps sit on a teal-leaning navy, developer tools on a cyan navy, enterprise on
  a violet navy — so tile and dot say the same thing. All three sit at the same brightness
  (luminance ≈ 40–80 on the tile), which is the midpoint between the near-black tile the
  family launched with and the vivid blue of the original marks: bright enough to read
  as a tile on a black page, dark enough that every dot still clears 4:1 on its own tile.
  No product gets its own tile.

## Generate

```bash
node brand/generate.mjs            # everything
node brand/generate.mjs toolport   # one product
```

PNG output needs `rsvg-convert` (`brew install librsvg`); without it you still get SVGs.

`python3 brand/tools/sheet.py` then rebuilds `brand/sheet.html`, the whole family on one
page (icons at Dock size, the kinds, palette, icon rules and variants), from the generated set. App icons on the sheet are each product's `AppIcon.icon` rendered by Icon Composer's `ictool` (needs Xcode; Pillow, if installed, converts its 16-bit PNGs to 8-bit, about a third the size), so the sheet shows the glass edge the apps ship. The flat variants and the measured anatomy stay flat; without ictool the sheet falls back to the flat `icon.svg`.

Per product, `dist/<id>/` contains:

| File | Use |
|---|---|
| `icon.svg` + `icon-{16…1024}.png` | squircle icon, transparent corners — web, favicons, docs |
| `appstore.svg` / `appstore-1024.png` | full-bleed square, no rounding — App Store Connect (Apple applies the mask) |
| `icon-mono.svg` | white core — one-colour contexts |
| `icon-light.svg` | the **light tile**: navy ink and the darker core on `#f2f6fd`. For placing the icon on a light background — it is not a light-mode app icon; the app icon is `icon.svg` in every mode |
| `icon-tint.svg` | product-hue tinted tile (iOS 18 tinted mode reference) |
| `glyph-on-dark.svg` | bare glyph, no tile, **white ink** — for dark grounds: lockups, headers |
| `glyph-on-light.svg` | bare glyph, no tile, **navy ink** — for light grounds |

Variants are named for the ground they sit on, never for the colour of their ink.
| `icon-macos.svg` / `macos-{16…1024}.png` | Mac apps on macOS 15 and earlier — the tile inset on Apple's 824-in-1024 grid, since old macOS applies no mask of its own. Opt in with `"macos": true`. On macOS 26+ ship `AppIcon.icon` instead |
| `AppIcon.icon/` | **The app icon for iOS, iPadOS, macOS and watchOS 26+.** An Icon Composer file: the tile as the background fill, the ink and the core dot as two glass layers. Xcode renders every platform, size and appearance (default, dark, clear, tinted) from it and generates flat PNGs for older OS versions. Add it to the app target and delete `AppIcon.appiconset`; with xcodegen declare it as `type: file`, `buildPhase: resources`, and exclude it from the folder scan |
| `AppIcon.appiconset/` | Classic asset catalog, for toolchains before Xcode 26 or anywhere an `AppIcon.icon` can't go: every iPhone and iPad slot (20–83.5 pt at each scale) plus the 1024 App Store icon, with `Contents.json`. Rendered from the full-bleed `appstore.svg` with no alpha channel, since the system applies the mask and App Store Connect rejects alpha. Flat — no glass edge, no dark or tinted appearance — so on Xcode 26+ ship `AppIcon.icon` instead, and keep only one of the two in a target. Opt in with `"appiconset": true` |
| `menubar-template.svg` / `menubar-template-{18,36,54,128}.png` | Mac menu-bar apps — the bare glyph in black on transparent, built for the menu bar's 22 pt working area: the same stroked drawing as the Dock icon, outlined with `tools/outline.py --stroke-scale <menubarStroke>` (default 1.5 → ≈ 1.8 pt strokes at 18 pt, the weight of the system's extras) and drawn at `menubarInset` (1.15 → ink fills ≈ 16 of the 18 pt box; the Dock glyph keeps air for its tile, the menu bar has none to spare). The app ships 18/36/54 as a 1x/2x/3x template imageset and marks it `isTemplate`; AppKit tints it. Opt in with `"menubar": true`; the heavier outline lives in `glyphs/<id>.menubar.svg` and is regenerated from `glyphs/stroked/<id>.svg`, never drawn by hand. The template is centred on its **ink**, not on the glyph's grid: the menu bar has no tile, so a glyph that sits off the grid centre on purpose still fills its 18 pt box evenly |
| `menubar-template-idle.svg` / `-{18,36,54,128}.png` | Only for a glyph with **stated ink**: strokes marked `data-state="<name>"` in the stroked drawing belong to an app state (no current product has any). The idle template leaves them out; the full template has them; both are centred on the idle ink, so the drawing does not move when the state flips. The app swaps the two images |
| `layers/` | the same three layers as loose SVG + 1024 PNG (`tile`, `glyph`, `core`) for hand assembly in Icon Composer or any other layered format |

## Icons on the website

The site shows each product the way its app looks on device, so its icons are rendered
from `dist/<id>/AppIcon.icon` (the file every app ships), not taken from the flat
`icon-*.png` set, whose ink is plain white with no glass. Render with Xcode's Icon
Composer tool, then scale to the site's sizes (`<id>-icon.png` 256 for the home card;
`<id>/images/icon.png` 512, `favicon.png` 256, `apple-touch-icon.png` 180):

```bash
"/Applications/Xcode.app/Contents/Applications/Icon Composer.app/Contents/Executables/ictool" \
  brand/dist/<id>/AppIcon.icon --export-image --output-file <id>-1024.png \
  --platform macOS --rendition Default --width 1024 --height 1024 --scale 1
```

Re-render whenever a product's glyph or `AppIcon.icon` changes.

## Why layers

Apple's icons are layered. The system draws a live glass edge, highlight and shadow on
each layer, adapted to whatever sits behind the icon, which is why Xcode's tile reads
on a dark Mac Dock and a frosted iPad Dock alike. A flat PNG gets none of that: its edge
is only the tile's own colour, and every flat tile matches some Dock somewhere — the
family navy vanished on the dark Mac Dock, and a lifted tile vanished on the iPad's
(Sep 2026). The HIG's rules follow from this: one design on every platform, no baked
highlights or rims, let the system handle the effects. So the tile colour stays what
the brand says, and the edge comes from `AppIcon.icon`.

## Adding a new product

1. Add an entry to `tokens.json` — `name`, `glyph`, and its `kind`
   (`app` / `tool` / `enterprise`), which is where every colour comes from. Naming a
   `core` on the product itself overrides the kind, so do it only with a reason.
2. Draw `glyphs/stroked/<id>.svg`: a 256-viewBox fragment, white line-work with round caps,
   plus **exactly one** core dot (`fill="__CORE__"`) placed where the product's meaning
   lives. Draw it at whatever size reads well; the next step sizes it. Strokes (or a group)
   that should appear only in one app state carry `data-state="<name>"`; the icon shows them
   always, the menu bar gets a template with and without them. For a menu-bar app, check the
   drawing at the menu bar's weight first: strokes there are 1.5× heavier, so two arcs closer
   than about 36 units fuse into one.
3. `python3 brand/tools/outline.py brand/glyphs/stroked/<id>.svg` writes `glyphs/<id>.svg`
   with every stroke baked into filled outline geometry (`pip install shapely svgpathtools`
   once). **Never hand-edit `glyphs/<id>.svg`**: macOS 26's live icon renderer draws
   stroked circles as rounded squares and ignores round caps, so the file the generator
   reads must contain fills only. The conversion is checked at 1024 px: every glyph came
   out within 0.2% of its stroked ink. Toolport's outline was drawn by hand and has no
   stroked source; PrintRelay's is traced from the SF Symbol "printer" and has none either.
4. `node brand/generate.mjs <id>`, then **measure, don't eyeball**. Every product is
   held to the same three numbers on the rendered 1024 icon: the glyph's ink fills
   **66%** of the tile (Apple's own glyphs sit at 62–70%), the line is **68 px**, the
   dot is **60 px** radius, and the ink's bounding box is **centred on the tile to
   within 2 px**. Set `glyphInset` for the fill, scale the glyph's stroke widths and
   dot radius to hit the line and dot, and wrap the fragment in
   `<g transform="translate(dx dy)" data-centre="1">` for the centring. Every existing
   glyph carries that translate; it is the record of how far off-centre the hand
   drawing was. SwiftMind sits at 70%: its pins are what the measurement sees, and
   the body they surround is what the eye sees, so it needs the extra to *look* equal.
   PrintRelay keeps its dot at **39 px**: the dot is the printer's status light, and the
   space between the printer's top and its paper tray only fits a dot that size. At 60 px
   it comes within 3 px of the tray at 1024 and merges into it at 32 px (Nov 2026).

Design intent per existing glyph: TradeSocial — rising line, core at the pivot ·
Toolport — hub routing to servers, core at the junction · Pravida — shield, core protected inside · Waypoint — the destination
pin, core at the point you actually reach · BoatNavi — the vessel underway over water,
core at the boat · SwiftMind — the chip, core inside it, because the model never leaves
your silicon · Mavee — the day as one loop, core on what matters. · Timekeeper — the clock at ten past ten, its hands a check mark, core at the pivot: the day's time reviewed and approved, held where the hours turn. · EchoBridge — two speech bubbles in conversation, core inside the reply that reaches you: what they said, in your own language. · PrintRelay — the system printer, traced from the SF Symbol so the Dock icon and the menu bar (which uses the symbol itself) show the same printer, core as its status light. · ScreenShare — the screen you're reaching from your iPad, you in front of it, your shoulders breaking its frame: the core is your head, on the picture, because the person at the other end of the screen is you. It borrows the idea of Apple's Screen Sharing icon (a screen and a person), not its drawing; Apple's windows were left out, since at the family's line weight they crowd the head and read as a face. · Capsule Studio — the base station's tower seen from the front, its Wi-Fi on its face, core as the status light, low at the right where the real one sits: the box is alive and answering. The Wi-Fi arcs are drawn at 44 px, not the family's 68: two arcs at full weight do not fit inside the tower (Dec 2026).
