# Toys

Small, juicy web toys. Each one is a single HTML file: plain JavaScript on a 2D canvas, sound synthesised with WebAudio, no libraries, no accounts. Built with AI.

Live at https://seymurglv.vercel.app

## Context Jar

How big is a million tokens? A market stall sells tokens by weight. Tap a sack and it pours into a glass jar that holds exactly 1,000,000 tokens. One grain is one tweet.

Play: https://seymurglv.vercel.app/context-jar

| Sack | Tokens (≈) |
|---|---|
| A tweet | 70 |
| An email | 250 |
| An hour of meeting | 12,000 |
| The Great Gatsby | 63,000 |
| War and Peace | 770,000 |
| King James Bible | 1,040,000 |
| Linux kernel | 500,000,000 |

Counts are estimates at about 0.75 words per token and vary by model.

- **Touch or mouse:** tap a sack to pour. Tamp down squeezes the jar, Tip out empties it, Copy my jar copies a line to share.
- **Keyboard:** 1–7 pour, T tamp, E tip out, C copy, M mute.

## Run locally

Any static server works, for example:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Fonts

Yellowtail (Apache License 2.0) and Caveat Brush (SIL Open Font License), self-hosted from Google Fonts.

## License

MIT
