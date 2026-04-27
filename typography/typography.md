# Creative Agntcy — Typography System

## Fonts

| Role | Family | Weight | Usage |
|------|--------|--------|-------|
| **Display / Headings** | Playfair Display | 700, 700 italic, 900 | H1, H2, H3, hero headlines |
| **Body** | Inter | 300, 400, 600 | Body copy, UI text, navigation, captions |
| **Label / Mono** | JetBrains Mono | 400 | Eyebrows, tags, labels, code, data |

### Google Fonts Import (dev/design reference only)
```
https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,700;0,900;1,700&family=Inter:wght@300;400;600&family=JetBrains+Mono&display=swap
```

> **Production note:** For all CA-owned sites, self-host fonts or use system font fallbacks. Do NOT use Google Fonts CDN in production HTML per CA HTML Output Standards.

---

## Type Scale

| Token | Size | Rem | Usage |
|-------|------|-----|-------|
| `--ca-text-xs`   | 11px | 0.6875rem | Micro labels, fine print |
| `--ca-text-sm`   | 14px | 0.875rem  | Captions, secondary labels |
| `--ca-text-base` | 16px | 1rem       | Body default |
| `--ca-text-lg`   | 18px | 1.125rem  | Lead body, card text |
| `--ca-text-xl`   | 20px | 1.25rem   | Sub-headers |
| `--ca-text-2xl`  | 24px | 1.5rem    | H4, section intros |
| `--ca-text-3xl`  | 30px | 1.875rem  | H3 |
| `--ca-text-4xl`  | 36px | 2.25rem   | H2 |
| `--ca-text-5xl`  | 48px | 3rem      | H1 (desktop) |
| `--ca-text-6xl`  | 60px | 3.75rem   | Hero display (desktop) |

---

## Typography Patterns

### Hero Headline
- Font: Playfair Display, 700
- Size: 3.75–4.5rem (desktop), 2.5rem (mobile)
- Color: `--ca-navy` on light BG, `--ca-white` on dark BG
- Leading: 1.1–1.2

### Section Heading (H2)
- Font: Playfair Display, 700
- Size: 2.25–2.5rem
- Color: `--ca-navy`
- Leading: 1.2

### Eyebrow Label
- Font: JetBrains Mono, 400
- Size: 11px
- Letter-spacing: 2px
- Text-transform: uppercase
- Color: `--ca-yellow` on dark BG, `--ca-navy` on light BG

### Body Copy
- Font: Inter, 300–400
- Size: 1rem–1.125rem
- Leading: 1.7–1.8
- Color: `--ca-gray-800` on light BG, `rgba(255,255,255,0.85)` on dark BG

### CTA / Button Text
- Font: Inter, 600
- Size: 0.9375rem–1rem
- Letter-spacing: 0.03em
- Text-transform: none

---

## Rules

1. **Never mix serif and serif.** Playfair for display only. No exceptions.
2. **Eyebrows always JetBrains Mono.** They signal structure.
3. **Body copy is Inter.** Minimum 16px, minimum line-height 1.6.
4. **No decorative fonts.** The brand voice is direct — the typography should be too.
5. **Italic Playfair sparingly.** One word or phrase max per headline for emphasis.
