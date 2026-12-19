# Tea and coffee design system

The site has two modes. **Brands** is tea and **Products** is coffee. One attribute on `<html>` switches between them: `data-mode="brands"` or `data-mode="products"`. Every colour on the page comes from `tokens.css`, so the whole page changes roast at once. The colours fade over 0.9 s because they are registered with `@property`.

## Mood

Morning, light and calm. Milk-white paper, dark roast brown in place of black, and one drink colour that changes with the mode. The only pictures are the real project covers and the photo. The one drawn element is the small cup beside the switch, which drains and refills when the mode changes.

## Tokens, three layers

**1. Primitive.** These are the raw values. Pages never use them directly.

| Group | Tokens |
|---|---|
| Milk (paper) | `--milk-50` #FDFAF5, `--milk-100` #F8F0E3, `--milk-150` #FAF6F1, `--milk-200` #F2E9DE |
| Tea (chai) | `--tea-200` #F1DDBB, `--tea-400` #D49A52, `--tea-600` #94561F, `--tea-800` #6B3D16, `--tea-liquid` #C9843C |
| Coffee | `--coffee-200` #E2CFBD, `--coffee-400` #A07454, `--coffee-600` #6A4330, `--coffee-800` #3B2519, `--coffee-liquid` #4B2D1E |
| Ink | `--ink-900` #2B1E16, `--ink-600` #6B5747, `--ink-400` #8C7766 |
| Type | `--font-round` Nunito; sizes `--size-12` to `--size-display` |
| Space | `--space-1` (4px) to `--space-9` (64 to 128px) |
| Radius | `--radius-sm` 10, `--radius-md` 16, `--radius-lg` 28, `--radius-pill` |
| Motion | `--dur-fast` .2s, `--dur` .45s, `--dur-slow` .9s, `--ease-out`, `--ease-pour` |

**2. Semantic.** These name a purpose. Their values change with the mode.

| Token | Tea (brands) | Coffee (products) | Used for |
|---|---|---|---|
| `--surface` | milk-50 | milk-150 | page background |
| `--surface-2` | milk-100 | milk-200 | bands, empty cards |
| `--brew-soft` | tea-200 | coffee-200 | highlights, switch knob, photo backdrop |
| `--brew` | tea-400 | coffee-400 | hover borders |
| `--brew-strong` | tea-600 | coffee-600 | accent text (5.3:1 and 8:1 on milk) |
| `--brew-deep` | tea-800 | coffee-800 | contact band, big numbers, active chip |
| `--liquid` | tea-liquid | coffee-liquid | the cup |
| `--text`, `--text-muted`, `--text-faint` | ink | ink | body text |

**3. Component.** These belong to one part of the page: `--switch-knob`, `--chip-active-bg`, `--card-radius`, `--card-hover-border`, `--flag-bg`, `--band-bg`, `--deep-bg`, `--photo-backdrop`, `--cup-liquid` and the others in `tokens.css`.

## Components

| Component | Rest | Hover / focus | Active |
|---|---|---|---|
| Switch | 2px `--switch-border`, pill | 2px focus ring in `--focus` | knob `--switch-knob` slides under the chosen side |
| Chip | 2px `--chip-border`, muted text | border `--brew`, text `--brew-strong` | fill `--chip-active-bg`, text `--chip-active-text` |
| Card | 2px `--card-border`, `--card-radius` | lifts 4px, border `--card-hover-border` | n/a |
| Button on deep band | 2px light border, pill | fills with milk, text `--brew-deep` | n/a |
| Cup | outline in `--text`, fill `--cup-liquid` | n/a | drains to empty and refills (1.05 s) on mode change |

Every control is at least 44px tall. With reduced motion turned on, the colours switch at once and the cup does not animate.

## Type

Nunito, a rounded sans, is used throughout. Headlines are weight 800 with tight letter-spacing. Body text is 400 at 17px on desktop and 16px on phones. Labels are 700.
