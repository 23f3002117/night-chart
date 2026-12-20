# GA6 Night Chart Watcher (`23f3002117/night-chart`)

Zero-cost, unattended GitHub Actions watcher for the IIT Madras TDS GA6 question **"The chart without a CSV"** (`q-night-chart-server`).

Adapted from [Atulpandey1226/ga6-night-chart](https://github.com/Atulpandey1226/ga6-night-chart) for **strict zero-cost** operation:

- Standard GitHub-hosted `ubuntu-latest` runner on this **public** repository only (no AWS, VPS, Railway, or paid runners).
- **No Claude API or paid subscription** (`ZERO_COST_MODE=1` hard-disables Claude calls).
- Free local OCR (`tesseract-ocr` + digit-shape consensus + bucket validation) and optional **free-tier** Google AI Studio `GEMINI_API_KEY` (only if configured; never enables billing; stops calling Gemini on HTTP 429 quota exhaustion).
- Completely isolated from the TDS Project 2 agent.

## What it does

1. Polls `/night-chart-status` every **30 seconds** inside self-chaining ~5h50m GitHub Actions runs (with a 30-minute watchdog in `.github/workflows/watchdog.yml`).
2. When `active: true`, opens `/questionData` in headless Chromium (Playwright), inspects chart libraries, DOM/SVG, hover tooltips, inline scripts, embedded point images, and clicks every date button (`D01`–`D12`).
3. Reads digit images with local Tesseract OCR (+ optional free-tier Gemini), reconciles glyph shapes across images, and validates every value against its plotted bucket (`≈ value ÷ $5,000`).
4. Refuses to publish or submit unless:
   - The assignment ID is a valid 24-character lowercase hex string.
   - All **12** expected date codes (`D01`–`D12`) are present with verified whole-dollar integer values.
   - Every value passes its bucket check (when bucket data is present).
   - No secret or email appears in any staged file.
5. Commits `report.json`, `README.md`, and `extract.txt` **atomically in one commit**, verifies push succeeded, and submits the **full commit-SHA permalink** (`https://github.com/23f3002117/night-chart/blob/<40-char-sha>/report.json`).
6. Retries while the chart window remains open and stops once full marks (`score >= 1`) are recorded or GA6 closes (`2026-12-20 23:59:59 IST`).

## Repository secrets required

Add these under **Settings → Secrets and variables → Actions** (never commit them):

- `GA6_QUERY` *(required)*: `email=...&quizSign=...&questionId=q-night-chart-server` from your signed-in GA6 page.
- `GEMINI_API_KEY` *(optional, strongly recommended for slashed-zero digit PNGs)*: free-tier Google AI Studio API key **with billing disabled**.

## Live dashboard

GitHub Pages: https://23f3002117.github.io/night-chart/

## Kill switch

Set `control.json` to `{"paused": true}` on `main` (or use the dashboard kill switch with a repo-scoped fine-grained token).

## Security

- Secrets live only in GitHub Actions encrypted secrets and are masked in runner logs.
- `logs.txt` and `events.json` redact emails, `quizSign`, and token shapes.
- The commit guard blocks any staged change matching a secret or token pattern.
- `report.json` never contains credentials, emails, or sign-in links.
