---
name: web-typography
description: "Author the typography layer of a stylesheet from scratch (reset, fluid type scale, leading, measure, OpenType, font loading) for projects using no CSS framework."
---

# Web typography

Produces the typography layer of a hand-written stylesheet: tokens, reset, element
styles, font loading. Target is **systematic and optically correct**, not pixel-identical
to a mockup — web text has no fixed pixel grid (user base size, zoom, fallback font,
DPR and viewport all move), and chasing pixel identity is what produces `px` sizes,
fixed heights and `vw` text, which break at zoom.

Policy: **evergreen-first, degrade readably.** Emit modern CSS unguarded when its
absence only makes text plainer. Only gate a feature when its absence would look
*broken* rather than plain — in practice that is just `text-box-trim`, because trimmed
and untrimmed boxes need different padding.

## 1. Establish inputs first

Six answers change the output. Ask only what you can't infer; otherwise state the
assumption in a comment and move on.

| Input | Why it changes the CSS |
|---|---|
| **Typeface + its x-height** | Large x-height (Inter, Roboto) needs more leading at the same size than small (Garamond). Every leading constant below assumes an aspect value of ~0.5. |
| **Content type** — editorial / marketing / app UI / data-dense | Sets leading, measure, whether the scale's top steps exist at all, and whether tabular figures are the default. |
| **Locale(s)** | Drives `lang`, hyphenation, quote glyphs, French spacing. |
| **Dark mode?** | Needs a grade/weight compensation pass. |
| **Self-hosted or system fonts?** | Decides whether §4 applies. |
| **Does it print?** | Only then do `widows`/`orphans` do anything. |

## 2. Emit the baseline

This is the payload. Adapt values; keep the structure and the comments that explain
the non-obvious choices.

```css
/* ── Tokens ───────────────────────────────────────────────── */
:root {
  /* Fully fluid scale, 320px→1440px, ratio 1.2 → 1.333.
     Rendered:      320px          1440px
       body          17px    →      20px
       h4            20px    →      27px
       h3            24px    →      36px
       h2            29px    →      47px
       h1            35px    →      63px
       hero          42px    →      84px
     Interpolating the RATIO, not just the sizes, is what makes
     headings compress harder than body on small screens: body grows
     18% across the range, h1 79%, hero 99%. Headings converge toward
     body size on a phone instead of shouting over it.

     Cost, stated once so nobody rediscovers it in an audit: a vw term
     does not grow under browser zoom (the CSS viewport shrinks by the
     same factor the pixels grow), so only the rem part doubles.
     Measured growth at 200% zoom on a 1440px window: body 1.81x,
     hero 1.36x, against the 2.00x WCAG 1.4.4 asks for. This is a
     deliberate trade for viewport-responsive type, and it cannot be
     engineered away — §3 has the proof, and the fixed variant if
     1.4.4 is ever contractual (a two-line change). */
  --step--1: clamp(0.885rem, 0.871rem + 0.08vw, 0.938rem);
  --step-0:  clamp(1.063rem, 1.009rem + 0.27vw, 1.25rem);
  --step-1:  clamp(1.275rem, 1.163rem + 0.56vw, 1.666rem);
  --step-2:  clamp(1.53rem,  1.333rem + 0.99vw, 2.221rem);
  --step-3:  clamp(1.836rem, 1.515rem + 1.61vw, 2.961rem);
  --step-4:  clamp(2.203rem, 1.705rem + 2.49vw, 3.947rem);
  --step-5:  clamp(2.644rem, 1.896rem + 3.74vw, 5.261rem);

  /* UI sizes are hand-picked, NOT scale steps. A 1.333 scale from
     16px jumps 12 → 16 and can't produce the 13/14px dense UI needs. */
  --ui-sm: 0.8125rem;  /* 13px */
  --ui-md: 0.875rem;   /* 14px */

  /* Leading, unitless: each descendant recomputes the ratio against
     its own font-size. A px/em line-height computes once on the
     parent and inherits as a fixed length, so <small> inside <h1>
     gets the h1's leading. */
  --leading-body:  1.6;   /* raise toward 1.7 as measure lengthens */
  --leading-tight: 1.3;
  --leading-flush: 1.1;   /* display sizes only */

  /* Tracking in em so it scales with size. */
  --tracking-caps:    0.08em;   /* all-caps needs 0.05–0.1em; 0.01em is invisible */
  --tracking-display: -0.02em;  /* only above ~2.5rem */

  /* 1ch is the width of "0", wider than the average glyph, so
     65ch renders as ~75–90 characters. ~58ch ≈ the 65 you want. */
  --measure: 58ch;

  /* Spacing in line units keeps vertical rhythm tied to the text. */
  --space-para: 1lh;
  --space-block: 1.5rlh;

  /* Never bare system-ui: it resolves to a broken face on some
     Chinese Windows and Linux configurations. */
  --font-body: system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif;
  --font-mono: ui-monospace, 'SF Mono', Menlo, Consolas, monospace;
}

/* ── Reset (typography-relevant parts) ────────────────────── */
*, *::before, *::after { box-sizing: border-box; }

html {
  /* Stops iOS inflating text when a phone rotates to landscape. */
  -webkit-text-size-adjust: 100%;
  /* Never set a px font-size here: it overrides the user's
     browser font-size preference. */
}

body {
  margin: 0;
  font-family: var(--font-body);
  font-size: var(--step-0);
  line-height: var(--leading-body);
  /* Optional, macOS-only, and a WEIGHT DECISION, not a fix: it
     swaps subpixel AA for grayscale AA, rendering text lighter and
     lowering contrast. Justified because macOS Mojave (2018) turned
     subpixel AA off system-wide and browsers are the last holdout.
     Drop it if body text is small and dark-on-light. */
  -webkit-font-smoothing: antialiased;
}

/* Form controls do not inherit font. Without this the type system
   stops at every input and the page falls back to 13px system UI. */
input, button, select, textarea { font: inherit; }
/* Anything under 16px makes iOS Safari zoom the page on focus, so
   form fields keep the full reading size even in dense UI. */
input, select, textarea { font-size: 1rem; }

h1, h2, h3, h4, p, figure, blockquote, ul, ol, dl { margin: 0; }
h1, h2, h3, h4 { font-weight: var(--weight-heading, 650); }

/* ── Flow ─────────────────────────────────────────────────── */
/* Space between siblings, not on every element: no margin
   collapsing to reason about, no stray space at container edges. */
.flow > * + * { margin-block-start: var(--space-para); }
.flow > * + :is(h2, h3) { margin-block-start: var(--space-block); }

/* ── Elements ─────────────────────────────────────────────── */
p, li, dd, blockquote { max-inline-size: var(--measure); }

p {
  /* Slower wrapper that minimises runts (a lone word on the last
     line). No line limit, unlike balance. Absent in Firefox as of
     2026 — degrades to normal wrapping, nothing breaks. */
  text-wrap: pretty;
}

h1, h2, h3, h4, figcaption, .lede {
  /* Evens line lengths. Chromium applies it up to 6 lines, Firefox
     up to 10 — a headings tool, not a body tool. */
  text-wrap: balance;
}
h1, h2, h3, h4 {
  line-height: var(--leading-tight);
  max-inline-size: 30ch;   /* headings want a shorter measure than prose */
}

h1 { font-size: var(--step-4); line-height: var(--leading-flush);
     letter-spacing: var(--tracking-display); }
h2 { font-size: var(--step-3); letter-spacing: -0.01em; }
h3 { font-size: var(--step-2); }
h4 { font-size: var(--step-1); }
small, .caption { font-size: var(--step--1); }

/* Uppercase labels: track out, and kill ligatures — an "fi"
   ligature inside faked caps is a visible defect. */
.label, .eyebrow {
  text-transform: uppercase;
  letter-spacing: var(--tracking-caps);
  font-variant-ligatures: none;
  /* letter-spacing is also added AFTER the last character, which
     offsets centred/right-aligned text by that amount. */
  margin-inline-end: calc(-1 * var(--tracking-caps));
}

/* Numbers that change in place or stack in columns must not
   reflow: tabular figures give every digit the same advance. */
table, .tabular, time, .price, output, [data-countdown] {
  font-variant-numeric: tabular-nums;
}
/* Body prose reads better with oldstyle figures IF the font has
   them; silently ignored if not. */
.prose { font-variant-numeric: oldstyle-nums proportional-nums; }

code, kbd, pre, samp {
  font-family: var(--font-mono);
  /* Ligatures in code turn != into a glyph that no longer matches
     what is on the keyboard, and break column alignment. */
  font-variant-ligatures: none;
  font-size: 0.9375em;  /* em: monospace x-height usually runs large */
}
pre { overflow-x: auto; max-inline-size: 100%; }

/* Long URLs and IDs. Not word-break: break-all, which also
   breaks ordinary words mid-syllable. */
a, .breakable { overflow-wrap: break-word; }

/* Optical alignment: pull the opening quote out of the text edge so
   the left edge stays hard. hanging-punctuation is Safari-only (not
   Chrome, not Firefox), so the negative indent is the mechanism and
   the property is a bonus. The indent is a magic number tied to this
   typeface and must be re-measured if the font changes. */
blockquote {
  text-indent: -0.42em;
  hanging-punctuation: first last;
}

/* Half-leading — the space every line box carries above and below
   the glyphs — is why a button's label is never optically centred
   and a heading's cap never lines up with an adjacent image.
   Gated because trimmed and untrimmed boxes need different padding. */
@supports (text-box: trim-both cap alphabetic) {
  h1, h2, h3, h4 { text-box: trim-both cap alphabetic; }
  .btn { text-box: trim-both cap alphabetic; padding-block: 0.75em; }
}
@supports not (text-box: trim-both cap alphabetic) {
  .btn { padding-block: 0.5em; }
}
```

## 3. Tune the constants to the project

The constants in §2 are defaults for a sans-serif with an x-height aspect of
~0.5, editorial-ish content, 320–1440px. Adjust them as conditions, not constants.

### Leading

Three variables, not one. Most advice only names the first.

1. **Size.** Leading shrinks as size grows — a 4rem headline at 1.5 looks disconnected.
2. **Measure.** Longer lines need *more* leading so the eye can find the start of the
   next line. 1.5 at a 45ch measure is loose; 1.5 at 85ch is too tight. If you widen
   the measure, raise the leading with it.
3. **x-height.** A large-x-height face (Inter, Roboto, Söhne) needs more leading at the
   same size than a small-x-height face (Garamond, Minion). A number like "1.5" is only
   meaningful relative to a font's aspect value.

At display sizes prefer **`line-height: calc(1em + 0.5rem)`** over a ratio: leading
that grows absolutely rather than proportionally, so a 4rem headline gets 0.5rem of
extra air rather than 2.4rem of it.

`lh` and `rlh` units (Chrome/Edge 109+, Firefox 120+, Safari 16.4+) let spacing snap to
the line box — `margin-block-end: 1lh` is one line of space, whatever the size.

### Reading size and the zoom trade

The default scale is fully fluid: body 17px → 20px, hero 42px → 84px across
320px → 1440px. Because the *ratio* interpolates (1.2 → 1.333) rather than only the
sizes, headings compress harder than body on small screens — body grows 18% across the
range, h1 79%, hero 99% — so a headline converges toward body size on a phone instead
of swallowing the viewport.

### The constraint you cannot engineer around

Let `s(W)` be body size at viewport width `W`. Browser zoom at 200% doubles the rem
term and halves the CSS viewport, so apparent size becomes `2·s(W/2)`. For text to
reach the 200% that WCAG 1.4.4 asks for you need `2·s(W/2) ≥ 2·s(W)`, that is:

> **`s(W/2) ≥ s(W)`** — body size must be *non-increasing* as the viewport widens.

So any scheme where body text gets larger on wider screens falls short of 2× at 200%
zoom. This is true of `clamp()`, media queries and container queries alike — it is a
property of what zoom does, not of the technique. **Viewport-responsive body text and
strict 1.4.4 are mutually exclusive.** Pick knowingly; don't go looking for a clever
implementation that has both, because there isn't one.

Measured for the default scale at a 1440px window: body **1.81×**, h1 1.43×, hero
1.36×. The shortfall on body is ~10%. For comparison, a pure `vw` font-size scores
1.00× — that one is a genuine failure (F94) rather than a trade, which is why it stays
on the forbidden list.

### Choosing

| Variant | 375px | 768px | 1440px | Growth at 200% zoom |
|---|---|---|---|---|
| **Fluid** (default) | 17px | 18px | 20px | 1.81× |
| **Fixed** `--step-0: 1.25rem` + fixed steps | 20px | 20px | 20px | **2.00×** |
| **Wider fluid** 16→22px | 16px | 18px | 22px | ~1.72× |
| **Pure `vw`** | — | — | — | 1.00× — never |

To switch to fixed, replace `--step-0` with a plain `1.25rem` and regenerate the upper
steps from a single ratio (formula under *Regenerating the scale*). Worth doing when 1.4.4 is written into a
client contract — in the EU the European Accessibility Act has applied to private-sector
digital services since June 2025, so this can be a procurement question rather than a
taste one.

**Avoid a breakpoint jump** as a middle path. It carries the same shortfall in a worse
form: media queries in `em` are relative to the *initial* font size, so under zoom the
CSS viewport shrinks, the query stops matching, and body text steps *down* at exactly
the moment the reader asked for it to get bigger. A clamp at least degrades smoothly.

### Viewport bounds

The default tops out at 1440px, so a 2560px display renders the same sizes as a 1440px
one. That is usually right — line length, not screen width, governs reading — but raise
`Vmax` if the design genuinely targets large displays. Do not lower `Vmin` below ~320px;
nothing ships narrower, and it flattens the curve across the range that matters.

### Tracking

- **Negative** only above ~2.5rem. Below that it costs legibility for no optical gain.
- **Never** track out lowercase running text. Positive tracking destroys word shape,
  which is what fluent readers actually recognise, and measurably slows reading.
- **All-caps** wants +0.05 to +0.1em. The commonly cited 0.01em is imperceptible.
- Always `em`, never `px`, so tracking scales with the size it's attached to.
- CSS adds letter-spacing **after the last character too**. In centred or right-aligned
  text this offsets the whole block by that amount; cancel it with a negative
  `margin-inline-end` equal to the tracking.
- Letter-spacing disables ligatures in some engines. Usually what you want in tracked
  caps; worth knowing when it surprises you elsewhere.

### Measure

`1ch` is the advance width of the "0" glyph, which in most proportional faces is wider
than the average character. `max-width: 65ch` therefore renders as roughly 75–90 actual
characters — past the comfortable range, not at the top of it. `~58ch` is the practical
stand-in for a 65-character measure; measure it per typeface rather than trusting the
unit.

Check the measure at 200% zoom and inside narrow sidebars, not only at the design width.

### Regenerating the scale

For other ratios or viewport bounds. Sizes in rem; viewport bounds `Vmin`/`Vmax` also
in rem (px ÷ 16, so 320px → 20, 1440px → 90):

```
slope = (max − min) / (Vmax − Vmin)
clamp( min·rem,  (min − slope·Vmin)·rem + (slope·100)·vw,  max·rem )
```

Verify both ends land exactly on `min` and `max` before shipping — substitute the
viewport bounds back in and check. This arithmetic is easy to get silently wrong, and
a scale that misses its endpoints looks like a font problem, not a maths problem.

Use two ratios, a smaller one at the minimum viewport and a larger one at the maximum
(the default uses 1.2 → 1.333). A single ratio tuned for desktop is oversized at 375px.

The default uses base 1.0625rem → 1.25rem with ratios 1.2 → 1.333 over 20 → 90rem.
Generate every step from the same two ratios so the relationships hold at both ends.

### Scale vs. spacing grid

`1.836rem` and `2.203rem` don't land on an 8pt grid. Decide explicitly rather than
discovering the mismatch later: either round the scale to grid-friendly values and
accept the ratio drift, or drive spacing off `lh`/`rlh` and stop pretending there's a
pixel grid.

True baseline grids are impractical on the web — margin collapsing, variable-height
media and fallback fonts all break them. The modern substitute is a spacing scale in
line units plus `text-box-trim` for optical alignment. Say that rather than chasing a
grid you can't hold.

### Justification and hyphenation

- `text-align: justify` **requires** `hyphens: auto`, or the browser opens rivers of
  white space between words.
- `hyphens: auto` does nothing without a correct `lang` attribute on the element or an
  ancestor. This is the single most common reason hyphenation "doesn't work".
- `hyphenate-limit-chars: 8 3 3` prevents two-letter fragments. Not in Firefox as of
  2026; degrades to the default limits, nothing breaks.
- Skip justification entirely if dyslexic readers are in scope — the irregular word
  spacing is a known problem independent of hyphenation.

### Dark mode

Light text on a dark background optically gains weight and tightens.

1. **Grade axis first.** If the variable font has `GRAD`, use it:
   `font-variation-settings: 'GRAD' -50`. It changes stroke weight while keeping
   advance widths identical, so nothing reflows. This is the purpose-built tool.
2. Otherwise drop one weight step (500 → 400, or 400 → 350 on a variable font).
3. Add ~`+0.005em` tracking to counter the optical tightening.

`font-optical-sizing` is **not** the tool here — `opsz` responds to font *size*, not
colour scheme.

Never pure white on pure black: it halates, badly for readers with astigmatism. Pull
both ends in (`#EDEDED` on `#121212` or similar).

In light mode, the fatigue people attribute to "harsh black text" mostly comes from
background luminance. Darken the background toward `#FAFAF8` and keep the text near
black, rather than greying the text away from its contrast ratio.

## 4. Font loading

Only relevant when the project self-hosts fonts. System-font projects can skip this.

### The @font-face block

```css
@font-face {
  font-family: 'Body';
  src: url('/fonts/body.woff2') format('woff2-variations');
  font-weight: 100 900;        /* variable: one file, whole axis */
  font-display: swap;
  unicode-range: U+0000-00FF, U+0131, U+2000-206F, U+2122, U+20AC;
}

/* Metric-matched fallback: makes the system font occupy the same
   space as the webfont, so the swap causes no layout shift. */
@font-face {
  font-family: 'Body Fallback';
  src: local('Arial');
  size-adjust: 107%;
  ascent-override: 90%;
  descent-override: 22%;
  line-gap-override: 0%;
}

:root {
  --font-body: 'Body', 'Body Fallback', sans-serif;
  font-size-adjust: ex-height 0.52;
}
```

### Metric-matched fallbacks and CLS

When the page loads, the fallback renders before the webfont arrives; if the two fonts
occupy different space, the layout jumps when the swap happens. `size-adjust` scales
glyphs proportionally, and the `*-override` descriptors correct ascent, descent and
line gap so the fallback's line boxes match the webfont's exactly.

**Generate the percentages — do not guess them.** Tools that compute them from the font
files: **Fontaine**, **Capsize**, `next/font` (automatic since Next 13),
`@nuxtjs/fontaine`.

Note that a font's metrics come in several flavours (`hheaAscent`, `typoAscent`,
`winAscent`); this is part of why hand-derived values usually don't match.

### font-size-adjust

The cheaper, standards-track answer to the same problem, and it applies to *every* font
used, not just fallbacks. `font-size-adjust: ex-height 0.52` scales whatever font
actually renders so its x-height is 0.52 of the font size — so a fallback with a
different aspect value stays the same apparent size.

Baseline Newly Available since July 2024 (Chrome 127, Firefox 118, Safari 17).

**Gotcha:** it does not affect the used value of `line-height`. A low-aspect fallback
scaled up can push ascenders and descenders outside the line box and overlap lines when
`line-height: 1`. Leave headroom.

Use it alongside metric overrides, not instead of them: `font-size-adjust` fixes
apparent size, the overrides fix line-box height.

### font-display

A decision, not a default:

- **`swap`** — fallback shows immediately, swaps when the font loads. Text is always
  visible; accepts a visible FOUT. The right default for body copy.
- **`optional`** — tiny block period, and if the font isn't ready it is not used for
  this page view at all. Zero CLS; the reader may not see the font on first visit. Use
  when layout stability matters more than the typeface.
- **`fallback`** — middle ground: short block, short swap window.
- **`block`** — invisible text while loading. Don't.

### Preloading

Preload only the one or two files needed above the fold — preloading everything just
moves the contention.

```html
<link rel="preload" as="font" type="font/woff2" href="/fonts/body.woff2" crossorigin>
```

**`crossorigin` is mandatory.** Fonts are fetched in CORS mode; without the attribute
the preloaded file doesn't match the later request, is discarded, and the font is
downloaded twice. This is the single most common preload bug.

### Self-hosting, WOFF2, subsetting

- **WOFF2 only.** Every browser that matters supports it; shipping WOFF or TTF
  alongside just adds bytes to the CSS.
- **Self-host.** German data protection authorities have ruled that loading Google
  Fonts from Google's CDN transmits visitor IP addresses without consent under GDPR.
  For EU projects this is a compliance question, not only a performance one.
- **Subset.** `pyftsubset` (fonttools) or **glyphhanger** to strip unused glyphs; a
  Latin subset of a large font is often a fifth of the original. Split by
  `unicode-range` so non-Latin scripts download only when used. Variable fonts can be
  axis-subsetted too — drop an axis you never vary.

### Variable vs. static

Variable wins past roughly three weights and loses below it — a single variable file
carries the whole axis but has a larger floor than one static weight. Count the weights
and italics you actually use before deciding.

With a variable font you can set weights off the named stops (`font-weight: 540`) to
tune for a specific background or size context.

### font-synthesis

Browsers silently fake bold, italic and small caps when the matching file is missing,
producing mechanically emboldened or skewed letterforms that look subtly wrong and that
nobody on the team can name.

Set `font-synthesis: none` while building. A missing file then shows up immediately as
regular-where-bold-should-be instead of hiding behind a fake. Ship it only if you load
every weight and style you use — otherwise the faked version, ugly as it is, may be
better for readers than no distinction at all.

`font-synthesis-small-caps: none` is worth shipping regardless whenever you use
`font-variant-caps: small-caps`, since synthesised small caps are exactly the defect
that property is meant to avoid.

### Typeface selection criteria

Choosing the font constrains everything downstream, so check before committing:

- **x-height / aspect value** — drives leading and the `font-size-adjust` number.
- **Glyph disambiguation** — `I l 1 |`, `rn` vs `m`, `0` vs `O`. Critical for UI, code,
  IDs, reference numbers.
- **True italic vs. oblique** — many sans families ship only a slanted roman.
- **Feature tables actually present** — tabular figures, oldstyle figures, small caps
  and stylistic sets all silently do nothing if the font lacks them. Verify before
  designing around them.
- **Script and language coverage** for every locale in scope.

## 5. Micro-typography

The glyphs and features themselves. Most of this is authored into the content, not set
in CSS — no property will insert a proper dash for you.

### Characters

| Use | Not | Where |
|---|---|---|
| `“ ” ‘ ’` curly quotes | `" '` prime marks | All prose. Straight quotes are typewriter artefacts. |
| `—` em dash | `--` | Parenthetical breaks. |
| `–` en dash | `-` | Ranges: `1998–2004`, `Paris–Lyon`. |
| `…` ellipsis | `...` | Spacing differs from three periods. |
| `−` minus (U+2212) | `-` hyphen | Numeric contexts; the hyphen is too short and sits too low. |
| `′ ″` prime | `' "` | Feet/inches, minutes/seconds. |
| `×` multiplication | `x` | `1920 × 1080`. |

Non-breaking space (U+00A0) between a number and its unit (`10 kg`, `25 %`), after
`p.`, `fig.`, `n°`, and before a short trailing word you don't want stranded.

Use `<abbr>` for abbreviations and real superscript glyphs or `<sup>` rather than faked
raised text.

### French spacing

French typography requires a **narrow no-break space (U+202F)**:

- Before `;` `:` `!` `?`
- Inside guillemets: `« texte »`

Browsers do not insert these. Their absence is immediately visible to French readers,
and a regular space instead of a narrow one is nearly as visible.

Because this is content, not CSS, it's more reliable as a build-time transform over
source text than as an instruction to authors. Careful not to apply it inside code
blocks, URLs or `lang`-tagged non-French runs.

### OpenType: the two APIs and when each breaks

Prefer **`font-variant-*`** for everything it covers. Drop to `font-feature-settings`
only for stylistic sets (`ss01`) and character variants (`cv01`) that have no
high-level equivalent.

`font-feature-settings` has two traps:

1. **All-or-nothing.** Setting it on a child element *replaces* the parent's entire
   feature list rather than merging with it. A component that sets `ss01` silently
   drops the tabular figures it inherited.
2. **It overrides `font-variant-*`.** It resolves at a lower level in the OpenType
   cascade, so a stray `font-feature-settings` anywhere above will quietly win.

When you must use it, set the full list in one place.

### Figures

- **`tabular-nums`** — every digit the same advance width. Required for anything that
  stacks in columns or changes in place: tables, dashboards, timers, prices, diffs.
  Without it the layout jitters on every update.
- **`oldstyle-nums`** — digits with ascenders and descenders, sized to the lowercase.
  Better in running prose, where lining figures read as shouting. Display-only in the
  sense that a font without the table ignores it silently.
- **`proportional-nums`** — the counterpart to tabular; explicit when you're overriding
  an inherited tabular setting.
- **`slashed-zero`** — worth turning on in code, IDs and reference numbers.

### Small caps

`font-variant-caps: small-caps` **synthesises** small caps by scaling capitals when the
font has no `smcp` table — producing exactly the thin, wrong-weight letters that using
real small caps was supposed to avoid. The failure is silent.

Pair it with `font-synthesis-small-caps: none` so a missing table shows up as full caps
rather than as a subtly bad fake.

`text-transform: uppercase` plus a smaller `font-size` is never small caps; it's the
same defect with extra steps.

### Ligatures

Common ligatures (`liga`, `clig`) are **on by default** in every browser for text.
Declaring `font-variant-ligatures: common-ligatures` is a no-op. The useful instructions
are the negative ones:

- **Code** — `font-variant-ligatures: none`. Coding ligatures turn `!=` into a glyph
  that no longer matches the keystrokes and break column alignment in monospace.
- **Tracked-out text** — ligatures fight letter-spacing.
- **`text-transform: uppercase` runs** — an `fi` ligature inside faked caps is a
  visible defect.

Discretionary ligatures (`dlig`) are genuinely off by default and genuinely
display-only — fine in a wordmark or a large heading, wrong in body copy.

### Line breaking and i18n

- **`hyphens: auto` needs `lang`.** No `lang` attribute, no hyphenation dictionary, no
  hyphenation. Set `lang` on `<html>` and on any element whose language differs.
- **`hyphenate-limit-chars: 8 3 3`** — minimum word length, then minimum characters
  before and after the break. Stops two-letter fragments. Not in Firefox as of 2026;
  degrades to defaults.
- **`overflow-wrap: break-word`** for long URLs and identifiers. Not
  `word-break: break-all`, which breaks ordinary words mid-syllable throughout.
- **CJK** — `line-break: strict` for Japanese punctuation rules;
  `word-break: auto-phrase` (Chromium only) breaks Japanese at phrase boundaries rather
  than arbitrary characters, which is a large readability gain.
- **Per-script fallback** — route scripts to different faces with `unicode-range` on
  separate `@font-face` blocks rather than relying on the browser's default fallback.

### Widows, orphans, runts

The terminology is routinely muddled, and the confusion produces no-op CSS:

- **Widow** — the last line of a paragraph stranded at the top of the next page/column.
- **Orphan** — the first line stranded at the bottom.
- **Runt** — a single word alone on the final line of a paragraph. This is the one
  people usually mean, and colloquially miscall a widow.

The CSS `widows` and `orphans` properties only apply in **fragmented contexts** — print
and multi-column. They do nothing to a runt in normal flow. Reaching for them because
you said "widow" produces a rule that silently does nothing.

For runts: `text-wrap: pretty` on body copy (no line limit, Firefox not supporting it
yet degrades to normal wrapping), `text-wrap: balance` on headings (Chromium up to 6
lines, Firefox up to 10). The spec defines a `text-wrap-style: avoid-orphans` value
that no browser implements yet.

### Odds and ends

- **`initial-letter`** for drop caps — Safari and Chromium 110+, no Firefox. Degrades
  to a normal first letter.
- **Units:** `cap` (cap height), `ex` (x-height), `ch` (width of "0"), `ic` (width of a
  CJK ideograph), `lh`/`rlh` (line box height). Use `cap` for aligning text to an icon
  or rule, `lh` for spacing that tracks the line.
- **The `font` shorthand resets `line-height`** to `normal` if you don't include it.
  A classic silent bug.
- **Never `em` for `font-size` on nested components** — it compounds, and a component
  two levels deep ends up at an unpredictable size.
- **Print stylesheet**, if in scope: this is where `widows: 3; orphans: 3` finally does
  something, along with `break-after: avoid` on headings.

## 6. Never emit these

| Anti-pattern | Why |
|---|---|
| `text-rendering: optimizeLegibility` | Slows long documents, historically broke text on Android. Pure cargo cult. |
| `font-size` with a pure-`vw` preferred value | Viewport units don't respond to zoom. WCAG 1.4.4 failure F94. |
| `line-height` in `px` or `em` | Inherits as a fixed length; breaks every nested size. |
| `text-transform: uppercase` + smaller size as "small caps" | Thin, wrong-weight letters. |
| `hyphens: auto` without `lang` | Silent no-op. |
| Fixed-height text containers with `overflow: hidden` | Fails WCAG 1.4.12; clips at user text settings. |
| `user-scalable=no` / `maximum-scale=1` | Blocks all mobile text resizing. |
| `font-size` in `em` on nested components | Compounds unpredictably. |
| Bare `system-ui` | Resolves to a broken face on some Chinese Windows and Linux configs. |
| `word-break: break-all` for URLs | Breaks ordinary words too; use `overflow-wrap`. |
| The `font` shorthand | Silently resets `line-height`. |

## 7. Verify before calling it done

1. Render at **320 / 768 / 1440** — no horizontal overflow, measure in range at each.
2. **200% browser zoom** — nothing clips, overlaps or reflows into an unusable layout,
   and text grows by the amount you decided it would. For `clamp(min, A·rem + B·vw,
   max)` on a `W`-px-wide window, apparent size goes from `16A + B·W/100` to
   `32A + B·W/100`: the rem term doubles, the vw term is unchanged. Growth is therefore
   `(32A + B·W/100) ÷ (16A + B·W/100)`, equal to 2.00 only when `B = 0`. The fluid
   default trades some of that on purpose (body 1.81×); what matters is that the figure
   is a decision recorded in a comment, not something discovered in an audit. Recompute
   it whenever you change the scale.
3. **WCAG 1.4.12 text spacing** — paste this over the page; nothing may clip or break.
   Fixed-height text containers fail here.
   ```css
   * { line-height: 1.5 !important; letter-spacing: 0.12em !important;
       word-spacing: 0.16em !important; }
   p { margin-block-end: 2em !important; }
   ```
4. **Block the webfont** in devtools — fallback still readable, layout does not shift.
5. **`font-synthesis: none`** — no faux bold/italic appears.
6. **Count the measure** for real; don't trust the `ch` value.
7. **Contrast** — 4.5:1 body, 3:1 large text. Check dark mode separately.
8. Long `text-transform: uppercase` runs removed from body copy — they destroy word
   shape for dyslexic readers and some screen readers spell short ones out.