# Learn Chinese Everyday 每天学中文

A single-page Mandarin study site in red and gold. No build step, no dependencies: just `index.html`.

## Features
- HSK 1–6, each with a Starter set and 5 topics (food, travel, work, idioms, …)
- Question types: translate, type the pinyin, fill the blank, listen to a sentence, speak the character (microphone)
- Per-level settings (⋯ menu): question types and time limit per question
- Score, streak, daily goal, weak-words review, lesson summaries, sound effects
- Progress and settings saved in the browser (`localStorage`)

## Run locally
```bash
python3 -m http.server 8000   # then open http://localhost:8000
```
(The microphone and speech features need HTTPS or `localhost`.)

## Deploy free on GitHub Pages
1. Push these files to a GitHub repo (branch `main`).
2. Repo → **Settings → Pages** → Source: *Deploy from a branch* → `main` / `(root)` → Save.
3. Your site appears at `https://<your-username>.github.io/<repo-name>/`.

## Hosting (free): one Cloudflare Worker
The Worker in `worker/` serves this page (it reads `index.html` from the GitHub repo) and answers the
AI requests (dictionary, lenient marking, sentence pinyin, example sentences) with Cloudflare Workers AI,
so no API key or payment is needed. Share the Worker URL.

To update the live site: replace `index.html` in the GitHub repo. It goes live within a couple of minutes.
To redeploy the Worker: `cd worker && wrangler deploy`.

## Word data
`words.json` holds about 4,800 HSK 1-6 words from [complete-hsk-vocabulary](https://github.com/drkameleon/complete-hsk-vocabulary) (MIT), with meanings from CC-CEDICT (CC BY-SA 4.0). The page merges it with the hand-written topics and offers a "Fresh mix" that picks new words every lesson. Upload `words.json` next to `index.html`.

## Notes
- Word lists were written by hand, not copied from an official HSK list. Please verify them.
- Speech uses the browser's built-in voices and speech recognition (best in Chrome/Edge).
