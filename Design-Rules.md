# Design Rules

Mandatory design system rules enforced by ESLint and StyleLint. These rules **block commits** if violated, so understanding them is critical.

---

## Overview

The design system has **5 core rules**:

1. **Colors**: Only CSS custom properties (design tokens), never hardcoded
2. **Buttons**: Only `variant="contained"`, no `outlined` or `text` variants
3. **Icons**: Only `*Outlined` variants (e.g., `DashboardOutlined`)
4. **Text**: Sentence case only (e.g., "Add athlete", not "ADD ATHLETE")
5. **Selects**: Only `variant="filled"`, no `outlined` or `standard`

These are enforced at commit time via pre-commit hooks:

```bash
npm run validate-design-system  # Automatically runs before every commit
```

---

## Rule 1: Colors (Design Tokens Only)

**Rule**: All colors must come from design tokens in `src/styles/design-tokens.css`. Hardcoded hex, rgb, hsl values are **not allowed**.

### ❌ Wrong

```jsx
// Hardcoded hex
<div style={{ color: '#3B4960' }}>Text</div>

// Hardcoded rgb
<div style={{ backgroundColor: 'rgb(59, 73, 96)' }}>Box</div>

// Hardcoded hsl
<div style={{ borderColor: 'hsl(212, 22%, 30%)' }}>Border</div>
```

### ✅ Correct

```jsx
// Use design token
<div style={{ color: 'var(--color-primary)' }}>Text</div>

// Use design token
<div style={{ backgroundColor: 'var(--color-primary-lighter)' }}>Box</div>

// Use design token
<div style={{ borderColor: 'var(--color-primary-dark)' }}>Border</div>
```

### Available Color Tokens

See [Design Tokens](Design-Tokens) for the complete list. Common ones:

- `--color-primary` (#3B4960)
- `--color-secondary` (#F1F2F3)
- `--color-success` (#28a745)
- `--color-error` (#dc3545)
- `--color-warning` (#ffc107)
- `--color-text-primary`, `--color-text-secondary`, `--color-text-white`
- `--color-bg-primary`, `--color-bg-secondary`, `--color-bg-tertiary`

### Error Message

```
Error: Hardcoded color #3B4960 found. Use a design token instead.
  Fix: Replace with var(--color-primary)
```

---

## Rule 2: Button Variants

**Rule**: Buttons must use `variant="contained"` **only**. No `outlined` or `text` variants are allowed.

### ❌ Wrong

```jsx
// Not allowed
<Button variant="outlined">Click me</Button>

// Not allowed
<Button variant="text">Click me</Button>

// Not allowed - missing variant defaults to something else
<Button>Click me</Button>
```

### ✅ Correct

```jsx
// Only variant
<Button variant="contained">Click me</Button>

// With color and size
<Button variant="contained" color="primary" size="small">
  Click me
</Button>
```

### Why?

The design system aims for **clarity and visual hierarchy**. Using multiple button styles creates inconsistency. All buttons should look intentional and actionable.

### Other Button Rules

| Property | Required | Value |
|----------|----------|-------|
| `variant` | ✅ Yes | `"contained"` only |
| `size` | ✅ Yes | `"small"` (recommended) or `"medium"` |
| `disableElevation` | ✅ Yes | `true` (flat design, no shadows) |
| `color` | ❌ No | `"primary"`, `"error"`, `"success"`, etc. |

**Full correct usage:**

```jsx
<Button
  variant="contained"
  size="small"
  disableElevation={true}
  onClick={handleClick}
>
  Add athlete
</Button>
```

### Error Message

```
Error: Button variant 'outlined' not allowed. Use variant="contained" instead.
```

---

## Rule 3: Icon Variants

**Rule**: Only `*Outlined` icon variants allowed. No filled, rounded, or sharp variants.

The design system uses **Outlined** exclusively for visual consistency.

### ❌ Wrong

```jsx
// Filled (not allowed)
import { Dashboard } from '@mui/icons-material';

// Rounded (not allowed)
import { DashboardRounded } from '@mui/icons-material';

// Sharp (not allowed)
import { DashboardSharp } from '@mui/icons-material';
```

### ✅ Correct

```jsx
// Outlined (only this version)
import { DashboardOutlined } from '@mui/icons-material';

// Use it
<DashboardOutlined />
```

### How to Find the Right Icon

1. Go to [MUI Icon Documentation](https://mui.com/material-ui/icons/)
2. Search for the icon (e.g., "Dashboard")
3. Find the **Outlined** variant
4. Copy the import: `import { DashboardOutlined } from '@mui/icons-material';`

### All Outlined Icons

Examples of correct icon imports:

- `HomeOutlined`, `SettingsOutlined`, `SearchOutlined`
- `EditOutlined`, `DeleteOutlined`, `AddOutlined`
- `MoreVertOutlined`, `MoreHorizOutlined`, `ExpandMoreOutlined`
- `CheckCircleOutlined`, `ErrorOutlined`, `WarningOutlined`
- `AttachmentOutlined`, `UploadOutlined`, `DownloadOutlined`

### Error Message

```
Error: Icon variant 'Dashboard' (Filled) not allowed. Use 'DashboardOutlined' instead.
```

---

## Rule 4: Text Casing (Sentence Case)

**Rule**: All visible text (buttons, labels, headings, etc.) must be **sentence case** (first letter capitalized, rest lowercase). No ALL CAPS, no Title Case, no CamelCase.

### ❌ Wrong

```jsx
// ALL CAPS (not allowed)
<Button>ADD ATHLETE</Button>

// Title Case (not allowed)
<Button>Add Athlete</Button>

// Wrong emphasis
<div>IMPORTANT: Please review</div>
```

### ✅ Correct

```jsx
// Sentence case
<Button>Add athlete</Button>

// Sentence case with emphasis using typography
<strong>Important:</strong> Please review

// Sentence case with bold in label
<label>First name</label>
```

### Exception: Acronyms & Proper Nouns

Acronyms and proper nouns retain their case:

```jsx
// OK: Proper nouns stay capitalized
<p>First time at KitmanLabs</p>

// OK: Acronyms stay uppercase
<Badge>ACL Injury</Badge>

// OK: Names stay as-is
<PlayerAvatar name="John Smith" />
```

### Reasons for Sentence Case

- **Accessibility**: Easier to read for screen readers
- **Consistency**: All text follows the same rule
- **Tone**: Less aggressive/shouting than ALL CAPS
- **Polish**: Professional appearance

### Error Message

```
Error: Text 'ADD ATHLETE' should be sentence case. Use 'Add athlete' instead.
```

---

## Rule 5: TextField & Select Variants

**Rule**: TextField and Select components must use `variant="filled"` **only**. No `outlined` or `standard` variants.

### ❌ Wrong

```jsx
// Not allowed
<TextField variant="outlined" label="Name" />

// Not allowed
<TextField variant="standard" label="Name" />

// Not allowed (defaults to outlined, not allowed)
<TextField label="Name" />
```

### ✅ Correct

```jsx
// All inputs use filled variant
<TextField variant="filled" size="small" label="Name" />

<Select variant="filled" size="small">
  <MenuItem>Option 1</MenuItem>
</Select>

<Autocomplete variant="filled" size="small" ... />
```

### Complete Input Requirements

| Property | Value |
|----------|-------|
| `variant` | `"filled"` |
| `size` | `"small"` |
| Label | Always provide a label |
| Required | Mark as `required` if needed |

**Full correct usage:**

```jsx
<TextField
  variant="filled"
  size="small"
  label="Athlete name"
  required
  onChange={handleChange}
/>
```

---

## Enforcement: How Rules are Checked

### ESLint (JavaScript Rules)

Runs against `.jsx` and `.js` files. Checks:
- ✅ Hardcoded colors (Rule 1)
- ✅ Button variants (Rule 2)
- ✅ Icon variants (Rule 3)
- ✅ Text casing (Rule 4)

```bash
npm run lint        # Shows violations
npm run lint:fix    # Auto-fixes where possible
```

### StyleLint (CSS Rules)

Runs against `.css` and `.scss` files. Checks:
- ✅ Hardcoded colors (Rule 1)
- ✅ Font family (must be Open Sans)

```bash
npm run lint:css        # Shows violations
npm run lint:css:fix    # Auto-fixes where possible
```

### Pre-Commit Hooks

Every commit automatically runs:

```bash
npm run validate-design-system
```

If it fails, your commit is blocked. Fix the violations and try again:

```bash
npm run lint:fix && npm run lint:css:fix
npm run validate-design-system  # Should pass now
git commit -m "Your message"
```

---

## Common Fix Workflow

### Step 1: See What's Wrong

```bash
npm run validate-design-system
```

Output shows violations with line numbers and suggestions.

### Step 2: Auto-Fix What You Can

```bash
npm run lint:fix && npm run lint:css:fix
```

This automatically fixes:
- Hardcoded colors → Design tokens
- Button variants → `contained`
- Icon imports → `*Outlined` (for simple cases)
- Some text casing issues

### Step 3: Manual Fixes for Complex Issues

Some violations need manual fixes. Check the error output and use this guide:

- **Hardcoded color**: Replace with `var(--color-xxx)` from [Design Tokens](Design-Tokens)
- **Button variant**: Change to `variant="contained"`
- **Icon variant**: Import the `*Outlined` version
- **Text casing**: Change to sentence case ("Add athlete", not "ADD ATHLETE")
- **TextField variant**: Change to `variant="filled"`

### Step 4: Validate Again

```bash
npm run validate-design-system
```

Should show "All checks passed" (or similar success message).

### Step 5: Commit

```bash
git add .
git commit -m "Fix design system violations"
```

---

## Rule Summary Table

| Rule | Must | Allowed | Forbidden |
|------|------|---------|-----------|
| **Colors** | Use design tokens | `var(--color-primary)` | Hardcoded hex/rgb/hsl (#FF0000, etc.) |
| **Buttons** | Use `variant="contained"` | `size="small"`, colors | `variant="outlined"`, `variant="text"` |
| **Icons** | Use `*Outlined` variants | `HomeOutlined`, `EditOutlined` | `Home`, `HomeRounded`, `HomeSharp` |
| **Text** | Sentence case | "Add athlete" | "ADD ATHLETE", "Add Athlete" |
| **Inputs** | Use `variant="filled"` | `size="small"`, labels | `variant="outlined"`, `variant="standard"` |

---

## Questions?

- **Can't fix automatically?** → See detailed error message from `npm run validate-design-system`
- **Want to understand the design rationale?** → See key principles in [Home](Home)
- **Confused about when to use a token?** → See [Design Tokens](Design-Tokens) usage examples
- **Still stuck?** → Check [Troubleshooting](Troubleshooting)
