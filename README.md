# interactive-simulations

A [Claude](https://claude.com/claude-code) **skill** that generates PhET-style,
parameter-driven, **interactive educational simulations** as a single
self-contained offline HTML file.

The learner drags a slider or flips a toggle and watches a real phenomenon
respond — a lens forms an image, a circuit lights up, particles speed up as you
heat them. One concept, honestly modeled, playable on a cheap tablet with no
network.

## Why

Good science and math teaching needs *manipulable* models, not just pictures.
[PhET](https://phet.colorado.edu/) proved this, but its simulations are large,
online, and not editable per-curriculum. This skill lets anyone generate a
focused simulation for a specific concept, in minutes, as a **single `.html`
file that works offline** — so it can be downloaded, reviewed, dropped into a
content system, synced to devices, and opened in the field with no signal.

## What it produces

One `.html` file that:

- runs with **zero network** (all CSS/JS/images inline),
- is **touch-first** and responsive for tablets,
- respects **light/dark** and basic **accessibility**,
- uses **correct physics/relationships** with real units,
- renders cleanly inside a **WebView** or an `<iframe srcdoc>`.

That single-file, offline contract is deliberate: it makes the output trivial to
store, validate, cache, and render on-device.

## Use it

Install the skill where your Claude reads skills, then just ask:

> "Make an interactive sim for Grade 8 showing how a convex lens forms an image
> as you move the object closer."

Claude will pin the concept, pick a matching archetype, write a parameter plan,
and emit the single HTML file.

## Structure

```
interactive-simulations/
├── SKILL.md                         # the skill: contract, interaction model, pedagogy, workflow
├── references/
│   ├── archetypes.md                # proven sim patterns (ray diagram, circuit, states of matter, …)
│   └── offline-and-webview.md       # self-containment rules, CMS validation check, WebView delivery
└── examples/                        # sample generated simulations
```

## Delivering sims to an app

Because each sim is a self-contained HTML string, a host app renders it with no
hosting or network:

- **Web:** `iframe.srcdoc = simHtml`
- **Flutter / mobile:** `webViewController.loadHtmlString(simHtml)` (enable JS)

A content system can auto-validate a dropped file against the "no external
requests" rule (regex check in `references/offline-and-webview.md`) to guarantee
it will work offline before publishing.

## License

MIT — see [LICENSE](LICENSE).
