# Meeting minutes summariser

A single-page web app that turns a meeting recording, transcript or notes into tidy minutes
(summary, discussion points, decisions, action items, open questions).

Export as **Word (.docx)**, **Excel (.xlsx)**, Markdown, or copy to clipboard.

## Features

- Record by voice (browser speech recognition) or upload `.txt .md .vtt .srt .csv .json .docx`
- **Two ways to summarise**
  - *Basic offline mode (default, no key):* a rule-based summariser that runs entirely in your browser and sends nothing anywhere.
  - *Google Gemini (optional, free key):* better, more natural minutes.
- Word and Excel files are built in the browser
- Light and dark mode, mobile friendly

## Deploy on GitHub Pages

1. Create a new GitHub repository and push these files to the `main` branch.
2. In the repo go to **Settings → Pages → Build and deployment → Source** and choose **GitHub Actions**.
3. The included workflow (`.github/workflows/pages.yml`) deploys on every push to `main`.
4. Your site appears at `https://<your-username>.github.io/<repo-name>/`.

(Alternative without Actions: set Source to **Deploy from a branch**, branch `main`, folder `/ (root)`.)

## Use

1. Record or upload a transcript, then click **Create minutes**. This works immediately in basic offline mode.
2. For AI summaries, expand **AI summary (optional)**, paste a free key from
   <https://aistudio.google.com/apikey> and click **Save**.
3. Download as Word or Excel.

If Gemini fails (bad key, quota used up, network), the page automatically falls back to the basic offline summary and tells you why.

## Privacy and security

- Basic mode never leaves your browser.
- With a Gemini key, the transcript is sent from your browser to Google (`generativelanguage.googleapis.com`) only.
  Google's free tier may use content to improve its products; check their terms for sensitive meetings.
- The key is stored only in your browser's `localStorage`. Never commit a key to the repository.

## Configuration

- Model: type a model name in the settings box (default `gemini-flash-latest`, with automatic fallback to `gemini-flash-lite-latest`).
  Google changes which models the free tier includes, so update this if you get a "model not available" message.
- Voice recording needs a browser with the Web Speech API (Chrome, Edge, Safari) and HTTPS (GitHub Pages provides this).

## Local testing

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Third-party

- [JSZip](https://stuk.github.io/jszip/) 3.10.1 loaded from cdnjs to build .docx/.xlsx and read .docx uploads.
- Fonts from Google Fonts (IBM Plex Sans, Source Serif 4).
