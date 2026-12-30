# CLAUDE.md

This file orients Claude Code to the project. Read this first.

> **Note on provenance.** An earlier `CLAUDE.md` (from the spec-package export)
> described the project as "a spec package, not running code" with a
> `source-map-spec/` layout. That is now out of date: this repo has grown into
> the full project — spec **plus** a data lineage, validation tooling, a clean
> canonical seed, CI, and a runnable app. The binding editorial principles and
> working-style notes below are preserved from that export; the layout and state
> sections have been corrected to reality. The single best orientation document
> is **`ASSESSMENT.md`**.

## What this repo is

**The Source Map / Parallels of the Gods** — a comparative-cosmology project that
maps every documented deity, divine concept, and cosmological figure across world
traditions onto a four-tier Gnostic framework (Source / Council / Demiurge /
Archons + Cross-Tier). It is now both a **specification** and a **working data +
app** project.

## Repo layout (actual)

```
divine-origins/
├── ASSESSMENT.md          ← START HERE: full project assessment + roadmap
├── CLAUDE.md              ← this file
├── README.md              ← spec-package overview
├── QUICKSTART.md          ← run the app / validate data / read the spec
├── docs/                  ← 00 (original feature spec) + 01–06 (maintained spec)
├── methodology/master-prompt.md
├── data/                  ← seed data, ALL generations + history/
│   ├── source_map_seed_data_v080.json   ← CANONICAL, CI-gated, clean
│   ├── source_map_seed_data_v010/030/040/050/060/065/070.json  ← provenance
│   └── history/           ← per-version INDEX companion docs
├── tools/
│   ├── validate_seed_data.py   ← referential-integrity validator (CI gate)
│   └── forward_port.py          ← builds the clean v0.8.0 from v0.6.5 + v0.7.0
├── reports/               ← defect manifests per version + AUDIT + FORWARD_PORT
├── app/                   ← the UI
│   ├── divine-origins-combined.html ← the shipped single-file site
│   ├── build_combined.mjs ← builds it (node app/build_combined.mjs)
│   ├── library/           ← Divine Origins library sections + WebGL universe
│   ├── vite/              ← Source Map app (React 19 + R3F), also builds standalone
│   ├── build-v050/        ← Python pipeline that generates the v0.5.0 HTML
│   ├── parallels-of-the-gods-v050.html      ← standalone build
│   └── divine-origins-library-v050.html     ← larger "Divine Origins" library
├── scripts/               ← self_test.py (docs), build_pdfs.sh
├── tests/test_outputs.md
├── pdfs/ · SOURCE-MAP-SPEC-COMPLETE.md/.pdf
└── .github/workflows/ci.yml   ← gates docs self-test + seed validation + app build
```

## Holy Sites (app/library sections/sites.js)

- **Deep dives** — `app/library/data/sites/deep-dives.js`: famous sites, relics, symbols and
  lore, each with *what it is / what the lost-history side claims / what the evidence shows*,
  plus links to Source Map deity ids and sacred-text ids. Photos: `app/library/img/sites/`,
  credits in `data/sites/deep-dive-images.js` and `tools/sites/deep_dive_photos.json`.
- **Every recorded site** — `app/library/sites/` (index.json, `c/<country Q-id>.json`,
  `t/<dedicatee Q-id>.json`), generated from Wikidata (CC0):
  `python3 tools/sites/pull_sites.py` (QLever, writes gitignored `tools/sites/raw/`) then
  `python3 tools/sites/build_sites.py`. Deity links: automatic name match against the seed,
  corrected by `tools/sites/deity_map_overrides.json`.
  The Source Map's **Sites** tab reads `app/vite/src/site-counts.json`.
- `node tools/sites/check_sites.mjs` (CI) fails on any deep-dive link or data file that doesn't exist.
- Never write `<img …>` tag text inside JS that gets inlined into index.html: the browser's preload
  scanner reads it and requests the template text as a URL. Build image nodes with the DOM.

## Reuse before you build

Before building a new system, look for an existing one we can reuse or extend.

1. Search this repo first, including its other branches (`git fetch origin`, then `git grep`).
2. Then check the owner's other repos. Many of them already have the same kinds of parts: full screen handling, page transitions, leaderboards, rate limits, offline support, 3D people, cars and film finish.
3. If something close exists, extend it. Build new only when nothing fits, and say in the pull request what you found and why it did not fit.

## Two test harnesses (don't confuse them)

- **`scripts/self_test.py`** validates the **documentation** (terms, JSON blocks,
  cross-refs). Bar: **102/102**. Run after any doc edit before committing.
- **`tools/validate_seed_data.py`** validates the **seed data** (foreign keys,
  dangling refs, self/mislinked parallels, triage contradictions). Exits non-zero
  on any Severity-1 defect. CI gates the **canonical v0.9.4** file with it.

A green self-test says nothing about the data. Always run the data validator on
any seed you touch.

## When the user asks you to do something

### "Validate / fix the data"
Run `python3 tools/validate_seed_data.py data/source_map_seed_data_v094.json`.
The canonical seed must stay at 0 Severity-1 / 0 Severity-2. To regenerate it
from sources, `python3 tools/forward_port.py`. Never hand-edit in a way that
reintroduces dangling `parallel_facets` or orphaned `tradition_id` FKs.

### "Expand the node list" / "add a tradition"
Apply the seven-step methodology in `docs/02` to every node, with all schema
fields from `docs/01` §3 + the additions in `docs/02` step 6. Write results into
a new `data/source_map_seed_data_vNN.json`, then **validate it** and commit a
manifest. Extend the parallel table in `docs/01` §5.

### "Run / build the app"
The shipped site is built by `node app/build_combined.mjs` (locked deps via
`npm ci`). The Source Map alone runs from `app/vite/` (`npm ci && npm run dev`). It embeds the
seed inline and supports JSON upload, so it can load any
`data/source_map_seed_data_*.json` — including the clean v0.8.0. The standalone
HTML builds in `app/` open directly in a browser. The v0.5.0 HTML is generated by
the pipeline in `app/build-v050/`.

### "Edit a doc"
After any edit, **run `python3 scripts/self_test.py`** before committing. The bar
is **102/102**. If a test fails, the test is usually right and the doc is wrong.

### "Rebuild the PDFs"
`bash scripts/build_pdfs.sh` (needs pandoc + weasyprint). Outputs to `pdfs/`.

## Editorial principles (binding — don't drift)

1. **Proponent voice by default.** Each tradition speaks in its own voice. No disclaimers in default-mode content.
2. **Scholarly mode is a separate panel.** Caveats go in `docs/03`'s panel structure — never interleaved with proponent text.
3. **Structural function over surface similarity.** Two figures match because they perform the same cosmic role, not because they share a name or animal.
4. **Genealogical vs. typological distinguished.** Documented historical transmission is one thing; pattern-based parallel is another. Tag accordingly per `docs/06`.
5. **Living traditions respected.** Practitioners may disagree with comparative readings; the standing caveats in `docs/03` make this explicit.
6. **No invented citations.** Use only the scholars and works listed in `docs/03`. If a citation is needed and not in the library, say so and ask.
7. **Restricted practices: named, not instructed.** `docs/04` describes practice families and risks but does not provide working instructions for traditions that require initiation.

## What you should never do

- Force a Cross-Tier figure into a single tier just to simplify the database
- Match figures by name, iconography, or domain alone
- Add disclaimers in default-mode essence text
- Cite scholars vaguely or invent sources
- Treat the four-tier framework as the only valid lens
- Conflate Sitchin's Anunnaki-as-ETs reading with the structural Enki-as-craftsman reading
- Encourage unguided practice in traditions that explicitly warn against it
- Skip the self-test before committing doc changes
- Commit a seed that fails `tools/validate_seed_data.py` as the canonical file

## Project context (from the user)

The user (KCTW) is building this on mobile via the Claude app. Prefers complete,
ready-to-run scripts over iterative back-and-forth. Works in dense, structured
reference documents with honest critical annotation. Large builds get split into
numbered Python scripts (Part 1, Part 2…).

This project is described by the user as critically important. The standard is not
"good enough" — it's "holy shit, that's done."

## Current state

- **Canonical data:** `v0.9.4` — 319 traditions, 1,744 deities, 2,213 facets,
  1,753 parallels (v0.9.4 = v0.9.3 + `data/batches/v094_slug_fixes.json`: two parallels re-pointed
  to the facet of the figure their id names, via the new `parallel_edits` key; v0.9.3 = v0.9.2 + `data/batches/v093_sacred_name.json`: Sacred Name /
  Hebrew Roots tradition with Yahuah and Yahusha, linked by identity to Yahweh, Jehovah,
  Yahawah, Jah and Christ; v0.9.2 = v0.9.1 + `data/batches/v092_fixes.json`: Yúcahu
  from Pané, six empty duplicate traditions removed); validates 0 Severity-1 / 0 Severity-2. Built by
  `tools/merge_batches.py`: v0.9.0 = v0.8.0 + regional batches; v0.9.1 =
  v0.9.0 + occult/Hermetic, UFO & new-religion, and New Age batches
  (see `reports/EXPANSION_v090.md`, `reports/EXPANSION_v091.md`). The app
  embeds a copy at `app/vite/seed-data.json` — keep it identical.
  Coverage is audited with `tools/audit_coverage.py` against
  `tools/coverage_checklist.json` (452/452 in v0.9.3; unchanged in v0.9.4, which only re-points two parallels). The same figure under
  different names gets one record per tradition, joined by typed `identity` /
  `derivation` links (e.g. HaSatan → Satan → Iblīs; Set = Satan per the Temple of Set).
- **Full data lineage committed:** v0.1.0 → v0.3.0 → v0.4.0 → v0.5.0 → v0.6.0 →
  v0.6.5 → v0.7.0 → v0.8.0 → v0.9.0 → v0.9.1 → v0.9.2 → v0.9.3 → v0.9.4, each with a defect manifest in `reports/`.
- **App:** `app/divine-origins-combined.html` — one self-contained file: the
  Divine Origins library (`app/library/`) with the Source Map app (`app/vite/`,
  React 19 + React Three Fiber + GSAP, canonical v0.9.4 seed) mounted inside it
  in a shadow root. Default Source Map view is the 3D **Cosmos**
  (`app/vite/CosmosView.jsx`); a WebGL galaxy (`app/library/js/universe.jsx`)
  runs behind the library. Both need a hardware GPU and fall back to 2D views.
  Rebuild with `node app/build_combined.mjs` (CI runs it on every push/PR).
- **Theme:** Blue Qur'an Night — indigo surfaces + silver text (dark) and a
  lapis-on-paper version (light); the page follows the device's colour setting.
  One interactive colour per mode, Amiri + Noto Sans, no glass blur, no glow,
  no all-caps labels. Tokens for both modes live in `app/library/css/theme.css`
  (loaded last). The Source Map follows the same setting: its `--sm-*`
  variables live in the `<style>` block of `ParallelsOfTheGods.jsx`; the
  Network canvas uses `PAL()` (canvas can't read CSS variables).
  **The 3D Cosmos star map (`CosmosView.jsx`) is frozen**: it stays dark, in
  both modes, exactly as shipped (`.cosmos` forces the dark `--sm-*` vars).
  Never restyle or "fix" it during a theme or colour change without the
  user's explicit OK.
  App icon + share image: `app/library/icons/` (og-image-vN.jpg: new file name
  whenever the baked-in tradition count changes).
- **Tradition tabs:** each of the 15 tradition groups shows a real photo on its
  rail tab and home card (`app/library/data/traditions/tab-images.js`, crops in
  `img/traditions/tabs/`, credits under the rail).
- **Image honesty:** every artifact photo's `match` field drives a fine-print note
  (`matchNote` in `app/library/data/artifact-images.js`): a deity photo that is not
  that deity, an identified-but-unlabelled figure, a later copy of a text, or a
  related object instead of the text/calendar itself always says so under the photo.
  New photos must carry an honest `match` in `img/sources.json` and the JS file.
- **Spec package** complete and self-tested at 102/102 green.
- **CI** gates docs + canonical seed + the app build on every push/PR.
- **Next horizon:** move the library sections onto the v0.8.0 data (they still
  use the May dataset: 23 deities / 15 traditions); Timeline view and the
  My Map overlay in the Source Map.
  See `ASSESSMENT.md` §8 roadmap.
