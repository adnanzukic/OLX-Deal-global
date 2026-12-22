# OLX Deal Watcher

A multi-user bot that monitors [OLX.ba](https://olx.ba) listings against each person's own criteria and sends Telegram notifications only for that person's matches, to that person's chat. Users configure everything through a simple web form: no GitHub account, JSON editing or technical knowledge needed.

## Features

- **Multi-user:** every user has an isolated config and "already seen" list, so notifications never get mixed up
- **Web form for setup:** users enter search URL, max price, keywords and their Telegram chat ID in a browser
- **Flexible filtering:** required keywords (any / all), excluded keywords, price limits, and minimum speed (MHz), as used for RAM listings
- **Optional vision fallback:** uses the Gemini API to analyze listing images when the text alone is not enough
- **No server to maintain:** runs entirely on free tiers (GitHub Pages, Cloudflare Workers, GitHub Actions)
- **No duplicate alerts:** each user's already-notified listings are tracked in `seen_listings.json`

## How it works

```
docs/index.html            Web form (GitHub Pages)
        |  user submits search criteria + Telegram chat ID
        v
Cloudflare Worker          Small serverless API; keeps the GitHub token secret
        |  writes users/<name>/criteria.json into the repository
        v
GitHub repository          users/<name>/criteria.json + seen_listings.json
        ^
        |  every 30 minutes, reads every users/<name>/ folder
GitHub Actions             Runs scraper.py (triggered by cron-job.org for reliable timing)
        |
        v
Telegram Bot API           Message sent to the correct user's chat_id
```

## Tech stack

| Layer | Technology |
|---|---|
| Scraper and filtering | Python |
| Image analysis (optional) | Google Gemini API |
| Notifications | Telegram Bot API |
| Backend for the form | Cloudflare Workers (JavaScript) |
| Frontend | HTML/JavaScript on GitHub Pages |
| Automation / scheduling | GitHub Actions + cron-job.org |
| Storage | JSON files in the Git repository |

## Repository structure

```
scraper.py                     Main script: loads each user's criteria, scrapes, filters, notifies
requirements.txt               Python dependencies
cloudflare-worker/worker.js    Worker that saves user settings into the repo
docs/index.html                Web form served by GitHub Pages
users/<name>/criteria.json     One user's search settings
users/<name>/seen_listings.json   Listings that user has already been notified about
```

## Example `criteria.json`

```json
{
  "display_name": "Test",
  "search_url": "https://olx.ba/pretraga?...",
  "max_price_km": 125,
  "required_keywords_any": ["16gb", "2x8"],
  "required_keywords_all": ["ddr4"],
  "excluded_keywords": ["4x4", "laptop"],
  "min_speed_mhz": 3000,
  "single_stick_max_price_km": 71,
  "use_vision_fallback": true,
  "telegram_chat_id": "YOUR_CHAT_ID"
}
```

## Setup

You need free accounts on GitHub, Cloudflare and Telegram (a bot created with BotFather), plus a Gemini API key.

1. **Repository and secrets.** Push the code to your repository. Under *Settings > Secrets and variables > Actions*, add `TELEGRAM_BOT_TOKEN` and `GEMINI_API_KEY`.
2. **Cloudflare Worker.** Create a Worker, paste in `cloudflare-worker/worker.js`, and add two secrets: `GITHUB_TOKEN` (a GitHub token allowed to write to this repository) and `TELEGRAM_BOT_TOKEN`. Set `OWNER` and `REPO` at the top of `worker.js` to your GitHub username and repository name.
3. **GitHub Pages.** Under *Settings > Pages*, deploy from branch `main`, folder `/docs`.
4. **Connect the form.** In `docs/index.html`, set `WORKER_URL` (your Worker URL) and `BOT_USERNAME` (your bot's username, without `@`).
5. **Schedule.** Trigger the GitHub Actions workflow every 30 minutes, for example with cron-job.org.

Then open the GitHub Pages link, fill in the form, message the bot, click "find my chat ID" and save. A new `users/<name>/` folder appears in the repository and the next scheduled run starts matching.

## Run locally

```bash
pip install -r requirements.txt
export TELEGRAM_BOT_TOKEN="..."
export GEMINI_API_KEY="..."
python scraper.py
```

On Windows PowerShell, use `$env:TELEGRAM_BOT_TOKEN="..."` instead of `export`. To test, create `users/test/criteria.json` (see the example above) and `users/test/seen_listings.json` containing `{}`.

## Troubleshooting

- **The form shows an error when saving:** open the browser console (F12) and check the message. The usual causes are a wrong `WORKER_URL` or missing Worker secrets.
- **"Find my chat ID" finds nothing:** message the bot first, then click the button right away.
- **No notifications arrive:** check the GitHub Actions run log for the exact error.

## Notes

- Secrets (bot token, Gemini key, GitHub token) are never stored in the repository. They live in GitHub Actions and Cloudflare secrets.
- This is a personal project built to learn automation, scheduling and API integration. It is not affiliated with OLX.
