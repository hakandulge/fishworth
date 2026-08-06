# FİSH — FishWorth 🐟

**FishWorth (FİSH)** is a browser prototype that estimates what a fish might be worth. Pick a species, add its size and condition, and get an illustrative value range.

## Try it

Live: **https://fishworth.vercel.app**

Or open it locally — it's a single self-contained file with no dependencies or build step:

```bash
# option 1: just open the file
open index.html

# option 2: serve it (recommended)
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Features

- **74 fish species** across nine categories: aquarium, freshwater, saltwater/seafood, sport fish, sharks, rays, eels, and deep-sea wildlife — with Turkish names for common market fish (Levrek, Çipura, Hamsi, Kalkan…)
- **Search** by common name, scientific name, or category
- **Photo species detection** — take or upload a photo and an on-device AI model (TensorFlow.js MobileNet) suggests matching species with confidence scores; tap a guess to confirm. Photos never leave your device.
- **Size & condition inputs** — length slider (per-species realistic maximums), optional weight, condition rating
- **Estimated value ranges** with size and condition factored in
- **Currency switcher** — USD, EUR, TRY
- **Favorites** and **recent estimates** (saved in your browser)
- **Wildlife & legal warnings** — protected species (CITES-listed sharks, rays, eels, sturgeon, and others) show no market value and a clear warning instead

## Limitations (important)

This is a **demonstration prototype**:

- Photo detection is real but limited: MobileNet's ImageNet training covers roughly 16 fish classes (sharks, rays, goldfish, clownfish, salmon, eels, sturgeon…), so many similar species — e.g. levrek vs çipura — can't be told apart. Guesses are suggestions to confirm, not certainty. The model (~7 MB) loads from a CDN on first photo and then runs offline, entirely on your device.
- Value ranges are **illustrative demo figures**, not live market prices. Exchange rates are fixed example rates.
- Live pricing would require marketplace APIs, which are not connected.

Do not use the estimates for real transactions, and always follow local fishing regulations.

## Tech

A single `index.html` — vanilla HTML, CSS, and JavaScript. No frameworks, no build step, no backend. Photo detection uses TensorFlow.js + MobileNet v2 loaded from the jsDelivr CDN, lazily on first use. Favorites and recent estimates use `localStorage` when available.
