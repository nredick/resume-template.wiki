# Skill bar (`\skillbar`)

Visual skill bars powered by TikZ.

## Keys
- `width` — numeric width (default 5)
- `height` — bar height (default 0.45)
- `rounding` — corner rounding (default 6.5pt)
- `percent` — percent fill (default 50)
- `layout` — 1/2/3 controls label position inside/above the bar
  1. label beside the bar, left-aligned
  2. label above the bar, left-aligned
  3. label inside the bar, left-aligned
- `textcolor` — color of label text, default black
  - recommended to use white when layout=3 for best readability

## Example

```latex
\skillbar[width=5, percent=80, textcolor=white, height=0.6, rounding=7pt, layout=3]{Yodelling}
```

Notes:
- Since this draws with TikZ, make sure TikZ is available in your TeX installation.
- Adjust `width` and `height` to fit your layout needs.
- The `percent` key controls how much of the bar is filled.
