# stephen.glass

Static Astro 7 personal landing page (Tailwind 4, strict TS), deployed to GitHub Pages. `README.md` is Stephen's GitHub profile README—keep project docs in `USAGE.md`.

## Design Invariants

- **Paper and ink only:** Light-only palette (`src/lib/palette.ts`, mirrored in `src/styles/global.css`). Flat surfaces driven by type, scale, and alignment—no gradients, shadows, rounded cards, monospace, header, or footer.
- **Content:** `Stephen Glass` (no title/role, single line filling the 48rem measure) and three link rows: GitHub, Email, Tonelabs (`src/data/site.ts`). Show Tonelabs by name only; never mention "founder", "studio", or "games" (enforced by e2e).
- **Name typography:** Re-measure `inkEm` and `bearingEm` in `src/lib/name.ts` whenever the font, weight, or tracking changes, then re-run `npm run brand:assets` and commit `public/`.
- **Tonelabs row:** The sole dark row (`obsidian`/`bone`) with slow 1-bit Bayer beams masked behind the text.
- **Tony & laser dot:** Pixel cat on the links' top-right rule, scaled by whole `--tony-cell` pixels (16×15 sleeping Tony on 404). Petting uses grid-snapped `steps()`, Bayer dissolve, and plain `ink-dim` text (no emoji, bubbles, or full-screen overlays). The laser dot moves autonomously and never follows the pointer.
- **Favicon:** Ink square on a paper tile (`src/lib/icon.ts`); no cat.
- **Layout:** Pure CSS auto layout in `src/components/Home.astro` (full on portrait/squarish screens up to 100rem; compact on wider screens).

## Rules & Gotchas

- **Base path:** May be served under `/<repo>/`. Always use `withBase()` / `absoluteUrl()` from `src/lib/url.ts`.
- **Motion:** Ambient motion pauses offscreen or in hidden tabs (`whileOnScreen`) and respects `prefers-reduced-motion` (still dither frame, no laser).
- **Pure `src/lib/*`:** Keep DOM-free with erasable TS and relative `.ts` imports (`node --test` and `scripts/generate-brand-assets.ts` import directly; `url.ts` is the sole `import.meta.env` exception). Client scripts must not import `sprites.ts` at runtime—pass measurements through markup.
- **No-JS fallback:** Every link must remain visible without JS; JS-only elements start `hidden`.
- **Astro under agents:** `astro dev`/`preview` background themselves when run by an agent. Pass `--ignore-lock` to stay in the foreground; stop stale servers with `npx astro dev stop`.

## Checks

`npm run lint && npm run check && npm test && npm run build && npm run e2e` (pre-commit runs `lint` and `check`).
