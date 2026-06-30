# red-eye-web

Web Bluetooth dashboard for the **Red Eye** skin‑moisture tracker. A single
static `index.html` — open the page, connect to the device over Bluetooth,
download the tap‑to‑measure log, graph it, export CSV, or clear it.

🔗 **Live:** https://red-eye-ai.github.io/red-eye-web/

## Use

1. Open the site in **Chrome or Edge** (desktop or Android). Web Bluetooth is
   **not supported on Safari / iOS** (Apple limitation).
2. Click **Connect device** and pick `RedEye Moisture`.
3. The log downloads automatically. **Refresh** re‑pulls it, **Clear logs**
   erases it on the device, **Export CSV** saves it.

## How it works

Talks to the device's Nordic UART Service (the firmware streams the log as CSV
on connect, accepts `d` = dump and `c` = clear). No backend — everything runs in
the browser. Hosted on GitHub Pages (HTTPS, required by Web Bluetooth).

Device firmware: [`red-eye-ai/device`](https://github.com/red-eye-ai/device) (private).
