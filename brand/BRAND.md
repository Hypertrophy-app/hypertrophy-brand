# Brand

## Positioning

Hypertrophy is offline-first strength training. The promise is that the app
works in a basement gym with no signal, and that your training stays on your
device until a completed session syncs to your private account.

One line: **Strength training that works without a signal.**

## Logo

`wordmark.png` is the primary mark: "Hyper" in white, "trophy" in a Heat to
Ember gradient. It is built for dark ground.

| Rule | Value |
| --- | --- |
| Minimum width | 160 px |
| Clear space | Half the cap height on every side |
| Backgrounds | Obsidian Forge `#080808` or any surface at least as dark as `#141414` |
| Never | Recolour, outline, add shadow, stretch, or place on white |

The checked-in wordmark predates the current token values; re-export it from the
design source when the asset is next touched.

On light surfaces use the app icon, or place the wordmark inside a dark tile.
There is no light-ground wordmark, and one should not be improvised by
inverting the white.

The icon is the letter H in Hanken Grotesk Bold, filled with the brand gradient,
on an Obsidian Forge square. It is legible at 48 px, which is the only size
that matters for a launcher.

## Colour

Tokens are the Phoenix UI palette. Do not introduce colours outside this table.

### Dark theme, Obsidian Forge

| Token | Hex |
| --- | --- |
| Canvas | `#080808` |
| Surface | `#141414` |
| Elevated | `#1D1D1D` |
| Border | `#2A2927` |
| Text primary | `#F5F2ED` |
| Text secondary | `#8C898C` |

### Light theme, Daylight Ash

| Token | Hex |
| --- | --- |
| Canvas | `#F7F5F2` |
| Surface | `#FFFFFF` |
| Elevated | `#EFEBE4` |
| Border | `#DED8CE` |
| Text primary | `#0E0E10` |
| Text secondary | `#5C5A55` |

### Brand and semantic

| Token | Hex | Use |
| --- | --- | --- |
| Ember | `#FF6A2B` | Primary action and active state |
| Heat | `#F04438` | Intensity, error, overload |
| Flare | `#FFC247` | Peak state and highlights |

Ember and Heat are the only action colours. There is no crimson or gold brand
accent.

Light-theme action colours are contrast-adjusted: Heat `#C72E24`, text Ember
`#A34200`, text Flare `#8A5A00`. The brand values above remain the source.

The brand gradient runs Heat to Ember, left to right. It is reserved for the
wordmark, the icon, and the ember ring timer. It is not a background wash.

## Typography

Hanken Grotesk is the only family, bundled in the app under the SIL Open Font
License. All five weights ship: Regular, Medium, SemiBold, Bold, ExtraBold.

| Weight | Role |
| --- | --- |
| ExtraBold | Display |
| Bold | Titles and the wordmark |
| SemiBold | Tracked labels and controls |
| Regular | Body |

Live rep counters, rest countdown timers, weights, and tempo ratios use
`PhoenixMonoTextStyle`: Hanken Grotesk Bold with
`fontFeatureSettings = "tnum"`. On web the equivalent is
`font-variant-numeric: tabular-nums`. Do not add a second typeface.

Any number that changes at runtime uses tabular numerals. Rep counters that
jitter are the fastest way to look amateur.

## Voice

Declarative, specific, and quiet. The product does hard things; the copy does
not need to.

- Sentence case for headings. No exclamation marks.
- Numbers over adjectives: "syncs in under a second", not "lightning fast".
- Say what is local and what is not. Privacy claims must be checkable against
  the code.
- Never imply medical advice, diagnosis, or guaranteed results.
- No emojis. No rocket, fire, or muscle emoji in store copy, notifications, or
  UI strings.

## Motion

Shared element transitions carry a card into the live workout. Timers use an
animated ember ring. Rep completion and PR detection fire haptics. Motion is
purposeful and short; nothing bounces for decoration.
