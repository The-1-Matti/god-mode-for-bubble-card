# The God Mode for Bubble Card

*[Deutsche Version](README_de.md)*

**One module to style your whole [Bubble Card](https://github.com/Clooos/Bubble-Card) – more than 200 settings, all in the visual editor, no CSS, no YAML.**

Pick one color and get a complete, matching card. Put your own photo behind it – picked with a click. Let a sub-button turn red when a sensor value is too high. Make the whole card flash when a leak sensor triggers. And when one card looks perfect, make it your **Home Style Master** – every other card follows.

![Cards styled with The God Mode](screenshot_cards.png)

> 💬 **Questions, ideas, feedback?** Join the discussion in the Bubble Card Module Store: [The God Mode for Bubble Card – #2754](https://github.com/Clooos/Bubble-Card/discussions/2754)

---

## Contents

- [Why The God Mode?](#why-the-god-mode)
- [Highlights](#highlights)
- [Installation](#installation)
- [Quick start (5 minutes)](#quick-start-5-minutes)
- [Menu structure](#menu-structure)
- [All settings](#all-settings)
- [Examples](#examples)
- [Tips & FAQ](#tips--faq)
- [Updating](#updating)
- [Credits](#credits)
- [License](#license)

---

## Why The God Mode?

Three things I missed in every other module I tried – so I built them in from the start:

### 1. A menu that stays clear – even with 200+ options
Everything is sorted into **sections, sub-sections and expandable groups**. You only open what you need: a quick color change happens in the first section, the fine-tuning waits one level deeper. See the [menu structure](#menu-structure) below.

![Before and after](2_before_after.png)

### 2. Every option can be switched off again – no YAML editing
With most modules, once you have tried a setting you can change it, but never really remove it – you have to delete lines in the YAML code. Not here: **every custom color, every image and every effect has its own on/off switch.** Switch it off and the option is completely gone, the card looks exactly as before. Try anything – nothing sticks.

### 3. Pick images with a click
Card backgrounds and sub-button images are chosen in the **Home Assistant media picker** – browse your folders, tap the picture, done. You can even **upload a photo from your phone** right there. No typing of paths (but you still can if you want). Works with any media folder, e.g. *My media*, no changes to `configuration.yaml` needed.

---

## Highlights

| | |
|---|---|
| 🏠 **Home Style Master** | Style one card, make it the *Home Style Master*, done. Every other card takes over its design. Saved in Home Assistant – same look on every phone, tablet and PC. |
| 🎨 **One color, whole card** | The Theme Creator calculates background, gradient, icon colors, sub-buttons and slider from a single color. |
| 🖼️ **Photos as card background** | Picked with a click in the media picker. High contrast text keeps it readable. |
| 💎 **Glass looks** | Frosted glass (3 strengths), liquid glass and neumorph – for the whole card or separately for card, icon and sub-buttons. |
| 🔘 **12 sub-buttons** | Each with its own color when active, its own image instead of an icon, and 10 animations. |
| 🚦 **Live color scales** | Up to 3 sensors per card color a sub-button between two limits – e.g. 18 °C blue, 26 °C red. |
| 🔤 **38 fonts + any Google font** | Pick from 38 hand-picked fonts or type the name of any of the 1,900+ Google fonts. Loaded automatically, only the ones you use. A second font for state & buttons is possible. |
| 🎬 **Effects** | Pulsing border, morphing background, RGB strip, glass shimmer, security scan, radar ping, heartbeat, flicker, spin – and an **alarm** that flashes red while any entity you choose is on. |

---

## Installation

You need **Bubble Card** and the **Bubble Card Tools** integration (for the module editor).

> ℹ️ You find the module in the Bubble Card Module Store ([post #2754](https://github.com/Clooos/Bubble-Card/discussions/2754)). It is too big for the Store's one-click install (GitHub posts are limited to 65,536 characters, the module has about 130,000). It is listed in the Store, but installed with *"Manual install"* – it takes one minute:

1. Open [`god_mode.yaml`](god_mode.yaml) here on GitHub and copy the whole content (button *"Copy raw file"* at the top right of the file).
2. In Home Assistant open any Bubble Card in the card editor → **Modules** → **Import from YAML**, paste it and click **Import Module**.
3. **Reload the page and clear the browser cache.** In the Home Assistant app: *Settings → Companion app → Troubleshooting → Reset frontend cache*. Bubble Card keeps modules in the browser – without this step you may still see an old version.
4. Enable **The God Mode for Bubble Card** on a card and open its settings.

*Alternative:* copy `god_mode.yaml` to `/config/bubble_card/modules/` and reload the page.

---

## Quick start (5 minutes)

1. Open a Bubble Card, enable the module.
2. **🎨 Theme Creator** → switch on **✨ MAGIC BUTTON**, pick a **base color**. The card is styled.
3. Pick a **light & shadow preset**, e.g. *Frost: Midi* or *Neumorph*.
4. Optional: **🖼️ Choose card background** and tap a photo.
5. **🛠️ Manual settings → 🔤 Text & labels** → choose a font and switch on **High contrast** if you use a photo.
6. Happy? **🏠 Home Style** → switch on **💾 Home Style Master**.
7. On every new card: just pick a color (and a photo) – the rest comes from your Home Style Master.

---

## Menu structure

![Menu structure of The God Mode](0_menu_structure.png)

```
The God Mode for Bubble Card
│
├── 🏠 Home Style
│     Use Home Style · 💾 Home Style Master
│
├── 🎨 Theme Creator (Magic)
│     ✨ Magic button · base color
│     ├── 🎨 Second color for gradient (optional)
│     brightness · color dynamics · opacity · gradient · light & shadow preset
│     🖼️ card background (picker / path / off) · 🚀 theme has priority
│
├── 🛠️ Manual settings
│     ├── 📐 1. Spacing, shape & opacity
│     ├── 🔤 2. Text & labels
│     ├── 🌓 3. Light, shadow & gradient
│     │     └── 🌈 Gradient
│     └── 🎨 4. Colors & tap effect
│
├── 🔘 Sub-buttons (active state, images & animation)
│     ├── Button 1 … Button 5
│     │     entity · color when active · 🖼️ image (picker / path / off)
│     │     └── 🎬 Button animation
│     └── ➕ More sub-buttons (6 to 12)
│           └── Button 6 … Button 12
│
├── 🚦 Dynamic sensor color scales
│     scale 1
│     └── scale 2
│           └── scale 3
│
└── 🎬 Special effects
      🚦 only animate when ON
      ├── 🃏 Card effects (background & border)
      │     choose effect · settings for glow, morphing, RGB, shimmer, scan
      ├── 🎯 Icon effects
      │     choose effect · settings for radar, heartbeat, flicker, spin
      └── 🛎️ Alarm settings (card and icon)
```

---

## All settings

### 🏠 Home Style

| Setting | What it does |
|---|---|
| **Use Home Style** (on by default) | Every setting this card does not set itself comes from the Home Style Master. |
| **💾 Home Style Master** | This card becomes the template for all cards: its design (theme, manual settings, effects) is saved in Home Assistant for all cards, users and devices. Changes on this card are saved automatically. |

- Settings of a card **always win** over the Home Style.
- Not part of the Home Style: images, entities, sub-buttons, color scales – they are different on every card anyway.
- Saving needs an **admin** user. Using it works for everyone.
- **Only one card can be the Home Style Master.** To move it, switch it off on the old card first – or switch it off and on again on the new card, then the new card takes over.
- Prefer code? At the top of the module is a `HOME_STYLE` block for your own defaults (order: code block → Home Style Master → card).

### 🎨 Theme Creator (magic)

The fast way: one switch, one color, a complete design.

| Setting | What it does |
|---|---|
| **✨ MAGIC BUTTON** | Turns the theme on. |
| **1. Base color** | The color everything is calculated from. |
| **2. Second color** (optional) | A second color for a two-color gradient. Overrides the automatic color dynamics. |
| **Overall brightness** | −50 (darker) to +50 (lighter). |
| **Color dynamics** | Only with one color: 0 = flat, 100 = full light/dark range of your color. |
| **Global opacity** | Transparency of background and slider. |
| **Gradient / position** | Radial (center, top left, bottom right) or linear (0°, 45°, 90°). |
| **Light & shadow preset** | Off (flat), liquid glass, neumorph (soft grip), frost mini / midi / max. |
| **🖼️ Choose card background** | Tap an image in the media picker (any folder, upload possible). Switch *"Don't use the chosen image"* to remove it again. |
| **Custom card background** | …or type an image path, e.g. `/local/pics/my_card.jpg`. |
| **🚀 Theme has priority** | Ignores manual design settings (font, border etc. still apply). |

### 🛠️ Manual settings

Fine-tuning for everything – works with or without the theme.

**📐 1. Spacing, shape & opacity** – corner radius, background blur, opacity of color 1 / color 2 / slider, space above / between / below the bottom button rows, sub-button height (bottom rows only or all sub-buttons).

**🔤 2. Text & labels** – **38 fonts** in 6 styles (script, tech, modern, retro, classic, special) **or any Google font by name** (e.g. *Redaction 35*), loaded automatically – nothing to install; optional **second font for state & buttons** (same layout: font group → font), switch "font 1 for the title only", italic, bold, **high contrast** (black outline – readable on photos), text glow (not together with high contrast), sizes for title, subtitle and sub-buttons, custom text color.

**🌓 3. Light, shadow & gradient** – style for all elements or separately for main card, main icon and sub-buttons (frosted glass, liquid glass, soft grip, off), light/shadow size and brightness, custom light color, gradient (linear/radial, rotation, position, share of color 1 and 2, reverse).

**🎨 4. Colors & tap effect** – glow when tapping (color, duration), custom main icon color, main icon background, sub-button background.

Every custom color has its own *"Use custom …?"* switch – off means: back to automatic.

### 🔘 Sub-buttons 1 to 12

For each of the 12 sub-buttons:

| Setting | What it does |
|---|---|
| **Entity / attribute** | When this entity is on (or > 0), the sub-button is "active". |
| **Color when active** | Own color for the active state (with on/off switch). |
| **🖼️ Choose image / image path** | A picture instead of the icon – tap it in the media picker or type a path. E.g. a logo, a photo of the device, a room. |
| **Hide icon / hide label** | For clean picture buttons. |
| **Animation when active** | Glow, RGB strip, glass shimmer, security scan, radar ping, heartbeat, flicker, spin, **alarm (flashing red)**. |

> ⚠️ Sub-buttons are counted **top row first, then the bottom rows**, from left to right.

### 🚦 Dynamic sensor color scales

Up to **3 scales per card**. Each one colors a sub-button of your choice (1–12) depending on a sensor value:

- sensor entity (or an attribute, e.g. `volume_level`)
- lower limit + color, upper limit + color – values in between get a smooth mix

### 🎬 Special effects

| | Effects |
|---|---|
| 🚦 **Only animate when the main entity is ON** | Effects only run while the card's entity is on. |
| 🃏 **Card effects** (background & border) | 🌟 Pulsing border (glow) · 🌊 Morphing (wavy background) · 🌈 RGB gamer strip · ✨ Premium glass shimmer · 🚨 Security scan (laser beam) · 🛎️ Alarm (flashing red) |
| 🎯 **Icon effects** | 📡 Radar ping · ❤️ Heartbeat · ⚠️ System error / flicker (icon + title) · ⚙️ Spin · 🛎️ Alarm (flashing red) |
| 🛎️ **Alarm settings** (card and icon) | **Own trigger entity** (e.g. a leak or smoke sensor) – then the alarm only flashes while that entity is on, independent of the card's entity. Blink speed, red opacity. |

Every effect has its own settings: speed, size, intensity, color, direction and **"sync cards"** (all cards move in step, or each one on its own).

---

## Examples

**Room card with a photo** – a light card for the living room with a photo of the room as background (picked with a click), theme color matching the photo, high contrast text, frosted glass.

**Climate card with color scale** – the room temperature sub-button turns from blue (18 °C) to red (26 °C), the humidity sub-button from orange (30 %) to green (50 %).

**Leak or smoke warning** – card effect *Alarm*, alarm entity `binary_sensor.water_leak` or `binary_sensor.smoke`: the card flashes red only while there is a problem – the rest of the time it looks completely normal.

**Washing machine** – icon effect *Spin* while the machine is running, *Radar ping* on a sub-button when it is finished.

**Garage door** – card effect *Security scan* while the door is open.

**Media card** – sub-buttons with radio station or playlist logos as images, glow on the one that is playing. Tip: the companion module **Music Picker** (coming soon) adds a whole picture menu of stations and playlists to your media card.

**Whole dashboard in one style** – style one card, make it the Home Style Master, then only set color and photo on all others.

---

## Tips & FAQ

**I changed something but don't see it.** Reload the page and clear the browser cache (see installation, step 3).

**The image from "My media" doesn't show.** Reload once – images from media folders are unlocked by Home Assistant in the background and appear a moment later.

**My Home Style is not saved.** You need an admin user. And only one card can be the Home Style Master – the browser console shows which card it is.

**A card ignores the Home Style.** It sets that value itself (card settings always win) – or *"Use Home Style"* is off.

**Text glow doesn't show.** High contrast is on – it wins over glow.

**Do I have to install the fonts?** No. The module loads every font you use automatically from Google Fonts (internet needed) – the 38 in the list and any other Google font you type in. Type the name exactly as on fonts.google.com; simple capitalization mistakes are corrected ("redaction 35" → "Redaction 35"). If a name is not found, the card shows "⚠ Font not found". Prefer not to contact Google? Switch off *"Load fonts automatically"*.

**How do I get rid of a setting?** Use its on/off switch (*"Use custom …?"*, *"Don't use the chosen image"*, effect *Off*). No YAML editing needed.

---

## Updating

Import the new `god_mode.yaml` again (or replace the file) and reload the page. Your card settings stay.

---

## Credits

It all started with the **Frosted Glass** module by **Pscharumbel** – I tried to adapt it until it did everything I wanted, hit its limits and rewrote everything from scratch. The liquid glass basics come from **Liquid Glass** by **ken-hacs-2025**. Thank you both!

Made with ❤️ by **The-1-Matti**.

## License

MIT – see [LICENSE](LICENSE).
