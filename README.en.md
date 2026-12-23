English | [繁體中文](README.md)

# OBS Live Danmu & Bot Warm-up System (High-Concurrency GAS Edition)

A lightweight, real-time interactive danmu (bullet comment) overlay built for **OBS Studio**, powered by **Google Sheets + Google Apps Script (GAS)** and an in-memory `CacheService` queue. A single free Google account can handle **100+ concurrent viewers** sending live danmu, complete with a built-in **automated bot warm-up scheduler** that blends seamlessly with real viewer messages.

---

## 📁 Project Structure

- [`gas/Code.gs`](gas/Code.gs): Google Apps Script backend (`setupSheet()` one-click initialization for 4 control sheets, high-speed `CacheService` queue, profanity filtering, and batch archiving via OBS polling).
- [`config.js`](config.js): Shared frontend configuration (GAS Web App URL binding, default color palette, and offline local simulation presets).
- [`obs.html`](obs.html): Transparent-background flying danmu overlay for OBS **Browser Source** (includes anti-overlap multi-track layout algorithm and randomized jitter bot warm-up scheduler).
- [`index.html`](index.html): Viewer submission page accessed via QR code or link (supports optional/random nicknames, color picker, quick preset messages, 🎲 random phrase button, and anti-spam cooldown timer).

---

## 🚀 30-Second Local Demo (No Deployment Required)

Before deploying to Google Apps Script, you can test the full workflow locally by opening the files directly in your browser:

1. Open [`obs.html`](obs.html) in your browser (bot warm-up danmu will start automatically, firing a realistic message every 3.5–7.5 seconds).
2. Open [`index.html`](index.html) in a new tab of the same browser.
3. Select a quick phrase or click **🎲 Random** and send—your danmu will immediately fly across [`obs.html`](obs.html) via `BroadcastChannel`.

---

## ☁️ Production Deployment (Google Sheets + Google Apps Script)

### Step 1: Create Google Sheet & Run One-Click Setup
1. Go to [Google Sheets](https://sheets.new) and create a blank spreadsheet.
2. Open **Extensions > Apps Script** from the top menu.
3. Replace the default `Code.gs` content with the full contents of [`gas/Code.gs`](gas/Code.gs) and press `Ctrl + S` to save.
4. Select **`setupSheet`** from the function dropdown in the toolbar, click **Run**, and authorize the required Google permissions.
5. Return to your spreadsheet—4 tabs with default data will be generated automatically:
   - **`Settings`**: Live-tune bot toggle, firing interval range, fake nickname probability, danmu speed, font size, screen coverage ratio, and viewer cooldown (changes sync to OBS within 20 seconds).
   - **`BotPresets`**: Manage bot warm-up lines and the random fake nickname pool.
   - **`ViewerPresets`**: Manage quick preset phrases for viewers and the banned-word list (automatically masked as `***`).
   - **`Logs`**: Automatically batch-archives all viewer-submitted danmu messages.

### Step 2: Deploy as a Web App
1. In Apps Script, click **Deploy > New deployment** in the top-right corner.
2. Click the gear icon and select **Web app**:
   - **Execute as**: `Me`
   - **Who has access**: `Anyone`
3. Click **Deploy** and copy the generated **Web app URL** (`https://script.google.com/macros/s/.../exec`).

### Step 3: Bind URL & Set Up OBS + Static Hosting
1. Open [`config.js`](config.js) and paste your copied URL into `GAS_WEB_APP_URL` (or append `?gasUrl=YOUR_GAS_URL` directly to the page URL).
2. **OBS Setup**:
   - Add a **Browser** source in OBS.
   - Check **Local file** and select `obs.html` (or enter your hosted URL), set width to `1920` and height to `1080`, and layer it over your game or camera feed.
3. **Viewer Submission Page (`index.html` + `config.js`)**:
   - Host the files on any free static host (GitHub Pages, Cloudflare Pages, Vercel, etc.), then share the URL or QR code so up to 100+ concurrent viewers can scan and send danmu in real time.

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
