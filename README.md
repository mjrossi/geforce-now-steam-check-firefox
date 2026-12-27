# GeForce NOW check for Steam (Firefox)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A Firefox extension that badges Steam store and wishlist pages with NVIDIA
**GeForce NOW** availability — so you can see whether a game streams on GFN without
leaving Steam.

> **Unofficial project, not affiliated with NVIDIA.** This extension is not made,
> endorsed, sponsored or supported by NVIDIA or Valve. It reads an undocumented NVIDIA
> catalog service that NVIDIA can change, restrict or shut off without notice, so **it may
> stop working at any time**. Availability shown may be wrong or out of date; check
> GeForce NOW itself before buying a game. Provided as is, with no warranty. **Use at your
> own risk.**

On any Steam game's store page or your wishlist, it checks the title against NVIDIA's
GeForce NOW catalog and draws a small badge:

- A green *Playable on GeForce NOW* marker (with an RTX chip on RTX-enabled titles) when
  the game is supported
- A neutral *Not available* marker when it isn't in the catalog
- A *couldn't check* state if the catalog is temporarily unreachable — it **never** shows
  a false "not supported"

![A "Playable on GeForce NOW" banner with an RTX chip injected into a Steam store page header](docs/screenshots/store-badge.jpg)

![A Steam wishlist showing a green "GeForce NOW · RTX" pill on a supported game and a "Not available" marker on an unsupported one](docs/screenshots/wishlist-pill.png)

## Install

- **Firefox Add-ons (AMO)** _(recommended)_:
  [Add to Firefox](https://addons.mozilla.org/firefox/addon/geforce-now-check-for-steam/)
- **From source:** clone the repo, run `just build`, then load it via `about:debugging` →
  This Firefox → Load Temporary Add-on → pick any file in `dist/`. Temporary add-ons
  unload when Firefox restarts.

Badges work as soon as it's installed; there's nothing to accept first. A welcome tab
offers optional direct access to NVIDIA's catalog — worth taking, since it keeps checks
working if NVIDIA ever changes how the catalog may be read, but the extension does not
depend on it.

> Steam's wishlist markup changes often; if a badge ever looks wrong, please
> [open an issue](https://github.com/mjrossi/geforce-now-steam-check-firefox/issues).

## Privacy

> **No data collection, no analytics, no accounts.** The only network request is to
> NVIDIA's public GeForce NOW catalog (`https://games.geforce.com/graphql`); the catalog
> is cached locally for 12 hours and nothing about you or your browsing is ever
> transmitted.

See [PRIVACY.md](PRIVACY.md) for the full policy.

## How it works

A background script caches NVIDIA's GeForce NOW catalog (12 h TTL) and indexes it
by Steam app id. Content scripts on store/wishlist pages look games up and inject
namespaced (`gfn-check-*`) badges. Data source: the GFN catalog GraphQL API the
GeForce NOW web app uses, `https://games.geforce.com/graphql` (the legacy static
`gfnpc-*.json` feed is abandoned and returns false negatives — it is missing
large parts of the catalog, including newer titles).

The green RTX chip reflects each game's per-title `RTX_ENABLED` flag. Membership
tiers are not shown.

## Develop

Requires [mise](https://mise.jdx.dev).

```bash
mise install      # node + just
just install      # npm ci
just check        # typecheck + test + lint
just dev          # launch Firefox with the extension loaded
just package      # build a distributable zip
```

## Build from source

The published extension is bundled with esbuild. To reproduce `dist/` from a clean
checkout (this is also the procedure AMO reviewers follow):

```bash
mise install      # installs the pinned node + just (see mise.toml)
just install      # npm ci — installs exact deps from package-lock.json
just build        # node build.mjs → writes the unpacked extension to dist/
```

`build.mjs` bundles the five entry points (background, store, wishlist, popup,
onboarding) as classic IIFE scripts and copies `src/manifest.json`, `icons/`, and the
extension HTML pages into `dist/`. No post-processing, minification toggles, or
environment variables are involved.

## Debugging

To refetch the catalog, use **Refresh catalog** in the toolbar popup — it also shows how
many games are indexed and how long ago they were fetched. Any Steam pages you have open
re-check themselves when it lands, so there is no need to reload them.

For per-lookup detail, set this flag from the extension's background console
(`about:debugging` → Inspect); it takes effect immediately, no reload needed:

```js
// Log every lookup: index size, and hit/miss per app id.
browser.storage.local.set({ "gfn-debug": true });
```

With `gfn-debug` on, reload a store page (e.g.
`https://store.steampowered.com/app/1285190/` for Borderlands 4) and check the
background console to see whether that app id is present in the indexed feed.

## License

[MIT](LICENSE) © mjrossi

GeForce NOW and RTX are trademarks of NVIDIA Corporation; Steam is a trademark of Valve
Corporation. This is an unofficial, independent project; see the notice at the top of this
page.
