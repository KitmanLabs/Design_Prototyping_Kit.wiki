# Design Tokens

Complete reference for all design tokens: colors, typography, spacing, shadows, and more. Use these in your components instead of hardcoding values.

---

## Color Tokens

### Primary Colors

| Token | Value | Usage |
|-------|-------|-------|
| `--color-primary` | #3B4960 | Primary brand color, main CTAs |
| `--color-primary-light` | #5A6F8C | Hover state, secondary emphasis |
| `--color-primary-dark` | #2C3A4A | Active state, depth |
| `--color-primary-lighter` | #D1D7E0 | Backgrounds, very light emphasis |

**Use case**: Main buttons, links, active nav items

```css
color: var(--color-primary);
background-color: var(--color-primary-lighter);
```

### Secondary Colors

| Token | Value | Usage |
|-------|-------|-------|
| `--color-secondary` | #F1F2F3 | Secondary backgrounds, subtle emphasis |
| `--color-secondary-light` | #FAFAFA | Cards, lighter backgrounds |
| `--color-secondary-dark` | #E0E0E0 | Borders, dividers |

**Use case**: Secondary UI, form backgrounds, card backgrounds

```css
background-color: var(--color-secondary);
border-color: var(--color-secondary-dark);
```

### Status Colors

| Token | Value | Usage |
|-------|-------|-------|
| `--color-success` | #28a745 | Success messages, check marks, completed states |
| `--color-warning` | #ffc107 | Warning messages, caution states |
| `--color-error` | #dc3545 | Error messages, delete actions, disabled states |
| `--color-info` | #17a2b8 | Info messages, help text |

**Use case**: Status alerts, form validation, state indicators

```jsx
<Alert severity="success">Athlete added successfully</Alert>
<Chip color="error" label="Injured" />
```

### Text Colors

| Token | Usage |
|-------|-------|
| `--color-text-primary` | Main body text, headlines |
| `--color-text-secondary` | Secondary labels, hints |
| `--color-text-muted` | Disabled text, placeholders |
| `--color-text-white` | Text on dark backgrounds |
| `--color-text-black` | Text on light backgrounds |

**Use case**: All text elements

```css
color: var(--color-text-primary);
```

### Background Colors

| Token | Usage |
|-------|-------|
| `--color-bg-primary` | Main page background |
| `--color-bg-secondary` | Card, section backgrounds |
| `--color-bg-tertiary` | Grouped content, lists |
| `--color-bg-overlay` | Modal overlays, tooltips |
| `--color-bg-selected` | Highlighted rows, active items |

**Use case**: Page and component backgrounds

```css
background-color: var(--color-bg-primary);
```

### Domain-Specific Colors

**Medical/Injury Colors** (for health indicators)

| Token | Value | Usage |
|-------|-------|-------|
| `--color-medical-critical` | #E31C23 | Critical injuries |
| `--color-medical-severe` | #F04C3E | Severe status |
| `--color-medical-moderate` | #FFA500 | Moderate symptoms |
| `--color-medical-mild` | #FFD700 | Mild symptoms |
| `--color-medical-clear` | #92D050 | Cleared for play |

**Use case**: Health status cards, injury badges

```jsx
<StatusChip severity="medical-critical" label="ACL Injury" />
```

**Availability Colors** (for athlete availability)

| Token | Value | Usage |
|-------|-------|-------|
| `--color-availability-available` | #28a745 | Available for training |
| `--color-availability-limited` | #FFA500 | Limited availability |
| `--color-availability-unavailable` | #dc3545 | Not available |
| `--color-availability-unknown` | #6C757D | Status unknown |

---

## Typography Tokens

### Font Families

| Token | Font | Usage |
|-------|------|-------|
| `--font-family-primary` | Open Sans | Body text, UI text |
| `--font-family-secondary` | (Open Sans) | Fallback |

**Always use Open Sans** — it's the design system font. No other fonts allowed.

```css
font-family: var(--font-family-primary);
```

### Font Sizes

| Token | Size | Usage |
|-------|------|-------|
| `--font-size-xs` | 0.75rem (12px) | Captions, labels |
| `--font-size-sm` | 0.875rem (14px) | Small body text |
| `--font-size-base` | 1rem (16px) | Default body text |
| `--font-size-lg` | 1.125rem (18px) | Large body, subheadings |
| `--font-size-xl` | 1.25rem (20px) | Section headings |
| `--font-size-2xl` | 1.5rem (24px) | Page headings |
| `--font-size-3xl` | 1.875rem (30px) | Major headings |
| `--font-size-4xl` | 2.25rem (36px) | Hero text |

**Use case**: Set hierarchy with appropriate sizing

```jsx
<h1 style={{ fontSize: 'var(--font-size-2xl)' }}>Page Title</h1>
<p style={{ fontSize: 'var(--font-size-base)' }}>Body text</p>
<small style={{ fontSize: 'var(--font-size-xs)' }}>Caption</small>
```

### Font Weights

| Token | Weight | Usage |
|-------|--------|-------|
| `--font-weight-light` | 300 | Subtle emphasis |
| `--font-weight-normal` | 400 | Normal text |
| `--font-weight-medium` | 500 | Emphasis, labels |
| `--font-weight-semibold` | 600 | Strong emphasis |
| `--font-weight-bold` | 700 | Headings, strong text |
| `--font-weight-extrabold` | 800 | Hero text, extreme emphasis |

**Use case**: Text hierarchy and emphasis

```css
font-weight: var(--font-weight-bold);
```

### Line Heights

| Token | Value | Usage |
|-------|-------|-------|
| `--line-height-tight` | 1.2 | Headings, dense text |
| `--line-height-normal` | 1.5 | Body text, readable paragraphs |
| `--line-height-relaxed` | 1.75 | Long-form content |
| `--line-height-loose` | 2 | Accessible, maximum readability |

---

## Spacing Tokens

| Token | Size | Usage |
|-------|------|-------|
| `--spacing-xs` | 0.25rem (4px) | Minimal space |
| `--spacing-sm` | 0.5rem (8px) | Small gaps, padding |
| `--spacing-md` | 1rem (16px) | Normal spacing |
| `--spacing-lg` | 1.5rem (24px) | Large sections |
| `--spacing-xl` | 2rem (32px) | Major sections |
| `--spacing-2xl` | 3rem (48px) | Large gaps |
| `--spacing-3xl` | 4rem (64px) | Page-level spacing |

**Use case**: Padding, margins, gaps

```jsx
<Box sx={{ padding: 'var(--spacing-md)', gap: 'var(--spacing-sm)' }}>
  Content
</Box>
```

---

## Border Radius Tokens

| Token | Value | Usage |
|-------|-------|-------|
| `--radius-sm` | 0.25rem (4px) | Subtle corners (inputs) |
| `--radius-md` | 0.5rem (8px) | Default corners (buttons, cards) |
| `--radius-lg` | 1rem (16px) | Prominent corners |
| `--radius-xl` | 1.5rem (24px) | Very rounded (pills, avatars) |
| `--radius-full` | 9999px | Perfect circles (badges) |

**Use case**: Border radius on buttons, cards, chips

```css
border-radius: var(--radius-md);
```

---

## Shadow Tokens

| Token | Value | Usage |
|-------|-------|-------|
| `--shadow-sm` | 0 1px 2px rgba(0,0,0,0.05) | Subtle depth |
| `--shadow-md` | 0 4px 6px rgba(0,0,0,0.1) | Medium depth (cards) |
| `--shadow-lg` | 0 10px 15px rgba(0,0,0,0.15) | Strong depth (modals) |
| `--shadow-xl` | 0 20px 25px rgba(0,0,0,0.2) | Maximum depth (floating elements) |

**Use case**: Depth and layering

```css
box-shadow: var(--shadow-lg);
```

---

## Layout Tokens

| Token | Value | Usage |
|-------|-------|-------|
| `--nav-width` | 240px | Left sidebar width |
| `--header-height` | 64px | Top header height |
| `--max-width` | 1400px | Content max-width |
| `--max-width-narrow` | 800px | Narrow layouts (forms, articles) |
| `--max-width-wide` | 1920px | Full-width content |

**Use case**: Layout constraints

```css
max-width: var(--max-width);
```

---

## Z-Index Tokens

| Token | Value | Usage |
|-------|-------|-------|
| `--z-dropdown` | 1000 | Dropdowns, menus |
| `--z-sticky` | 1100 | Sticky headers, sidebars |
| `--z-fixed` | 1200 | Fixed navbars |
| `--z-modal` | 1300 | Modal backdrops |
| `--z-tooltip` | 1400 | Tooltips, popovers |

**Use case**: Layering UI elements

```css
z-index: var(--z-modal);
```

---

## Transition Tokens

| Token | Duration | Usage |
|-------|----------|-------|
| `--transition-fast` | 150ms | Quick feedback |
| `--transition-normal` | 300ms | Standard transitions |
| `--transition-slow` | 500ms | Smooth, slower transitions |

**Use case**: Animation and transitions

```css
transition: all var(--transition-normal) ease-in-out;
```

---

## How to Use Design Tokens

### ❌ Wrong (Hardcoded)

```jsx
export const Button = () => (
  <button style={{ color: '#3B4960', padding: '16px' }}>
    Click me
  </button>
);
```

### ✅ Correct (Using Tokens)

```jsx
export const Button = () => (
  <button style={{
    color: 'var(--color-primary)',
    padding: 'var(--spacing-md)'
  }}>
    Click me
  </button>
);
```

### In MUI Components

```jsx
import { Button } from '@mui/material';

export const MyButton = () => (
  <Button
    variant="contained"
    sx={{
      color: 'var(--color-text-white)',
      backgroundColor: 'var(--color-primary)',
      padding: `var(--spacing-sm) var(--spacing-md)`,
      borderRadius: 'var(--radius-md)',
      '&:hover': {
        backgroundColor: 'var(--color-primary-light)'
      }
    }}
  >
    Click me
  </Button>
);
```

### In CSS Files

```css
.card {
  background-color: var(--color-bg-secondary);
  border-radius: var(--radius-md);
  box-shadow: var(--shadow-md);
  padding: var(--spacing-md);
  font-family: var(--font-family-primary);
  font-size: var(--font-size-base);
  color: var(--color-text-primary);
}
```

---

## Color Combinations (Reference)

### Light UI (Default)

| Use Case | Text | Background |
|----------|------|-----------|
| Body | `--color-text-primary` | `--color-bg-primary` |
| Cards | `--color-text-primary` | `--color-bg-secondary` |
| Alerts (Success) | `--color-text-white` | `--color-success` |
| Alerts (Error) | `--color-text-white` | `--color-error` |
| Alerts (Warning) | `--color-text-black` | `--color-warning` |
| Disabled | `--color-text-muted` | `--color-bg-tertiary` |

### Interactive Elements

| Element | Default | Hover | Active |
|---------|---------|-------|--------|
| Primary Button | `--color-primary` | `--color-primary-light` | `--color-primary-dark` |
| Link | `--color-primary` | `--color-primary-light` | `--color-primary-dark` |
| Input | `--color-secondary-dark` border | Outline `--color-primary` | Outline `--color-primary` |

---

## Verification

After using design tokens, run:

```bash
npm run lint:css
npm run validate-design-system
```

These commands check:
- ✅ Only design tokens used, no hardcoded colors
- ✅ Font family is Open Sans only
- ✅ Values match the defined token system

For complete reference, see `src/styles/design-tokens.css` in the repository.
