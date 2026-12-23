# AmpLab

AmpLab is an interactive calculator for a two-stage 2SC1815 transistor amplifier. It models a common-emitter voltage amplifier (Q1) followed by an emitter follower (Q2).

## Run AmpLab

[Download AmpLab.html](https://raw.githubusercontent.com/67992023-cmd/Amplab/main/AmpLab.html), then open the saved file in a modern browser with JavaScript enabled. If the download opens as source text, use the browser’s **Save As** command and save it as `AmpLab.html`. The app is a self-contained HTML file and works offline.

See the [installation guide](INSTALL.md) for ZIP and Git downloads, a startup check, and optional GitHub Pages hosting instructions.

## Use the calculator

1. Choose **Redesign · 9 V** or **Original · Fig. 4** (6 V). **Reset** restores the selected preset.
2. Edit the blue values on the schematic or use the **Signal**, **Input**, **Q1**, and **Q2** tabs in the Inspector.
3. Open **DC points** to see estimated bias voltages and currents. Review the schematic metrics for gain and output level, and **Design check** for clipping or distortion risk.
4. Use **Choose standard RC** to search E24 collector resistor values for the largest estimated clean output swing at the selected frequency.
5. Open **Build list** to review the parts and connections. Select **Print** or **Export CSV** to save the current list.

## Model and bench checks

AmpLab estimates DC bias and uses a linear small-signal hybrid-π model for AC. The oscilloscope uses separate vertical scales for input and output, and its traces stay sinusoidal even when the design check flags clipping or distortion. Actual measurements depend on transistor gain, temperature, and component tolerances.

For a physical build, use the app’s **Build list** for connection and capacitor polarity details. Verify the pinout for your transistor package and check DC bias with the input signal off before testing the AC response.
