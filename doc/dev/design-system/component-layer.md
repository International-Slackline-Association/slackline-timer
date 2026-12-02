# The Component Layer — "Micro Templates"

> Companion to `design-system.md`. That doc defines the **tokens and the look** (color, type,
> spacing, the race-state language). This doc defines the **reusable components** that render that
> look — the small, presentational, formatting-owning building blocks that sit between the raw
> tokens and the pages, and guarantee that the same visual concern is drawn the same way
> everywhere. Internally we call them **micro templates**: not page templates, but the smallest
> unit of "this is how we render a _thing_" (an athlete name, an elapsed time, a plate, a flag).
> The binding rules are [`decisions.md`](../decisions.md) **ADR 0034**.

---

## 1. What problem the micro-template layer solves

The design tokens are single-sourced and guarded (`tokens.ts` ↔ `tokens.css` parity test), and the
**labels and pure formatting** are centralized (`roundLabel`, `genderLabel`, `formatMs`,
`resultLabel`). Neither guarantees the **visual rendering of recurring domain concepts**, which is
where drift creeps in.

A concept like "an athlete's name, LAAX-styled (bold first / light last, caps)" is a token
_composition_: it uses `fonts.display`, a tracking value, a shadow policy, and a first/last split
rule. Tokens alone can't guarantee it renders identically in the VS card, the rankings row, and the
bracket — only a **shared component** can.

The layer makes "render an X" a single decision, reusable across MUI admin, operator controls, and
non-MUI broadcast overlays, without a monolithic component that tries to do everything:

| Goal                       | Mechanism                                                                                                                                                     |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Consistent look**        | One component per concept, styled only from tokens; enforced by lint + review.                                                                                |
| **Proper formatting**      | Formatting logic lives in `app/util/*` (pure) and is _consumed_ by exactly one presentational component per concept — never re-derived at a call site.        |
| **Consistent integration** | A small, predictable component API (variants + slots + polymorphism) so the _same_ component drops into all three surfaces with only a context prop changing. |

---

## 2. The layering model (and why not literal "atomic design")

Layer **primitives → patterns → templates**; the value is the layering, not the vocabulary.

Atomic design (atoms/molecules/organisms/templates/pages) doesn't fit this code: its category
boundaries are ambiguous in practice (a dropdown or a masthead has no reliable class), and it layers
by visual complexity only, so it models none of the state, interaction, or business logic the
timer/overlay components carry — strict adherence over-fragments them.

The model, after Brad Frost's core / recipe / smart framing:

1. **Tokens** — `theme/`.
2. **Primitives** — "dumb", presentation-only, token-consuming. A polymorphic `Box`, a
   `Text`/`Numeral`, a `Plate`. Smaller, more primitive components reuse best.
3. **Components ("micro templates")** — a _promoted_ pattern: `AthleteName`, `ElapsedTime`,
   `RankBadge`, `FlagRow`. Content-agnostic, token-styled, one per concept.
4. **Recipes** — product-/surface-specific compositions built _from_ the above by the page author
   without changing the shared layer: `VsOverlay`, `RankingsOverlay`, an admin `TimesTable`.
   Recipes that prove reusable **graduate** into layer 3 — the promotion rule (§8).
5. **Pages / routes** — the `/stream/*`, `/admin/*`, control pages.

> Naming: a **pattern** is an as-yet-unnamed recommended composition; a **component** is a pattern
> that's been _promoted_ to a packaged, reusable resource. Promotion is an explicit step, not
> automatic.

---

## 3. Component API design — composition vs configuration

Pick the API model per layer, not per component:

- **Configuration** — the consumer passes data/props; the component renders itself. Enforces
  consistency, but as requirements grow it suffers **prop explosion** (a `Formik`-wrapping `Input`
  that grows a render-prop per feature until it collapses) and resists anything slightly
  off-default. Shopify Polaris sits at this end.
- **Composition** — the consumer assembles small building blocks (compound components, slots).
  Flexible and cheaper to maintain, but correctness (a11y, consistency) moves to the consumer;
  unconstrained flexibility is what _produces_ inconsistency. MUI sits at this end.

The middle ground is **slot-based compound components**: named slots (Primer's
`ActionList.LeadingVisual`, React Aria's `slot="previous"`) accept only specific children, keep
positioning/styles _inside_ the component, and share state implicitly via React Context — no prop
explosion, no free-form-CSS drift.

**Rule:** **configuration for leaf micro-templates** (`ElapsedTime`, `AthleteName`, `RankBadge` —
locked down, since consistency is the point) and **composition/slots for containers** (`Plate`, a
`StatCard`, the overlay shells). Leaf renderers must be identical everywhere; containers must flex
across three surfaces.

### Polymorphism: `as` / `component` vs Radix `asChild`

- **Polymorphic `as` / MUI's `component` prop** does **no prop merging** (the consumer forwards
  props/refs), **fails silently** on a forwarded prop the target doesn't support, and its full
  typing (esp. with refs) is complex and can slow `tsc`.
- **Radix `asChild`** merges props via `React.cloneElement`, which weakens TypeScript checking on
  the child (compiles, fails at runtime); `cloneElement` is soft-deprecated by the React team.

**Rule:** the plain **`component`/`as` prop** on our own primitives (what MUI's `Box`/`Typography`
already give), a **small** polymorphic surface (one or two primitives), no `asChild`, no headless
library. This is a Vite SPA, so React Server Components constraints don't apply.

---

## 4. How real design systems solve "same component, multiple visual contexts"

The same concept renders on an MUI admin page, an operator control page, and a chroma-keyed OBS
overlay. The patterns this layer uses:

- **MUI theme `variants`.** `components.<Name>` in the theme exposes `defaultProps`,
  `styleOverrides` (keyed by **slot name**, `root` = outermost), and **`variants`** — `{ props,
style }` entries applied when an instance's props match (the matcher can be a callback). The
  theme **isn't tree-shakable**, so heavy customizations belong in a **wrapper component** → leaf
  micro-templates are _wrappers_, using theme `variants` only for light, prop-selected skinning.
- **Adobe React Spectrum — behavior and style in separate layers.** React Stately (pure
  state/logic), React Aria (behavior + a11y + locale formatting, hooks returning props to spread,
  zero default styling), React Spectrum (styling). Our analogue: pure logic in `app/util/*` and
  hooks, rendering per surface. Keep that seam clean.
- **Braid (SEEK) — the strict end.** High-level components (`Text`, `Heading`, `Card`, `Button`)
  omit `className`/`style`, so gaps surface as explicit requests instead of local overrides; the
  one escape hatch is a low-level `Box`. → **overlays don't accept arbitrary `sx`/`style` for
  templated concepts.** A plate that needs a new variant gets it in the component, not at the call
  site.
- **Hybrid layering.** Composable **primitives**, wrapped in **opinionated, configured**
  components for the common cases.

**For Slackline Timer:** one component per concept, a `context`/`variant` prop
(`"admin" | "control" | "broadcast"`) selecting sizing/shadow policy, styled only from tokens, with
**no `sx` escape hatch on templated concepts**.

---

## 5. Token integration — the one thing to get right

Tokens exist in two forms: the TS objects (`colors`/`fonts` in `tokens.ts`) and the `--tl-*` CSS
custom properties (`tokens.css`). CSS variables keep the token **visible in dev tools** and are
**consumable from plain CSS**, which is how a non-MUI overlay shares the MUI palette with zero
duplication. MUI's `CssVarsProvider` (auto-generated `--mui-*` vars + `theme.vars`) is one bridge
between TS tokens and CSS-var surfaces, not the only one; the hand-rolled `tokens.ts` +
`tokens.css` + parity test is equivalent and stays (ADR 0034).

**Convention (§10 Q1), enforced by lint:** _inside a React/MUI tree, reach tokens through the theme
(`theme.palette` / imported `colors`); only reach for `var(--tl-*)` in non-React CSS (SVG, canvas,
raw `document.body` styling)._ The micro-template components then have a single, checkable access
path.

### Enforcement is the point — and it can be automated

Consistency that relies on reviewer memory decays, and any surface styled outside the token system
silently breaks on a theme change — so enforcement is total, not advisory (as in Atlassian's
`ensure-design-token-usage` and MetaMask's `color-no-hex` ESLint rules).

Two layers enforce it here. `eslint.config.js` bans hex literals and `var(--tl-` strings in
`web/src/**/*.tsx` (`no-restricted-syntax`, ADR 0034 §1/§6; the raw-value carriers `tokens.ts`,
`tokens.css`, `overlayBg.ts` are not `.tsx`, so they need no allow-list). `web/test/app/noRawColour.test.ts`
fails on any raw hex / `rgb()` / `hsl()` literal in code anywhere under `app/` outside `app/theme/`,
with an explicit, self-checking allowlist of real-world reference colours (the Buzz! handset
swatches, the national flag art) — design-system §9. The same file's `app/ px lengths` suite guards
px under `app/` outside `app/theme/`; spacing goes through `theme.spacing`, mark widths through
`strokes`, desk rails through `deskRails` (design-system §5). It guards three forms:

- a quoted bare px string (`'12px'`) fails, allowlisting only files whose `'1px'` box cannot be a
  number (a bare `1` in `sx` is 100 %);
- a quoted compound value opening on px (`'1px solid'`, `'248px minmax(0, 1fr) 360px'`) fails — a
  border is `border: 1`, a track list comes from a token;
- a template `${…}px` passes over a `tokens.ts` scale member (`${radii.sm}px`) or a runtime
  measurement rounded with `.toFixed(2)` (device px by construction), and is otherwise
  **ratcheted** with numeric `sx` geometry (`width: 96`, `minHeight: { xs: 120 }`).

The ratchet is `RAW_PX_DEBT`: each file's count is frozen, may hold or shrink but never grow, and a
twin test fails on an entry the file has dropped below — so the ledger prunes itself as each surface
migrates onto tokens. Theme-multiplied keys (`gap`, `p`, `m`, `borderRadius`), fractions (`<= 1`)
and decimal reference-frame measurements fed through `refVh` are not raw px and are not counted,
except in an overlay body (`pages/Stream/*Overlay.tsx`): there theme spacing (`spacing={3}`, `pt: 6`)
fails outright, because on-air gaps scale with the capture frame (design-system §7).

---

## 6. Formatting components — the "proper formatting" half

> **Pure formatting logic lives in a single pure module and is rendered by exactly one
> presentational component per concept. A call site never re-derives a format.**

| Component     | Wraps (formatter)                                                                                      | Renders                                                                                                                      |
| ------------- | ------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------- |
| `Numeral`     | —                                                                                                      | any number with `fonts.numerals` + `tabular-nums` (fixed-width digits — the non-negotiable rule in design-system §4).        |
| `ElapsedTime` | `formatMs` (+ `DNF_LABEL`) / `formatClock`, `app/util/time.ts`                                         | a race time / countdown, DNF-aware, one format.                                                                              |
| `AthleteName` | `splitName` / `fullName`, `app/types.ts` (ADR 0016) — **not** `app/util`                               | bold-first / light-last caps; `sizing="fixed" \| "cqh"`.                                                                     |
| `FlagRow`     | `toAlpha2`, `components/CountryFlag.tsx` (map in `components/iocAlpha2.ts`) — **not** under `app/util` | one/two nations, over `CountryFlag`.                                                                                         |
| `RankBadge`   | `rankLabels`, `app/util/rankLabels.ts`                                                                 | rank with tie (`=`) handling.                                                                                                |
| `ResultText`  | `resultLabel` / `freestyleResultLabel`, `app/util/resultLabel.ts`                                      | the "time or DNF or score" string. Not built: call sites consume `resultLabel` directly until the rule of three (§8) is met. |

> **Formatter homes.** The rule says "a single pure module", not literally `app/util`. `formatMs`,
> `resultLabel` and `rankLabels` are in `app/util`; `splitName` lives in `app/types.ts` and
> `toAlpha2` in `components/CountryFlag.tsx`. Both are shared, just not co-located; homing them
> under `app/util` is optional cleanup, not a blocker.

The fixed-width-digit rule shows why _tokens aren't enough_: the `.tnum`/`.numerals` classes in
`tokens.css` state the intent but enforce nothing. `Numeral` is the one place a number gets the
numeral face + `tabular-nums`; no lint enforces its use.

---

## 7. Current state of this codebase (the duplication map)

**Labels and formatters:**

- Round labels — `app/util/rounds.ts` (`roundLabel`, `displayRoundName`).
- Gender labels — `app/util/gender.ts` (`genderLabel`).
- Time format — `app/util/time.ts` (`formatMs`, `formatClock`, `DNF_SENTINEL`, `DNF_LABEL`).
- Result strings — `app/util/resultLabel.ts`.
- Rank labels — `app/util/rankLabels.ts` (tie-`=` logic).
- Name split — `splitName`/`fullName` in `app/types.ts` (ADR 0016).
- Country-code normalize — `toAlpha2` in `components/CountryFlag.tsx` (map in
  `components/iocAlpha2.ts`).

**Shared components:**

- `components/Numeral.tsx`, `components/ElapsedTime.tsx` (used by `Stopwatch`, `Countdown`,
  `PauseClock`), `components/RankBadge.tsx` — leaves.
- `pages/Stream/AthleteName.tsx` (`sizing="fixed" | "cqh"`), `pages/Stream/FlagBlock.tsx`
  (`FlagRow`, over `components/CountryFlag.tsx`) — leaves.
- `pages/Stream/Plate.tsx` — container (fill / stroke / winner ring; accepts `sx`).
- `components/CornerBadge.tsx` — the shared chrome of `ConnectingBadge` / `ConnectionLostBadge` /
  `AudioMutedBadge`.

**Shared tokens and helpers:**

- The broadcast "protection halo" — `overlayTextShadow` in `tokens.ts`, with an SVG-`filter`
  analogue for vector marks (design-system §7).
- Overlay scaling — `refVw`/`refVh` in `app/util/overlayScale.ts`; every overlay sizes off it.
- Token parity — `web/test/app/theme/tokens.parity.test.ts`; token access and raw values — §5.

**Not yet consumed:** the `context` prop vocabulary (§10 Q2) has no component reading it.

---

## 8. When to promote a pattern to a shared component (and when NOT to)

The hardest judgment in this layer is _timing_: **premature abstraction is worse than duplication**
(Sandi Metz's "wrong abstraction", Dan Abramov's "The Wet Codebase"; Gall's Law — add layers only
when a concrete need appears).

**Promotion rule** (pattern → shared component):

1. **Rule of three.** The concept is rendered the same way in **≥3 places**, or **≥2 places across
   different surfaces** (e.g. admin + overlay). Two copies in one file is not yet a component.
2. **The variation is skin-deep.** The instances differ only in token-selected dimensions (size,
   shadow policy, chroma vs solid bg) — not in structure or behavior. If they diverge structurally,
   they're different concepts; don't force one component.
3. **A wrong render is a visible bug.** Concepts the broadcast sees (names, times, plates, ranks)
   earn a component earlier than internal admin chrome, because inconsistency there is _on air_.
4. **Formatting first, chrome second.** Extract the pure formatter (`app/util`) before the
   presentational wrapper; the util is always worth it, the wrapper only past the rule of three.

**Recipes stay recipes** until they meet the bar. `VsOverlay` composing `Competitor` + `ElapsedTime`
is a recipe — it does _not_ become a reusable component just because it exists. Only when a second
surface needs the same composition does it graduate.

**Signs of over-abstraction** (stop): a component grows a `variant` enum with >4 members that share
little style; props appear that only one call site sets; render-props thread in structure. That's
the prop-explosion failure mode — split into compound parts instead.

---

## 9. Recommended architecture for Slackline Timer (synthesis)

1. **The token substrate stays as-is.** `tokens.ts` + `tokens.css` + parity test; no
   `CssVarsProvider`.
2. **ESLint enforces two clear-cut rules** (§5, §10 Q1/Q6): the hex-literal ban and the
   token-access rule in `.tsx`. A targeted "use the component" rule only where a single canonical
   component exists to point at; no broad/noisy rules.
3. **Leaf formatting micro-templates** (§6) are **configuration**-style (locked down), token-only,
   **no `sx` escape hatch**, each a thin wrapper over an existing formatter.
4. **Container primitives** (§4, hybrid) — a polymorphic `Box`/`Text` (MUI's `component` prop, tiny
   polymorphic surface), `<Plate>`, `<CornerBadge>`, `app/util/overlayScale.ts` — are
   **composition/slot**-style, flex across surfaces via a `context` prop, and use MUI theme
   **`variants`** for light skinning only; heavier differences stay in the wrapper (the theme isn't
   tree-shakable).
5. **Recipes stay recipes.** `VsOverlay`, `RankingsOverlay`, admin tables compose the above; they
   graduate to shared components only on the rule of three (§8).
6. **The Stately/Aria/Spectrum seam** (§4): pure logic in `app/util` + hooks, rendering per
   surface. Formatting never leaks back into components.

Net effect: the same "render an X" decision is made once; admin, control, and broadcast all pull the
same leaf; the overlay-specific dimensions (scale, chroma, shadow) are variant props, not copied
code; and a raw hex or an ad-hoc time format is a lint/test failure instead of a review catch.

---

## 10. Resolved decisions

Binding record: [`decisions.md`](../decisions.md) **ADR 0034**. The reasoning behind each:

1. **Token-access convention → enforced by a lint rule.** "Theme/`colors` inside React,
   `var(--tl-*)` only in non-React CSS/SVG/canvas" (§5) is a `no-restricted-syntax` on `var(--tl-`
   in `.tsx`, alongside the hex ban.
2. **`context` prop vocabulary → `"admin" | "control" | "broadcast"`.** No finer split. An
   `overlay-solid`/`overlay-chroma` distinction would only toggle the shadow/stroke "protection
   halo" for chroma legibility, and that is knowable at runtime from `?bg=` via `overlayBg.ts`
   (`isChromaBackground()`), so a `broadcast` component reads it there instead of forking the enum.
3. **No `sx` on templated concepts → forbidden on leaves, allowed on containers.** Leaf
   micro-templates (`Numeral`, `ElapsedTime`, `AthleteName`, `RankBadge`, `FlagRow`, `ResultText`)
   accept no `sx`/`style`/`className` — Braid-strict, so gaps surface as new variants instead of
   local overrides. Container primitives (`Plate`, `Box`, overlay shells) accept `sx`, because they
   exist to be composed.
4. **`refVw`/`refVh` scaling → the vw/vh helper.** OBS captures the overlays at HD (1920×1080), the
   reference frame the vw/vh math is keyed to, so every overlay sizes off `app/util/overlayScale.ts`
   and none uses fixed `rem`.
5. **Component gallery → no.** No Storybook/Ladle; `doc/dev/design-system/index.html` stays the
   token reference, extended to show a component only if that's a trivial addition. A separate
   gallery's standing maintenance isn't justified.
6. **Enforcement scope → clear-cut rules only.** The **hex-literal ban** and the **token-access
   rule** (Q1). A targeted "use the component" rule **only where there is one canonical component to
   point at** (e.g. inline numeral `fontFamily` → `<Numeral>`) and it lints cleanly. No broad rules
   that fire on false positives (all inline `textShadow`, heuristic time-format detection).
7. **`AthleteName` sizing → one component, `sizing` prop.** The copies share an identical
   first/last split rule and differ only in unit (`cqh` vs fixed): one component with
   `sizing="fixed" | "cqh"`, not a sibling component.

---

## References

- **MUI — Theme components** (`defaultProps`/`styleOverrides`/`variants`, slots, tree-shaking note)
  — https://mui.com/material-ui/customization/theme-components/
- **MUI — CSS theme variables usage** (`CssVarsProvider`, `theme.vars`, plain-CSS `var()`)
  — https://v5.mui.com/material-ui/experimental-api/css-theme-variables/usage/
- **MUI — RFC #27651** (CSS vars: devtools legibility, SSR-flash, per-system prefix)
  — https://github.com/mui/material-ui/issues/27651
- **Atlassian — `ensure-design-token-usage` ESLint rule**
  — https://atlassian.design/components/eslint-plugin-design-system/ensure-design-token-usage/
- **MetaMask — `color-no-hex` ESLint rule**
  — https://github.com/MetaMask/eslint-plugin-design-tokens/blob/main/docs/rules/color-no-hex.md
- **Braid (SEEK) — development workflow** (build-from-props, no `className`/`style`, `Box` escape)
  — https://seek-oss.github.io/braid-design-system/guides/development-workflow/
- **Adobe — Introducing React Spectrum** (Stately/Aria/Spectrum layering, hooks API)
  — https://react-spectrum.adobe.com/blog/introducing-react-spectrum.html
- **React Aria Components** (zero default styling)
  — https://react-spectrum.adobe.com/react-aria/react-aria-components.html
- Composition vs configuration, prop explosion, slots, the Polaris↔MUI flexibility spectrum,
  compound components, atomic-design critiques (D'Amato), Brad Frost's core/recipe/smart,
  polymorphic-`as` / Radix `asChild` pitfalls, premature abstraction (Metz, Abramov) — secondary
  sources behind §2/§3/§8.
