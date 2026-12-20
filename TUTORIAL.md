# Your own AI assistant in Telegram: step by step

This guide sets up my open-source assistant, **self-hosted-ai-assistant**:
https://github.com/mishgoldenberg/self-hosted-ai-assistant

It is a personal Telegram bot. The AI model runs on your own computer through Ollama, and voice notes are turned into text on your
computer too (Whisper). You chat with it in Telegram. It can do reminders, memory, weather, web search and voice notes, and, if you
add a Google sign-in, your Google Calendar, Google Tasks and a read-only look at your Gmail.

The bot only works while your computer is on and the program is running. It only answers you (your Telegram user ID, step 6).

You don't need to know how to code. You will copy a few lines into a terminal window. Each one is written out below.

---

## What you need

- A computer (Windows, Mac or Linux) that can stay on while you use the bot
- The Telegram app
- About an hour, and a good internet connection (the AI model is a big download)

---

## Step 1: make your bot with BotFather (in Telegram)

1. In Telegram, search for **@BotFather** and open the chat.
2. Send `/newbot`.
3. BotFather asks for a **name** (anything, for example `My AI`), then a **username**. The username must end in `bot`,
   for example `my_ai_agent_bot`.
4. BotFather answers with your bot's **key** (Telegram calls it a *token*). It looks like a number, a colon and a long string of
   letters.

**Keep this key secret.** Anyone who has it can control your bot. Don't post it, don't put it in a screenshot, and don't send it to
anyone (me included). If it ever leaks, send `/token` to BotFather to get a new one.

## Step 2: find your Telegram user ID

The assistant only answers one person: you. It needs your numeric Telegram ID.

1. In Telegram, search for **@userinfobot** and open it.
2. Press Start. It replies with your **Id**, a number. Write it down.

## Step 3: install Ollama and download the AI model

Ollama is the app that runs the AI model on your computer.

1. Go to https://ollama.com and download Ollama for your computer. Install it like any other app.
2. Make sure Ollama is running (on Windows and Mac the app runs in the background after you open it; you can also type
   `ollama serve` in a terminal).
3. Open a terminal (Windows: search for **PowerShell**; Mac: **Terminal**) and type:

   ```
   ollama pull qwen2.5:7b
   ```

   This downloads the AI model the assistant uses. It takes a while.

> The README says you can use "any model you prefer", but the code is set to `qwen2.5:7b` (the line `MODEL = "qwen2.5:7b"` in
> `agent.py`). Keep that model for your first run.

## Step 4: install Python

The assistant needs **Python 3.11 or newer**.

1. Go to https://www.python.org/downloads/ and install the latest Python 3.
2. On Windows, tick **"Add Python to PATH"** on the first screen of the installer.
3. Check it: in a new terminal type `python --version`. It should say 3.11 or higher.

## Step 5: download the repo

**Easy way (no Git):** open https://github.com/mishgoldenberg/self-hosted-ai-assistant , click the green **Code** button, then
**Download ZIP**. Unzip it somewhere you'll find it, for example your Documents folder.

**With Git** (if you have it), in a terminal:

```
git clone https://github.com/mishgoldenberg/self-hosted-ai-assistant.git
```

Then install what it needs. In a terminal, go into the folder (`cd` followed by the folder's path) and run these lines one by one:

```
python -m venv venv
```

Windows:
```
venv\Scripts\activate
```

Mac / Linux:
```
source venv/bin/activate
```

Then:
```
pip install -r requirements.txt
```

## Step 6: put in your bot's key and your ID

The settings live in a file called `.env` in the project folder. The repo comes with an example, `.env.example`.

1. Make a copy of `.env.example` and name the copy `.env` (in a terminal: `cp .env.example .env`; on Windows PowerShell
   `copy .env.example .env` works too).
2. Open `.env` in a plain text editor (Notepad, TextEdit in plain-text mode, VS Code).
3. Fill in:
   - `TELEGRAM_BOT_TOKEN=` your bot's key from step 1
   - `TELEGRAM_USER_ID=` your number from step 2
   - optional: `DEFAULT_CITY=` your city for the weather, and `TIMEZONE=` your time zone, for example `Europe/London` or
     `America/New_York`
4. Save the file.

The `.env` file holds your secret key. Never share it or upload it anywhere. (The project's `.gitignore` keeps it out of Git.)

## Step 7: run it

Make sure Ollama is running, then in the terminal (in the project folder, with the `venv` still active):

```
python telegram_bot.py
```

Open your bot's chat in Telegram and send `/start`, or just say hi. Try:

- `remind me to call mum in 2 hours`
- `what's the weather?`
- send it a voice note

Send `/help` to see everything it can do. To stop the bot, press `Ctrl + C` in the terminal.

**If you see `No module named 'dotenv'`:** run `pip install python-dotenv` and start it again.

---

## Optional extras: Google Calendar, Tasks and Gmail

Without this part, chat, reminders, memory, weather, web search and voice notes work. Calendar, tasks and the inbox summary need
a Google sign-in. It is the fiddliest part, so do it once everything else works.

1. Open the Google Cloud Console (https://console.cloud.google.com/) and create a project.
2. Turn on (enable) the **Google Calendar API**, **Google Tasks API** and **Gmail API** for that project.
3. Go to **APIs & Services -> Credentials** and create an **OAuth 2.0 Client ID** of type **Desktop app**.
4. Download it, rename the file to `credentials.json` and put it in the project folder.
5. The first time you ask the bot about your calendar, a browser window opens. Sign in and allow access. The sign-in is saved in
   `token.json` in the same folder.

The app asks Google for these permissions: your calendar, your tasks, and **read-only** Gmail (it can read and summarize your
unread emails, it never changes or sends them).

`credentials.json` and `token.json` are private, like the `.env` file. Don't share them.

### What leaves your computer?

The AI model and voice transcription run on your computer, and your saved data (memory, reminders, logs) lives in SQLite files
on your computer. The README lists the outside calls as Google's APIs (calendar, tasks, Gmail) and Open-Meteo for the weather.
On top of that, web search goes to DuckDuckGo, and your chat with the bot travels through Telegram, like any Telegram chat.

---

## Extra: start it automatically on Windows (optional)

The repo has `setup-autostart.ps1`, which makes Windows start the bot when you log in and when the PC wakes from sleep. Run it
once in PowerShell **as Administrator**:

```
.\setup-autostart.ps1
```

Note: it also changes some Windows power settings (Fast Startup off, Hybrid Sleep off, network-card power saving off). Read the
README's "Windows Autostart" section before you run it.

---
