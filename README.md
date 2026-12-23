# AmpLab

Interactive two-stage BJT amplifier calculator using a common-emitter stage and a 2SC1815 emitter follower.

## Quick start
Open `index.html` in a modern browser once uploaded. No build step required.

1. Select the redesigned 9 V or original 6 V preset.
2. Click blue schematic values or use the Inspector to adjust components, supply and signal.
3. Check DC points, gain, output swing and distortion warnings.
4. Choose standard RC to search E24 collector resistor values.
5. Export the build list as CSV or print it.

## Build and test
Verify transistor pinout and capacitor polarity. Use a common ground and measure DC bias before applying a small AC signal. Check component ratings after changes.

## Limitations
Educational approximate DC and linear hybrid-pi AC model, not a nonlinear SPICE simulation. Real transistor gain, temperature and tolerances affect results.

## GitHub Pages
After uploading index.html, go to Settings → Pages → Deploy from a branch → main → / (root) → Save.
Expected URL: https://67992023-cmd.github.io/Amplab/
