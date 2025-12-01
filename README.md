# x-science-bot

A simple Vercel-deployable Python cron bot that posts daily science tweets (images or facts).
This repository is a ready-to-push GitHub repo you can deploy as a standalone Vercel project.

## Features
- Picks images from NASA APOD, Unsplash, or OpenAI (if API keys provided)
- Falls back to text-only science facts
- Vercel cron-ready (`vercel.json`)
- Vercel Python handler (`api/science_bot.py`)

## Files
- `api/science_bot.py` — Vercel-compatible Python handler
- `requirements.txt` — Python dependencies
- `vercel.json` — Vercel configuration (cron + functions)
- `README.md` — this file
- `.gitignore` — recommended ignore file
- `LICENSE` — MIT

## Setup & Deploy (quick)
1. Create a new GitHub repo (or use existing). Locally:
   ```bash
   git init
   git add .
   git commit -m "Initial commit — x-science-bot"
   git remote add origin https://github.com/YOUR_USERNAME/x-science-bot.git
   git push -u origin main
   ```

2. Go to Vercel → Import Project → Connect your GitHub repo.
   - Ensure **Root Directory** is empty (this repo is standalone).
   - Add Environment Variables in Vercel (see below).
   - Deploy.

3. ENV variables to add in Vercel:
   - `BEARER`, `API_KEY`, `API_SECRET`, `ACCESS_TOKEN`, `ACCESS_SECRET`
   - `UNSPLASH_KEY` (optional)
   - `OPENAI_API_KEY` (optional)

## Local testing (optional)
You can test locally by calling `run_bot()` inside `api/science_bot.py` after installing dependencies.

## License
MIT
