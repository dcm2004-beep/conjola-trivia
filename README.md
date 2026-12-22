# 📍 Lake Conjola Photo Hunt Trivia

A one-night photo-guessing trivia game. Players see a photo taken around Lake Conjola and drop a pin on a map where they think it was taken. Closest pin (within 50m) wins!

**Throwaway script** — built for a single game night, not long-term hosting.

## How It Works

- **Host** opens `index.html?host=1`, enters the Host PIN (set in the source as `HOST_PIN`), and uploads photos. EXIF GPS is auto-detected from each photo; coordinates are editable per photo with a live map to verify.
- **Players** scan the QR code (or open the page URL), enter a name, and wait in the lobby.
- Host starts a 60-second round → players tap the map to place their pin and lock in.
- When the countdown hits zero, the answer **auto-reveals** and standings are shown.

## Scoring

- 🎯 **1 point** for any guess within **50m** of the answer
- **+1 bonus** for the single closest guess of the round
- Max 2 points per round

## Setup

1. Paste your Firebase web config into `FIREBASE_CONFIG` at the top of the `<script>` block in `index.html` (Realtime Database required).
2. Set your `HOST_PIN` in the same block.
3. Host the file over **HTTPS** (GitHub Pages works — Settings → Pages → main branch). HTTPS is required for the crypto used to store photo locations; there is an insecure-HTTP fallback but it's weaker.
4. Upload photos from the **Files** app on Android (not Google Photos) so EXIF GPS isn't stripped.
5. Use the setup checklist on the host dashboard to confirm every photo has a location before starting.

## Notes

- Map max zoom is capped at 18 — Esri satellite imagery has gaps above that in regional areas.
- "Reset Scores" wipes players and guesses but keeps uploaded photos.
- No server-side security rules are configured — fine for a trusted group of friends for one night; anyone with the DB URL can read raw data.
