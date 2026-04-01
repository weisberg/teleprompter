# teleprompter
A single-file browser-only teleprompter that runs directly from `index.html`.

## Usage

Open `index.html` in a browser, click `Load File`, and choose a local `.md` or `.pdf` file. No build step, server, or Node runtime is required.

- `Down` exposes new text by moving the script upward.
- `Up` brings earlier text back.
- `Shift + Up` and `Shift + Down` jump the script by a much larger chunk of the viewport.
- `Left` makes the text smaller.
- `Right` makes the text larger.
- `Show Controls` opens the on-screen button pad only when you need it.
- `Mirror` toggles horizontal mirroring.
- Loaded PDFs use the browser's built-in PDF viewer and can also be mirrored.
- `Reload` or `R` resets and re-renders the current script.
- `Speed` changes how fast the script moves while holding `Up` or `Down`.
- Arrow keys still work even when the on-screen controls are hidden.
