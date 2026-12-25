# Shorts agent

## Setup
1. Install Python 3.10+ and ffmpeg.
2. `pip install -r requirements.txt`
3. Test the video step (no keys needed, uses the internet for the voice): `python agent.py --demo`
4. Google Cloud: enable "YouTube Data API v3", create a Desktop OAuth client, save it as `client_secret.json` here.
5. Telegram: create a bot with @BotFather, send it a message, then find your chat id at `https://api.telegram.org/bot<TOKEN>/getUpdates`.
6. Set `ANTHROPIC_API_KEY`, `TELEGRAM_TOKEN`, `TELEGRAM_CHAT_ID`, `NICHE`.
7. Run `python agent.py`, then schedule it daily at 6 AM (cron or Task Scheduler).

## Good to know
- Uploads from an unaudited Google API project stay locked as private until Google approves the project.
- Videos are text slides with a voiceover. Optional `music.mp3` (use music you have rights to).
- Comment replies are drafted and sent to you, not posted automatically.
- Claude API calls and web search cost money.
