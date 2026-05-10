# CLAUDE.md

Agent orientation for the Green Ford codebase.

## Project

Green Ford is a single-file HTML5 canvas RTS prototype, deployed via Vercel.
V2 is in active build. The full V2 specification is in `V2-SPEC.md` and is the
source of truth for all gameplay, content, and structural decisions.

## Repo layout

```
/index.html          single deployable artifact, all code lives here
/V2-SPEC.md          V2 build specification (read this first)
/CLAUDE.md           this file
/music/              .ogg and .mp3 background tracks
/.vercel/            Vercel project link (do not modify)
/.gitignore
```

## Architecture constraints

These are non-negotiable. If you find yourself wanting to break one, stop and
ask Marcus before continuing.

- Single `index.html` file. All HTML, CSS, and JS in one file.
- Vanilla JavaScript only. No frameworks, no TypeScript, no JSX.
- Canvas 2D context only. No WebGL, no Three.js, no Pixi.js.
- No build step. No bundler. No npm. No external CDN scripts.
- File ceiling: ~2500 lines total (V1 is 1182). Approaching the ceiling means
  refactor before adding.
- No new dependencies of any kind.

## Code style

Match the existing patterns:

- Small functions, top-level, no classes for game objects
- Game entities are plain object literals with shared `def()` lookup for stats
- DOM lookups cached in the `dom` object near the top of the script
- Event handlers attached at script bottom, not inline in HTML
- No semicolon-free style, no arrow-only style; mix as appropriate to existing code
- No comments unless explaining a non-obvious decision (the existing code is
  comment-light by design; preserve this)

## Build sequence

V2 work follows the build sequence in `V2-SPEC.md` §11. Do not skip steps. Each
step ends with a working game playable in the browser.

After each step:
1. Verify in browser (open `index.html` directly or `vercel dev`)
2. Confirm acceptance criteria for that step are met
3. Stop and report to Marcus before proceeding to the next step

## Stop and ask before

- Adding any dependency or external script
- Splitting code into multiple files
- Changing the deployment story (Vercel, asset paths, build commands)
- Exceeding the LOC ceiling
- Deviating from V2-SPEC.md scope (including "while I was in there" cleanups
  unrelated to the current step)
- Touching `.vercel/` or `project.json`

## Always

- Test in browser before claiming a step is done
- Preserve the existing aesthetic (ivory + olive + gold + danger red)
- Preserve the Symposium Studios / Marcus Vale credits sequence as-is
- Run a quick frame-rate check on big changes (target 60 fps with ~30 units)

## Music asset paths

Assets are served from `/music/`. The current code references
`music/medieval-fair.ogg` etc. Do not change paths without coordinating with
Marcus.
