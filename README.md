# ui-sdk-glass

**ui-sdk-glass is Stephen Horton's fork of [Liquid Glass UI](https://github.com/bilalgursen/liquid-glass) by Bilal Gürşen.** The original kit, its engine, its components and its docs ([liquidglass.onemorethink.dev](https://liquidglass.onemorethink.dev)) are Bilal's work, released under the MIT license; this fork keeps that license and its copyright line (see `LICENSE`).

Glass components for React, drawn in WebGL2, with behaviour from [UI SDK](https://github.com/vercel-labs/ui). Each is named for the one thing it does: **press**, **merge**, **travel**, **flow**, **drag**, **hold**, **sort**, **type**, **circle** and more. Copy a file, get exactly what the demo shows.

## What this fork adds

- **The newest UI SDK beta.** `@ui-sdk/core` and `@ui-sdk/react` are pinned to `0.1.0-beta.17` (the original pins `0.1.0-beta.13`), the version used by the finance dashboard this fork is built for.
- **Components for a finance dashboard.** The fork exists to add the components a whole glass dashboard needs; they land here as they are built. So far: `GlassTable` (thousands of rows on one sheet of glass), `GlassDatePicker`, a `label` and `description` on `GlassInput`, and red glass for an error toast.
- **The original, kept up to date.** Upstream's releases are merged in (through 3.2.12), with the fork's additions on top.

The docs site at liquidglass.onemorethink.dev and its `/r/…` registry belong to the original project and describe the original's files, not this fork's. The `liquid-glass` agent skill in this repo is the fork's: it copies the kit from here.

## Install

Copy `src/components/liquid-glass/` from this repo into your project as `components/liquid-glass/`. Requirements: React 19, Tailwind CSS v4, an `@/` alias. Components marked "Needs …" below also need those packages; for UI SDK use the exact versions this repo pins:

```sh
pnpm add @ui-sdk/core@0.1.0-beta.17 @ui-sdk/react@0.1.0-beta.17
```

```tsx
import { GlassButton } from '@/components/liquid-glass'

<GlassButton>Get started</GlassButton>
<GlassButton material="tinted" className="bg-sky-500 text-white">Save</GlassButton>
<GlassButton asChild><Link href="/docs">Read the docs</Link></GlassButton>
```

## The set

One verb each. Nothing overlaps, so picking one takes a second.

| Verb | Component | What it does |
| --- | --- | --- |
| Press | `GlassButton` | Clear or tinted glass button that swells under the pointer. `asChild` puts it on your own `<Link>`. Needs `@ui-sdk/core` and `@ui-sdk/react`. |
| Merge | `GlassActionButton` | Async action button: its arrow is a separate droplet that melts into the body when pressed and stays merged through Deploying… → Deployed ✓. The kit's only gooey effect. |
| Travel | `GlassTabs` | Segmented control whose selection travels as a lens. Ships `GlassLens` for your own Radix Tabs. Needs `@ui-sdk/core` and `@ui-sdk/react`. |
| Flow | `GlassBadge` | One-word badge with its text flowing through the glass. |
| Drag | `GlassSlideToConfirm` | Slide-to-confirm track: drag the glass thumb to the end to run one deliberate action (Sending… → Sent ✓); let go early and it springs back. |
| Hold | `GlassCard` | A frosted glass card that holds your content while its rim bends what slides behind. `live` for moving backdrops. |
| Sort | `GlassTable` | Rows of data on one large sheet of glass: a header, a totals row, heads that sort when pressed, sideways scroll inside. Thousands of rows keep their frost and scroll smoothly. |
| Share | `GlassButtonGroup` | Related actions in one body of glass, side by side or stacked, with separators and text. The whole body swells under the pointer. A toolbar: one tab stop, arrow keys between its items. Needs `@ui-sdk/core` and `@ui-sdk/react`. |
| Open | `GlassDropdownMenu` | Menu of actions that swells out of its button, or out of a whole `GlassButtonGroup`, as one body of glass. Needs `@ui-sdk/core` and `@ui-sdk/react`. |
| Unfold | `GlassPopover` | Small surface its button unfolds into, right where the button is. Needs `@ui-sdk/core` and `@ui-sdk/react`. |
| Grow | `GlassMenu` | Menu its button grows into, on any side, with submenus, checkbox and radio items, groups and shortcuts. Needs `@ui-sdk/core` and `@ui-sdk/react`. |
| Rise | `GlassDialog` | Pane of frosted glass that rises over the whole page while the page dims and waits. Forms, `inline` for a frame, a controller to open it from anywhere, `alert` for a question that must be answered. Needs `@ui-sdk/core` and `@ui-sdk/react`. |
| Part | `GlassAccordion` | Block of glass tiles that part to let one open: the tile steps away, its corners round, and its height springs open a little past its size while the answer clears from a blur. One or several open. Needs `@ui-sdk/core` and `@ui-sdk/react`. |
| Arrive | `GlassToaster` | Toasts of frosted glass. The page leans in towards the place where one is about to stand, it comes up out of it, and a ripple runs out as the page lets go. They pile up behind the newest; a press opens the pile into a list under a header of glass buttons that shows less or clears it, and each is swiped away. `toast()` from anywhere, types, promises, actions. Needs `@ui-sdk/core` and `@ui-sdk/react`. |
| Spin | `GlassDateReel` | Date and time picker of wheels that turn like a drum: flick one and it glides on and lands on an entry; drag one past its end and it stretches and comes back. Every wheel is a segment of UI SDK's Date Input, so the keyboard, typing and the form work as in any date field. Needs `@ui-sdk/core` and `@ui-sdk/react`. |
| Turn | `sweepPage` | A whole page that turns behind a band of colour: the page leans in towards where the band will come from while the work runs and is struck as the band leaves, and the next page is there behind it. You choose where the band comes from and its four colours. A function, not a component; no packages. |
| Slide | `RangeSlider` | Range slider whose glass pill opens into a wide lens that bends the track while it is held. Needs `@ui-sdk/core` and `@ui-sdk/react`. |
| Flip | `Switch` | On/off switch whose knob swells into clear glass as it crosses the track. Needs `@ui-sdk/core` and `@ui-sdk/react`. |
| Tick | `Checkbox` | Checkbox under a cap of clear glass, at rest too. Needs `@ui-sdk/core` and `@ui-sdk/react`. |
| Find | `GlassSearch` | Search field that looks in several layers at once: left empty, its layers bud off its end as droplets; typed in, it grows down into its results. Needs `@ui-sdk/core` and `@ui-sdk/react`. |
| Type | `GlassInput` | Text field of frosted glass whose clear button pinches off its end as a droplet while there is text and melts back in when there is none. A value that fails its check shakes the field, and its message rises in under it. `label` and `description` put a label above it and a line under it; `type="search"` adds a magnifier. Needs `@ui-sdk/core` and `@ui-sdk/react`. |
| Stretch | `GlassSelect` | Select whose list swells out of its button as one body of glass, on a neck that stretches and snaps. Ships `GlassPopup` for your own menu or popover. Needs `@ui-sdk/core` and `@ui-sdk/react`. |
| Circle | `GlassDatePicker` | Date field to type into, whose calendar swells out of the whole field as one body of glass; the value is a plain `YYYY-MM-DD` date. Two side by side make a From and To pair. Needs `@ui-sdk/core` and `@ui-sdk/react`. |

No npm dependencies, except the components marked "Needs …". Every component has a page with live examples, the exact demo source, "use it for / not for" and props in this repo's docs site (`pnpm dev`); the original's pages are at liquidglass.onemorethink.dev.

## AI assistants

`pnpm build` writes `llms.txt` and `llms-full.txt` into `public/` for this repo's own docs. The `skills/liquid-glass/` skill tells agents which component to use, to copy `src/components/liquid-glass/` from this repo with UI SDK `0.1.0-beta.17`, and to copy files verbatim instead of re-implementing the glass.

## Develop

```sh
pnpm install
pnpm dev     # Vite dev server
pnpm build   # prerenders every page in English and Turkish, generates llms.txt, Markdown and the registry
```

See `AGENTS.md` for the repo layout and rules. Deploys to Cloudflare Pages (`.output/public`).

## Sponsors

Liquid Glass is free and MIT licensed, built and maintained by one person. Sponsors pay for the time that goes into new components, fixes and the docs.

<!-- Sponsor logos go here, by tier (Platinum, Gold, Silver): one row per sponsor in src/site/sponsors.tsx, one cell here. -->

**Gold**

<a href="https://thriveondev.com/?utm_source=github.com/bilalgursen/liquid-glass"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/sponsors/thriveondev-dark.svg"><img src=".github/sponsors/thriveondev.svg" alt="ThriveOnDev" width="240" height="72"></picture></a>

**Individual sponsors**

<a href="https://github.com/f"><img src="https://github.com/f.png?size=96" alt="@f" width="48" height="48"></a>

[Become a sponsor](https://github.com/sponsors/bilalgursen) · [Where your logo appears](https://liquidglass.onemorethink.dev/sponsors)

## License

MIT — see `LICENSE`. Copyright (c) 2026 Bilal Abdullah Gürşen, the original author; changes in this fork are released under the same license.
