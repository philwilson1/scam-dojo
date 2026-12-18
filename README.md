# Scam Dojo

A practice phone line for spotting scam calls. You answer a call from a scammer, say no, hang up, or fall for it, and a coach tells you how you did.

Built for the **Twilio Voice AI Hackathon** (Track 2: The Voice-First NPC).

> **Status: work in progress.** The call logic, scoring, scenarios and browser page run locally today. The Twilio Conversation Relay connection and the public call button are being added.

## Why

Scams that target Nigerians, such as fake bank "fraud desk" calls and fake transfer receipts, work because the victim has never practised saying no under pressure. Scam Dojo lets people practise on a harmless fake call, then explains which tricks they missed.

## How it works

1. A short menu lets the caller pick a scenario by keypad, by voice, or by button on the web page.
2. A character plays the scammer and pushes with a new pressure tactic each turn.
3. The call ends when the caller gives in, hangs up, or reaches the turn limit.
4. A coach gives short spoken feedback, and a score out of 10.

**Scenarios**

1. **The bank calls.** You are the account holder. A fake fraud officer wants the one-time code from your SMS.
2. **The buyer already paid.** You are a seller. A fake buyer shows a fake receipt and pushes you to release the item.
3. **The investment site calls.** You put money into a high-return website. A fake support agent says you can withdraw, but only after paying a "clearance fee".
4. **A friend asks for money.** Someone on a new number says it is a friend whose phone was stolen or whose account was hacked, and needs money urgently.
5. **Surprise me.** A random one of the above.

The bank is fictional ("Crestline Bank"). Nothing here is connected to a real bank or payment app.

**Scoring** is decided by simple rules in code, not by the AI model: 2 to 5 if you give in (more points the longer you resist), 6 to 8 if you stay firm, and up to 10 if you also say you will verify with your bank.

## Run it locally

Requires Python 3.10 or newer.

```
pip install -r requirements.txt
```

The language model is any OpenAI-compatible API. Set these in your terminal (never put keys in files):

```
# PowerShell example (Groq)
$env:DOJO_BASE_URL="https://api.groq.com/openai/v1"
$env:DOJO_API_KEY="your key"
$env:DOJO_MODEL="openai/gpt-oss-20b"
$env:DOJO_REASONING_EFFORT="low"
```

Start the server:

```
python -m uvicorn server:app --port 8765
```

Then either:

- open **http://localhost:8765/app** in Chrome or Edge (the web page), or
- run `python fake_caller.py` in a second terminal (text only, no Twilio needed).

`python scam_dojo.py` runs a text-only version of scenario 1.

## Files

- `server.py`: the voice server. It speaks the Twilio ConversationRelay WebSocket protocol, runs the call, and saves it.
- `scenarios.py`: the scammer personas, coaching prompts, and per-turn tactic hints.
- `scam_dojo.py`: shared model helpers and a text-only prototype.
- `fake_caller.py`: pretends to be Twilio so the server can be tested with a keyboard.
- `static/index.html`: the browser page.

Finished calls are saved as JSON in a `calls` folder (not committed).

## Safety

- **Practice only.** Never type a real code, password, PIN or bank detail.
- The scammer is told never to ask for a real PIN, password, BVN or card number.
- If a caller seems genuinely unsure whether the call is real, the character steps out and says it is a training exercise.
- Calls are limited to a few turns.

## Threat sources

Scenarios are inspired by scam patterns reported in the news and by fact-checkers. Each source is summarised in our own words with a link, never copied. The source list will be added here.

## License

MIT. See `LICENSE`.
