# Type Glow

<p align="center"><img src="../assets/type-glow.webp" alt="Type-Glow: Hermes Desktop plugin" width="100%"></p>

Type Glow customizes the **New Session** screen in Hermes Desktop. Show a headline in the original Collapse Bold lettering, a PNG or animated GIF, or both with the logo above the headline. Glow follows your accent colour; the typewriter effect is optional. Click the headline or logo to change settings (English and German).

## Install from this community fork

1. Download [`desktop/plugin.js`](desktop/plugin.js) using GitHub’s **Download raw file** button.
2. Place it at `<HERMES_HOME>/desktop-plugins/type-glow/plugin.js` on the machine running **Hermes Desktop**. Create the folders if needed.
3. In the Desktop command palette, run **Reload desktop plugins** or restart Desktop. Leave **Settings → Appearance → Intro Splash** enabled and open **New Session**.
4. Click the headline to choose a name or a local PNG/GIF (up to 1 MiB). Select **Show logo above the headline** to keep both.

To uninstall, remove the `type-glow` disk plugin folder and reload desktop plugins. This removes the customization, not Hermes itself.

## Compatibility and privacy

Community-maintained, not listed in the official catalog. Tested with Hermes Desktop 0.23.6 on Windows. Existing empty sessions use `CHAT_EMPTY_AREA`; the New Session customization uses an unofficial bridge to the intro markup. Desktop updates can change that markup. The plugin does not patch core files or turn Intro Splash on for you.

The image you choose is stored in plugin settings locally. No upload, external service, or API key is required.
