# Install and run AmpLab

AmpLab runs in a modern browser with JavaScript enabled. The single HTML file includes the app, styles, and scripts. It works offline and requires no dependencies or build step.

## Download and open

1. Open the [AmpLab.html file on GitHub](https://github.com/67992023-cmd/Amplab/blob/main/AmpLab.html) and select **Download raw file**. You can also use **Code → Download ZIP** from the [repository](https://github.com/67992023-cmd/Amplab) and extract the archive.
2. Open the saved `AmpLab.html` in your browser. The page should show **Two-stage amplifier**, with **Redesign · 9 V** selected and a live schematic and oscilloscope visible.
3. Select **DC points** to verify that the Inspector shows bias voltages and currents.

If the browser displays source code, check that the saved filename ends in `.html` and open the local file. If the title appears but the schematic is blank, check that JavaScript is enabled.

## Clone with Git

```sh
git clone https://github.com/67992023-cmd/Amplab.git
cd Amplab
```

Open `AmpLab.html` from that folder in your browser.

## Optional GitHub Pages hosting

1. In the repository, open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and **/ (root)**, then save.
3. Once GitHub Pages finishes deploying, open [AmpLab.html on GitHub Pages](https://67992023-cmd.github.io/Amplab/AmpLab.html).

[GitHub Pages publishing documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

See the [README](README.md) for the calculator controls and model limitations.
