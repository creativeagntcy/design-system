# Creative Agntcy — Design System

The official design system for [Creative Agntcy](https://creativeagntcy.com). This repo is the source of truth for brand tokens, typography, color, spacing, and component patterns used across all Creative Agntcy digital properties.

---

## Structure

```
design-system/
├── tokens/           # Design tokens (CSS variables, JSON)
├── typography/       # Font specs and usage rules
├── components/       # Reusable UI component patterns
├── brand/            # Brand guidelines, logos, voice
└── docs/             # Additional documentation
```

---

## Brand Identity

**Creative Agntcy** operates at the intersection of AI, marketing, and economic inclusion. The design language reflects that: confident, modern, human-first. Never cold. Never corporate.

### Core Brand Attributes
- Human-led, AI-augmented
- Inclusive, accessible, grounded
- Strategic — not decorative
- Direct — not over-designed

---

## Quick Reference

| Token | Value |
|-------|-------|
| Primary (Navy) | `#1E2444` |
| Accent (Yellow) | `#E8D44D` |
| Background (White) | `#FFFFFF` |
| Text (Navy) | `#1E2444` |
| Dark Navy | `#161A35` |
| Heading font | Playfair Display |
| Body font | Inter |
| Label/mono font | JetBrains Mono |

---

## Tagline

> *"We meet you where you are. Then we help you move."*

---

## Usage

Import the core tokens stylesheet in any project:

```html
<link rel="stylesheet" href="https://raw.githubusercontent.com/creativeagntcy/design-system/main/tokens/tokens.css">
```

Or reference the JSON tokens:

```js
import tokens from 'https://raw.githubusercontent.com/creativeagntcy/design-system/main/tokens/tokens.json';
```
