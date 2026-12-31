# WhatsApp Chat Wrapped

A private, in-browser WhatsApp chat analyser that turns exported `.txt` chats into a Wrapped-style report — with zero uploads, zero backend, and zero tracking.

Everything is parsed locally in your browser. Nothing leaves your device unless you explicitly choose to run the optional AI Deep Read.

---

## Features

- **Message share & talk balance** — see who dominates the chat with clean liquid-style bars
- **Conversation starters** — who initiates after a 6+ hour silence
- **Median reply times** — ranked with 🥇🥈🥉 medals
- **Record day, streak & longest silence** — rhythm stats at a glance
- **24-hour activity chart** — when the chat actually happens (plus after-10pm percentage)
- **Most used emojis** — proper grapheme extraction (skin tones, ZWJ emojis)
- **Longest messages** — top 5 with clean *Read more* expansion
- **Media & special messages** — counts and in-chat chips for Photos, Videos, Voice notes, Stickers, GIFs, Documents, Links, Deleted messages, and **View once** indicators
- **WhatsApp-style chat preview** — compact bubbles on the classic WhatsApp wallpaper, with date dividers and a *View as* switcher
- **It all started here / ends here** — first and last moments of the chat
- **Optional AI Deep Read (BYOK)** — paste your own Google Gemini API key to get:
  - Relationship / gender & peer vibe read
  - Hidden feelings / romantic tension signals
  - Turning points
  - Fumbled moments & signs someone felt ignored
  - Follow-up Q&A chat panel ("Ask the AI about this chat")

---

## Privacy First

- Chat `.txt` files are read with `FileReader` and parsed entirely in JavaScript.
- No analytics, no cookies, no backend database.
- Your Gemini API key is kept only in memory in the current tab.
- AI Deep Read is strictly opt-in and sends only a compressed sample + stats when you click **Run AI Deep Read**.

---

## How to Export a WhatsApp Chat

1. Open the chat in WhatsApp.
2. Tap **⋮** → **More** → **Export chat**.
3. Choose **Without media**.
4. Save or send the `.txt` file to your device.
5. Open the app and drop the `.txt` file in.

> Works with common Android (`DD/MM/YY, HH:MM - Name: msg`) and iPhone (`[DD/MM/YY, HH:MM:SS] Name: msg`) exports, including 12h/24h time and multi-line messages.

---

## Run Locally

No build step, no dependencies.

1. Clone the repo or download `index.html`
2. Open `index.html` in any modern browser (Chrome, Firefox, Edge, Safari)

```bash
git clone https://github.com/VU-Kevin-coder/chat-wrapped.git
cd whatsapp-wrapped
open index.html
