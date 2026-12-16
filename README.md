# The God Mode for Bubble Card

*[Deutsche Version](README_de.md)*

**One module to style your whole [Bubble Card](https://github.com/Clooos/Bubble-Card) – more than 200 settings, all in the visual editor, no CSS needed.**

Pick one color and get a complete, matching card. Put your own photo behind it. Let a sub-button glow red when your water temperature is too high. Make the whole card flash when a leak sensor triggers. And when one card looks perfect, make it your **home style** – every other card follows.

![Cards styled with The God Mode](screenshot_cards.png)

---

## Contents

- [Highlights](#highlights)
- [Installation](#installation)
- [Quick start (5 minutes)](#quick-start-5-minutes)
- [All settings](#all-settings)
  - [🏠 Home style](#-home-style)
  - [🎨 Theme Creator (magic)](#-theme-creator-magic)
  - [🛠️ Manual settings](#️-manual-settings)
  - [🔘 Sub-buttons 1 to 12](#-sub-buttons-1-to-12)
  - [🚦 Dynamic sensor color scales](#-dynamic-sensor-color-scales)
  - [🎬 Special effects](#-special-effects)
- [Examples](#examples)
- [Tips & FAQ](#tips--faq)
- [Updating](#updating)
- [Credits](#credits)
- [License](#license)

---

## Highlights

| | |
|---|---|
| 🏠 **Home style** | Style one card, switch on *"This card is the home style"*, done. Every other card takes over its design. Saved in Home Assistant – same look on every phone, tablet and PC. |
| 🎨 **One color, whole card** | The Theme Creator calculates background, gradient, icon colors, sub-buttons and slider from a single color. |
| 🖼️ **Your photos as card background** | Pick an image from any media folder, or upload it from your phone right in the picker. High contrast text keeps it readable. |
| 💎 **Glass looks** | Frosted glass (3 strengths), liquid glass and neumorph – for the whole card or separately for card, icon and sub-buttons. |
| 🔘 **12 sub-buttons** | Each with its own color when active, its own image instead of an icon, and 10 animations. |
| 🚦 **Live color scales** | Up to 3 sensors per card color a sub-button between two limits – e.g. 22 °C blue, 27 °C red. |
| 🎬 **Effects** | Pulsing border, morphing background, RGB strip, glass shimmer, security scan, radar ping, heartbeat, flicker, spin – and an **alarm** that flashes red while any entity you choose is on. |

---

## Installation

You need **Bubble Card** and the **Bubble Card Tools** integration (for the module editor).

> ℹ️ The module is too big for the Module Store's one-click install (GitHub posts are limited to 65,536 characters, the module has about 130,000). It is listed in the Store, but installed with *"Manual install"* – it takes one minute:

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
4. Optional: **🖼️ Choose card background** and select a photo.
5. **🛠️ Manual settings → 🔤 Text** → choose a font and switch on **High contrast** if you use a photo.
6. Happy? **🏠 Home style** → switch on **"This card is the home style"**.
7. On every new card: just pick a color (and a photo) – the rest comes from your home style.

---

## All settings

### 🏠 Home style

| Setting | What it does |
|---|---|
| **Use home style** (on by default) | Every setting this card does not set itself comes from the home style. |
| **💾 This card is the home style** | Saves the design of this card (theme, manual settings, effects) in Home Assistant for all cards, users and devices. Changes on this card are saved automatically. |

- Settings of a card **always win** over the home style.
- Not part of the home style: images, entities, sub-buttons, color scales – they are different on every card anyway.
- Saving needs an **admin** user. Using it works for everyone.
- **Only one card can be the home style.** To move it to another card, switch it off on the old card first – or switch it off and on again on the new card, then the new card takes over.
- Prefer code? At the top of the module is a `HOME_STYLE` block for your own defaults (order: code block → saved home style → card).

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
| **🖼️ Choose card background** | Image from any media folder (upload possible there). |
| **Custom card background** | …or an image path, e.g. `/local/pics/my_card.jpg`. |
| **🚀 Theme has priority** | Ignores manual design settings (font, border etc. still apply). |

### 🛠️ Manual settings

Fine-tuning for everything – works with or without the theme.

**📐 1. Spacing, shape & opacity** – corner radius, background blur, opacity of color 1 / color 2 / slider, space above / between / below the bottom button rows, sub-button height (bottom rows only or all sub-buttons).

**🔤 2. Text & labels** – font (Default, Satisfy, Audiowide, Orbitron, Share Tech Mono), apply to title only or everything, italic, bold, **high contrast** (black outline – readable on photos), text glow (not together with high contrast), sizes for title, subtitle and sub-buttons, custom text color.

**🌓 3. Light, shadow & gradient** – style for all elements or separately for main card, main icon and sub-buttons (frosted glass, liquid glass, soft grip, off), light/shadow size and brightness, custom light color, gradient (linear/radial, rotation, position, share of color 1 and 2, reverse).

**🎨 4. Colors & tap effect** – glow when tapping (color, duration), custom main icon color, main icon background, sub-button background.

### 🔘 Sub-buttons 1 to 12

For each of the 12 sub-buttons:

| Setting | What it does |
|---|---|
| **Entity / attribute** | When this entity is on (or > 0), the sub-button is "active". |
| **Color when active** | Own color for the active state. |
| **Choose image / image path** | Show a picture instead of the icon – e.g. a radio station logo. |
| **Hide icon / hide label** | For clean picture buttons. |
| **Animation when active** | Glow, RGB strip, glass shimmer, security scan, radar ping, heartbeat, flicker, spin, **alarm (flashing red)**. |

> ⚠️ Sub-buttons are counted **top row first, then the bottom rows**, from left to right.

### 🚦 Dynamic sensor color scales

Up to **3 scales per card**. Each one colors a sub-button of your choice (1–12) depending on a sensor value:

- sensor entity (or an attribute, e.g. `volume_level`)
- lower limit + color, upper limit + color – values in between get a smooth mix

*Example:* water temperature, 22 °C = blue, 27 °C = red.

### 🎬 Special effects

| | Effects |
|---|---|
| 🚦 **Only animate when the main entity is ON** | Effects only run while the card's entity is on. |
| 🃏 **Card effects** (background & border) | 🌟 Pulsing border (glow) · 🌊 Morphing (wavy background) · 🌈 RGB gamer strip · ✨ Premium glass shimmer · 🚨 Security scan (laser beam) · 🛎️ Alarm (flashing red) |
| 🎯 **Icon effects** | 📡 Radar ping · ❤️ Heartbeat · ⚠️ System error / flicker (icon + title) · ⚙️ Spin · 🛎️ Alarm (flashing red) |
| 🛎️ **Alarm settings** (card and icon) | **Own trigger entity** (e.g. a leak sensor) – then the alarm only flashes while that entity is on, independent of the card's entity. Blink speed, red opacity. |

Every effect has its own settings: speed, size, intensity, color, direction and **"sync cards"** (all cards move in step, or each one on its own).

---

## Examples

**Aquarium card** – base color per tank, photo of the tank as background, high contrast text, temperature sub-button with a color scale 22–27 °C.

**Leak warning** – card effect *Alarm*, alarm entity `binary_sensor.water_leak`: the card flashes red only while there is water.

**Media card** – sub-buttons with radio station logos as images, glow on the station that is playing.

**Whole dashboard in one style** – style one card, make it the home style, then only set color and photo on the others.

---

## Tips & FAQ

**I changed something but don't see it.** Reload the page and clear the browser cache (see installation, step 3).

**The image from "My media" doesn't show.** Reload once – images from media folders are unlocked by Home Assistant in the background and appear a moment later.

**My home style is not saved.** You need an admin user. And only one card can be the home style – check the browser console for a hint which card it is.

**A card ignores the home style.** It sets that value itself (card settings always win) – or *"Use home style"* is off.

**Text glow doesn't show.** High contrast is on – it wins over glow.

---

## Updating

Import the new `god_mode.yaml` again (or replace the file) and reload the page. Your card settings stay.

---

## Credits

It all started with the **Frosted Glass** module by **Pscharumbel** – I tried to adapt it until it did everything I wanted, hit its limits and rewrote everything from scratch. The liquid glass basics come from **Liquid Glass** by **ken-hacs-2025**. Thank you both!

Made with ❤️ for my aquariums by **The-1-Matti**.

## License

MIT – see [LICENSE](LICENSE).
