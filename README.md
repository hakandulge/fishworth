# FİSH — FishWorth 🐟

**FishWorth (FİSH)** is a browser prototype that estimates what a fish might be worth. Pick a species, add its size and condition, and get an illustrative value range.

## Try it

Live: _(deployment URL added after deploy)_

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
- **Photo input** — upload a picture or use the phone camera (preview only, see limitations)
- **Size & condition inputs** — length slider (per-species realistic maximums), optional weight, condition rating
- **Estimated value ranges** with size and condition factored in
- **Currency switcher** — USD, EUR, TRY
- **Favorites** and **recent estimates** (saved in your browser)
- **Wildlife & legal warnings** — protected species (CITES-listed sharks, rays, eels, sturgeon, and others) show no market value and a clear warning instead

## Limitations (important)

This is a **demonstration prototype**:

- The photo feature only previews your image. There is **no real AI species identification** — you select the species manually.
- Value ranges are **illustrative demo figures**, not live market prices. Exchange rates are fixed example rates.
- Real photo recognition and live pricing would require external AI and marketplace APIs, which are not connected.

Do not use the estimates for real transactions, and always follow local fishing regulations.

## Tech

A single `index.html` — vanilla HTML, CSS, and JavaScript. No frameworks, no build step, no backend. Favorites and recent estimates use `localStorage` when available.
