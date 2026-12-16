# The God Mode for Bubble Card

One module to style your whole [Bubble Card](https://github.com/Clooos/Bubble-Card) – no CSS needed. Everything is set in the visual editor.

![Cards styled with The God Mode](screenshot_cards.png)

## Features

- 🏠 **Home style** – style one card, switch on *"This card is the home style"*, and every other card takes over its design. Settings of a card always win. Stored in Home Assistant, so it works on all devices and for all users.
- 🎨 **Theme Creator (magic)** – pick one color and get a complete matching card: gradient, icons, sub-buttons and slider in matching shades. Presets for light & shadow: frosted glass, liquid glass, neumorph.
- 🖼️ **Card background images** – pick an image from any media folder (e.g. *My media*) or enter a path. Upload from your phone directly in the media picker.
- 🛠️ **Manual settings** – spacing, corner radius, blur, opacity, fonts, text size and color, high contrast text (readable on images), shadows, gradients, tap glow, sub-button height.
- 🔘 **Sub-buttons 1 to 12** – color when active, own image instead of an icon, hide icon or label, 9 animations (glow, RGB strip, shimmer, security scan, radar ping, heartbeat, flicker, spin, alarm).
- 🚦 **Dynamic color scales** – up to 3 sensors per card color a sub-button between two limits (e.g. water temperature from blue to red).
- 🎬 **Special effects** – card effects (pulsing border, morphing background, RGB strip, glass shimmer, security scan, alarm) and icon effects (radar ping, heartbeat, flicker, spin, alarm). Optionally only while the entity is on, or for the alarm while any entity you choose is on.

## Installation

You need Bubble Card (and the Bubble Card Tools integration for the module editor).

1. Open [`god_mode.yaml`](god_mode.yaml) and copy its whole content (button *Copy raw file*).
2. In Home Assistant open any Bubble Card in the card editor → **Modules** → **Import from YAML**, paste it and click **Import Module**.
3. **Reload the page** (clear the browser cache). In the Home Assistant app: *Settings → Companion app → Troubleshooting → Reset frontend cache*.
4. Enable *The God Mode for Bubble Card* on a card and open its settings.

Alternatively copy `god_mode.yaml` to `/config/bubble_card/modules/` and reload.

## Home style

1. Style one card until you like it.
2. In its editor open **🏠 Home style** and switch on **"This card is the home style"**. Its design (theme, manual settings and effects) is saved in Home Assistant. Saving needs an admin user.
3. Every card with **"Use home style"** (on by default) takes over everything it does not set itself. Images, entities, sub-buttons and color scales stay per card.
4. Only one card can be the home style. To move it to another card, switch it off on the old card first (or switch it off and on again on the new card).

If you prefer code: at the top of the module there is a `HOME_STYLE` block for your own defaults.

## Updating

Replace the module with the new version (import again or copy the file) and reload the page.

## Credits

It all started with the **Frosted Glass** module by **Pscharumbel**, and the liquid glass basics come from **Liquid Glass** by **ken-hacs-2025**. Thank you both! The God Mode itself is a complete rewrite.

## License

MIT – see [LICENSE](LICENSE).
