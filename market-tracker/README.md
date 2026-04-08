# MarketPulse — AI Market News Tracker PWA

A Progressive Web App that gives you real-time AI-powered market news, installable directly on your iPhone.

---

## Files

```
market-tracker/
├── index.html      ← Main app
├── manifest.json   ← PWA manifest
├── sw.js           ← Service worker (offline + notifications)
├── icons/
│   ├── icon-180.png   ← Apple touch icon
│   ├── icon-192.png   ← Android/PWA icon
│   └── icon-512.png   ← High-res PWA icon
└── README.md
```

---

## How to Host (Free — 5 minutes)

### Option A: Netlify Drop (Easiest — no account required)
1. Go to **https://app.netlify.com/drop**
2. Drag your entire `market-tracker` folder onto the page
3. Netlify gives you a free URL like `https://random-name.netlify.app`
4. Done! Open that URL in Safari on your iPhone.

### Option B: GitHub Pages (Free, permanent URL)
1. Create a free account at **https://github.com**
2. Create a new repository (name it `market-tracker`)
3. Upload all files from this folder
4. Go to Settings → Pages → Source → `main` branch → Save
5. Your URL: `https://YOUR-USERNAME.github.io/market-tracker`

### Option C: Vercel (Free, fastest)
1. Install Vercel CLI: `npm i -g vercel`
2. In the `market-tracker` folder, run: `vercel`
3. Follow the prompts — done in 60 seconds.

---

## How to Install on iPhone (Safari Required)

1. Open your hosted URL in **Safari** on iPhone
2. Tap the **Share button** (box with arrow pointing up) at the bottom
3. Scroll down and tap **"Add to Home Screen"**
4. Tap **"Add"** in the top right
5. MarketPulse appears on your home screen like a native app!

> **Important:** Must use Safari on iPhone — Chrome on iOS does not support PWA installation.

---

## Features

- **Live market news** scraped from the web via AI (Claude + web search)
- **Auto-refresh** every 5 minutes (configurable: 1, 3, 5, 10, 15 min)
- **Category filters**: Stocks, Macro, Crypto, Energy, Earnings, Bonds
- **Sentiment analysis**: Bullish / Bearish / Neutral on every story
- **Push notifications** when new stories arrive (enable in the Alerts tab)
- **Offline support**: App loads even without internet
- **New story highlights**: Green badge + accent when stories are new
- **Scrolling ticker** with latest headlines
- **Native-feel UI**: Full screen, no browser chrome, safe area support

---

## Notifications on iPhone

Push notifications on iPhone PWAs require iOS 16.4+.

1. Install the app to your Home Screen first (see above)
2. Open the installed app
3. Tap **Alerts** tab at the bottom
4. Tap **Enable Notifications**
5. Allow when prompted

---

## API Key

This app calls the Anthropic API directly from the browser. The API key is handled by the Claude.ai infrastructure when run via Claude. If deploying independently, you'll need to add your own Anthropic API key to the fetch call in `index.html`:

```js
headers: {
  'Content-Type': 'application/json',
  'x-api-key': 'YOUR_API_KEY_HERE',
  'anthropic-version': '2023-06-01'
}
```

Get a key at: https://console.anthropic.com
