# Sonic Globe 🌍

Spin a 3D globe, tap a glowing dot, and hear a song from where it was born. Mobile-first, a single `index.html`.

- **72 hand-picked songs** across 9 regions: South Asia, Latin America, Caribbean, Africa, MENA, Europe, East & SE Asia, North America, Oceania.
- **Tap a dot** to see the song's origin city and country, language, genre and culture (for example Pune gives Marathi film folk-pop, and Guadalajara gives Mexican ranchera).
- **Play a 30-second preview** (via the free iTunes Search API) or open the song on YouTube or Spotify.
- **Drag to spin, pinch or buttons to zoom.** Filter by region, search the full list, or hit Surprise.
- Works on phones: safe-area insets, 100dvh, 44px+ touch targets, reduced-motion support.

## Notes
- "Origin" means the city the song or its artist comes from. Free music data doesn't record where a track was physically produced, so the song list is curated by hand.
- 3D by three.js (cdnjs). The globe texture loads from jsDelivr; if it is offline the globe still works with a plain surface and graticule.
- No API keys, no backend, no tracking.

**Live:** https://sonic-globe-omega.vercel.app

## Architecture and evaluation

![Component map and evaluation](docs/architecture.png)
