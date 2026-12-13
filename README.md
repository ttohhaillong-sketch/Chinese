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

## Turning on the AI features (Cloudflare Worker)
The Worker is already deployed at `https://chinese-ai-proxy.chinese-learner-eaxx.workers.dev` and `index.html` points to it. Remaining one-time steps: add the secret `ANTHROPIC_API_KEY` and set `ALLOWED_ORIGINS` to your site (Cloudflare dashboard → Workers → chinese-ai-proxy → Settings → Variables and Secrets). The steps below are for redeploying from scratch.

The dictionary, lenient AI marking, sentence pinyin and example sentences need Claude. On claude.ai they work
automatically; on GitHub Pages they need the small proxy in `worker/`, which keeps your Anthropic API key secret.

1. Install Wrangler and log in: `npm i -g wrangler && wrangler login`
2. `cd worker`, then edit `wrangler.jsonc`: set `ALLOWED_ORIGINS` to your site, e.g. `https://<username>.github.io`
3. Store your key (never put it in a file): `wrangler secret put ANTHROPIC_API_KEY`
4. Deploy: `wrangler deploy`. It prints a URL like `https://chinese-ai-proxy.<you>.workers.dev`
5. In `index.html`, set `const AI_ENDPOINT='<that URL>'`, commit and push.

Tips: set a monthly spend limit in the Anthropic console, and keep `ALLOWED_ORIGINS` limited to your own site.
Without the proxy the page still works; AI-only buttons say "not available" and typed answers use a simple word match.

## Notes
- Word lists were written by hand, not copied from an official HSK list. Please verify them.
- Speech uses the browser's built-in voices and speech recognition (best in Chrome/Edge).
