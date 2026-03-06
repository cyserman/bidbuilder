# BidBuilder — LED Estimate Tool

A mobile-first estimate generator for LED lighting contractors. Capture site photos, record voice walkthroughs, and generate professional estimates in seconds.

## Live App

**https://cyserman.github.io/bidbuilder/**

---

## Install on Phone

### iPhone (Safari)

1. Open the app URL in **Safari**
2. Tap the **Share** button (bottom center)
3. Scroll down and tap **"Add to Home Screen"**
4. Tap **Add**
5. The app now appears on your home screen like a native app

**Voice Recording:** Use Chrome from the App Store for voice-to-text. If using Safari, record voice notes in the Voice Memos app, then paste the transcript into the app.

### Android (Chrome)

1. Open the app URL in **Chrome**
2. Tap the menu (three dots, top right)
3. Tap **"Add to Home Screen"**
4. Tap **Install**
5. The app now appears on your home screen

---

## Features

- **Voice Walkthrough** — Record notes hands-free (Chrome required)
- **Site Photos** — Capture multiple photos per job
- **AI Estimate Generation** — Enter your Anthropic API key to auto-generate line items from photos + transcript
- **Line Items** — Add/edit materials, labor, and pricing
- **Preview & Print** — Generate clean estimates, print or copy to clipboard
- **Offline Capable** — Works without internet after first load

---

## API Key (Optional)

To use AI features:

1. Go to **AI** mode (top right toggle)
2. Enter your Anthropic API key (starts with `sk-ant-`)
3. Key is stored locally on your device only

Get an API key at: https://console.anthropic.com/

---

## Tech Stack

- Single HTML file, no build required
- PWA manifest + service worker
- Web Speech API for voice transcription
- Anthropic Claude API for AI estimation
