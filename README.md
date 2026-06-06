# Academic CV Tracker

A private, single-file web app for logging publications, presentations, posters, awards, grants, teaching, and service — then exporting them as a CV in several formats. You throw in a messy line (typed or dictated), it organizes it into the right fields, and it remembers everything on your device.

There is no server and no build step. The whole app is one `index.html` file.

---

## What it does

- **Quick add** — type or dictate something like *"invited grand rounds on sFlt-1/PlGF at MUMC June 24 2026, I presented, fellow helped, not peer reviewed"* and it auto-fills the structured fields for you to confirm.
- **Import an old CV** — drop in a PDF, Word (`.docx`), or Excel/CSV file; it reads the text in your browser and pulls out every distinct item for you to review before adding.
- **Generate output** — McMaster sections, CIHR Common CV layout, an NIH-style biosketch (written for you from your entries), chronological, invited-talks-only, and peer-reviewed-publications views. Copy to clipboard or download as Markdown.
- **Backup / restore** — export all entries to a JSON file and re-import anytime.
- **Private & portable** — entries live in your browser's local storage. Your API key never leaves your device and is never in the code.

---

## One-time setup

### 1. Add your API key
Open the app, click the gear (⚙), and paste an Anthropic API key from <https://console.anthropic.com>. This powers auto-parse, CV import, and the biosketch. (Manual entry works without a key.) You can also set your name and position here so they appear in CV headers.

### 2. Host it on GitHub Pages
1. Create a new repository (Public is fine — your key is entered at runtime, not stored in the file).
2. **Add file → Upload files**, drag in `index.html` (must be named exactly that, at the repo root), and commit.
3. **Settings → Pages →** Source: *Deploy from a branch* → branch `main`, folder `/ (root)` → Save.
4. Wait a minute; your live URL appears (e.g. `https://yourname.github.io/cv-tracker/`).

### 3. Add to your home screen
Open the URL on your phone → Share → **Add to Home Screen**. It installs with a maroon "CV" icon and opens full-screen like an app. On desktop, just bookmark it.

---

## Sharing with colleagues

Send anyone the URL. Each person gets their own completely private copy: their own API key (stored only in their browser) and their own data. Nothing of yours travels with the link. Note this is a personal tool, not a shared multi-user database — everyone's data stays on their own device.

---

## Updating the app

Upload a new `index.html` to the same repo; Pages redeploys automatically. Your logged entries are unaffected because they live in your browser, not in the file. Still, back up periodically (the ⤓ button).

---

## Troubleshooting

- **"Add your API key first" when importing** — the import reads text without a key, but organizing it needs one. Add it in Settings (⚙), or paste it in the inline box that appears.
- **Upload button does nothing on iPhone / installed app** — use the **Choose file** button (or drag-and-drop on desktop); both use the native picker.
- **"No readable text found"** — the file is a scanned/image-only PDF. Use a text-based PDF, `.docx`, or `.xlsx`. Old `.doc` isn't supported; save as `.docx` or PDF first.
- **Biosketch or parse fails** — check the API key and the model name in Settings. `claude-sonnet-4-6` is a safe default; `claude-haiku-4-5-20251001` is cheaper/faster.

---

*Built as a personal "bring your own key" tool. Keep the URL to your own devices.*
