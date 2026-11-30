# घर से दूर — Light one for them 🪔

**A single-file web app for people spending Diwali away from family.** Name the people you miss, tap a diya for each of them, and share the picture. No login, no backend, no build step.

<p align="center">
  <img src="demo.gif" width="360" alt="Adding names and tapping diyas to light them">
</p>

**Live:** `https://YOUR-USERNAME.github.io/diya-for-the-distant/` ← replace after enabling Pages

---

## Why I built it

I was alone on Diwali 2026. Lighting diyas is something you do with family, and I couldn't. So I built a place to light one for each person I was missing, and made it so anyone on their phone could do the same in under a minute and post it (reminding them of thier loved one).

## What it does

1. Type a name → a dark diya appears.
2. Tap it → it lights, with a flicker.
3. "Make my picture" → renders a 1080×1350 poster of your lit diyas, ready for X, Instagram or WhatsApp.
4. Share via the phone's native share sheet, or one tap to the X composer with the caption pre-filled.
5. Optional ambient music (tanpura-style drone and bells), generated in the browser.

## How it's built

| Area | Choice | Why |
|---|---|---|
| Stack | One `index.html`, vanilla JS, no framework, no dependencies | Opens instantly on a slow phone; anyone can fork and edit it in a text box |
| Design | Retro desi matchbox-poster style, Devanagari + Latin in one typeface (Baloo 2) | Looks like the Diwali posters people already share, not a generic app |
| Diyas | Inline SVG, lit/unlit via CSS classes and keyframes | No image assets, crisp at any size, animatable |
| Share image | Drawn from scratch on `<canvas>` (sunburst, diyas, names, caption) and exported as PNG | Pixel-identical on every device; no html2canvas quirks |
| Sharing | Web Share API with the image file where supported, X intent link as fallback, clipboard as last resort | Works on iOS Safari, Android Chrome and desktop |
| Audio | Web Audio API oscillators | Original sound, no licensing, nothing to download |
| State | `localStorage`, wrapped in try/catch | Survives a refresh; still works if storage is blocked |
| Accessibility | Buttons with `aria-pressed`, visible focus, `prefers-reduced-motion`, light and dark colour scheme | |

Zero external requests apart from the font.

## Run it

Open `index.html`. That's it, nothing else.

## Host your own

Fork → Settings → Pages → Source: `main`, root → Save. GitHub gives you a link in about a minute.

## Remix

Everything is in `index.html`:
- Colours: `:root` variables at the top of the CSS.
- Headline and copy: the `<header class="hero">` block.
- Closing line on the picture: `makePicture()`.
- Caption text: `caption()`.

Version for Eid, Christmas, Lunar New Year, Onam? Please do, and tag me.

## License

MIT. Made by someone who was alone this Diwali. Pass it on.
