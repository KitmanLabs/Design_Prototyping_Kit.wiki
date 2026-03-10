# Validation & Linting

How to check for design system compliance, fix issues, and understand linting rules.

---

## Quick Test

Check if your code complies with design system rules:

```bash
npm run validate-design-system
```

If it passes, you're good. If it fails, see the error messages below.

---

## What Gets Validated

The validation command (`npm run validate-design-system`) runs:

1. **ESLint** — JavaScript/JSX code quality & design rules
2. **StyleLint** — CSS code quality & design tokens
3. **Custom design system checks** — Color tokens, button variants, icon types, text casing

---

## ESLint Rules (JavaScript/JSX)

ESLint checks JavaScript and JSX files for design system compliance and code quality.

### Rule: No Hardcoded Colors

**Problem**: Using hardcoded hex/rgb/hsl colors instead of design tokens.

**Error message**:
```
Error: Hardcoded color #3B4960 found. Use var(--color-primary) instead.
```

**Fix**: Replace with design token

```jsx
// ❌ Wrong
<div style={{ color: '#3B4960' }}>Text</div>
<Box sx={{ backgroundColor: 'rgb(59, 73, 96)' }} />

// ✅ Correct
<div style={{ color: 'var(--color-primary)' }}>Text</div>
<Box sx={{ backgroundColor: 'var(--color-primary)' }} />
```

**See**: [Design Tokens](Design-Tokens) for complete color reference.

### Rule: Button Variants

**Problem**: Using `variant="outlined"` or `variant="text"` or no variant specified.

**Error message**:
```
Error: Button variant 'outlined' not allowed. Use variant="contained" only.
```

**Fix**: Change to `variant="contained"`

```jsx
// ❌ Wrong
<Button variant="outlined">Click</Button>
<Button variant="text">Click</Button>
<Button>Click</Button>  // Missing variant

// ✅ Correct
<Button variant="contained">Click</Button>
<Button variant="contained" size="small">Click</Button>
```

**See**: [Design Rules](Design-Rules) for button requirements.

### Rule: Icon Variants

**Problem**: Using filled, rounded, or sharp icon variants instead of outlined.

**Error message**:
```
Error: Icon 'Dashboard' (Filled) not allowed. Use 'DashboardOutlined' instead.
```

**Fix**: Import the `*Outlined` variant

```jsx
// ❌ Wrong
import { Dashboard } from '@mui/icons-material';
import { DashboardRounded } from '@mui/icons-material';
import { DashboardSharp } from '@mui/icons-material';

// ✅ Correct
import { DashboardOutlined } from '@mui/icons-material';
<DashboardOutlined />
```

**See**: [Design Rules](Design-Rules) for icon rules.

### Rule: Text Casing

**Problem**: Using ALL CAPS or Title Case instead of sentence case.

**Error message**:
```
Error: Text 'ADD ATHLETE' should be sentence case. Use 'Add athlete' instead.
```

**Fix**: Change to sentence case

```jsx
// ❌ Wrong
<Button>ADD ATHLETE</Button>
<h2>Add Athlete</h2>
<label>FULL NAME</label>

// ✅ Correct
<Button>Add athlete</Button>
<h2>Add athlete</h2>
<label>Full name</label>
```

**See**: [Design Rules](Design-Rules) for casing rules and exceptions.

---

## StyleLint Rules (CSS)

StyleLint checks CSS and CSS-in-JS for design token compliance and CSS best practices.

### Rule: No Hardcoded Colors in CSS

**Problem**: Using hardcoded colors in `*.css` files.

**Error message**:
```
Unexpected color "#3B4960". Use a design token instead (e.g., var(--color-primary))
```

**Fix**: Replace with design token

```css
/* ❌ Wrong */
.card {
  background-color: #F1F2F3;
  color: #3B4960;
  border: 1px solid rgb(224, 224, 224);
}

/* ✅ Correct */
.card {
  background-color: var(--color-secondary);
  color: var(--color-primary);
  border: 1px solid var(--color-secondary-dark);
}
```

### Rule: Font Family

**Problem**: Using fonts other than Open Sans.

**Error message**:
```
Unexpected font-family "Arial". Use "Open Sans" only.
```

**Fix**: Use Open Sans (or inherited)

```css
/* ❌ Wrong */
.text {
  font-family: Arial, sans-serif;
}

/* ✅ Correct */
.text {
  font-family: var(--font-family-primary);
}

/* Or inherit from body */
.text {
  /* Inherits Open Sans from body */
}
```

---

## Running Validation Commands

### Check Everything

```bash
npm run validate-design-system
```

Runs ESLint + StyleLint + design system checks. **Must pass before committing** (enforced by pre-commit hooks).

### Check Only ESLint (JS/JSX)

```bash
npm run lint
```

### Check Only StyleLint (CSS)

```bash
npm run lint:css
```

### Auto-Fix Issues

```bash
# Auto-fix ESLint issues
npm run lint:fix

# Auto-fix StyleLint issues
npm run lint:css:fix

# Auto-fix both
npm run lint:fix && npm run lint:css:fix
```

Not all issues can be auto-fixed (especially text casing), so manual review is needed.

---

## Workflow: Fixing Validation Errors

### Step 1: See What's Wrong

```bash
npm run validate-design-system
```

Output shows violations with file names and line numbers.

Example output:
```
src/components/Button.jsx
  45:12  error  Hardcoded color #3B4960. Use var(--color-primary)
  67:8   error  Button variant 'outlined' not allowed

src/styles/card.css
  12:5  error  Hardcoded color #F1F2F3. Use var(--color-secondary)

✖ 3 errors in 2 files
```

### Step 2: Auto-Fix What You Can

```bash
npm run lint:fix && npm run lint:css:fix
```

This auto-fixes simple issues like:
- Some hardcoded colors → design tokens
- Button variants (sometimes)
- Icon imports (sometimes)

### Step 3: Manual Fixes for Complex Issues

Some issues need manual fixes. Use the rules above as a guide.

**Example**: Fixing a hardcoded color

File: `src/components/Card.jsx` line 45

```jsx
// Before (automatic fix may not work)
const cardStyle = {
  backgroundColor: '#F1F2F3',  // Hardcoded
};

// After (manual fix)
const cardStyle = {
  backgroundColor: 'var(--color-secondary)',  // Using token
};
```

**Example**: Fixing text casing

File: `src/components/Button.jsx` line 78

```jsx
// Before
<button>ADD ATHLETE</button>  // Not sentence case

// After
<button>Add athlete</button>  // Sentence case
```

### Step 4: Verify Again

```bash
npm run validate-design-system
```

Should now show "✓ All checks passed" or similar.

### Step 5: Commit

```bash
git add .
git commit -m "Fix design system compliance violations"
```

---

## Common Issues & Solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| "Hardcoded color #ABC found" | Using hex color instead of token | Replace with `var(--color-xxx)` |
| "Button variant 'outlined' not allowed" | Wrong button variant | Use `variant="contained"` only |
| "Icon 'Dashboard' not allowed, use 'DashboardOutlined'" | Wrong icon variant | Import `*Outlined` version |
| "Text 'ADD ATHLETE' should be sentence case" | Wrong text casing | Use "Add athlete" format |
| "Unexpected font-family" | Using non-Open Sans font | Use `var(--font-family-primary)` |
| Validation passes locally but fails in CI | Different tool versions | Update local tools: `npm install` |

---

## ESLint Config

The custom ESLint plugin enforces design system rules.

**Location**: `eslint-plugin-design-system/index.js`

**Rules enforced**:
- No hardcoded colors
- Button variants
- Icon variants
- Text casing
- Design token usage

**Options**: Can be configured in `.eslintrc.js` (if it exists) or extended in the plugin.

---

## StyleLint Config

The custom StyleLint plugin enforces CSS design token rules.

**Location**: `stylelint-plugin-design-system/index.js`

**Rules enforced**:
- No hardcoded colors in CSS
- Font family (Open Sans only)
- Design token usage

---

## Pre-Commit Hooks

Before every commit, Git automatically runs:

```bash
npm run validate-design-system
```

**If it fails**: Commit is blocked. Fix the issues and try again.

**If it passes**: Commit proceeds as normal.

This ensures no non-compliant code gets into the repository.

---

## CI/CD Validation

If your repository is set up with CI/CD (GitHub Actions, GitLab CI, etc.), validation also runs on every push:

1. Code is pushed
2. CI/CD pipeline triggers
3. `npm run validate-design-system` runs
4. If it fails, the build fails (and may block deployment)
5. If it passes, build succeeds

---

## IDE Integration (VS Code)

### ESLint Extension

Install the ESLint extension to see violations in real-time:

1. **Install**: Search for "ESLint" in VS Code extensions
2. **Configure**: Usually auto-detected

Now in VS Code:
- Red squiggles show ESLint errors
- Red circle in the file tab indicates errors
- Problems panel shows all violations

### StyleLint Extension

Install the StyleLint extension for CSS validation:

1. **Install**: Search for "StyleLint" in VS Code extensions
2. **Configure**: Usually auto-detected

Same as ESLint, but for CSS files.

### Quick Fix

In VS Code, position cursor on error and press `Ctrl+.` (or `Cmd+.` on Mac) to see quick fixes.

---

## Disabling Rules (Advanced)

⚠️ **Use sparingly** — Design rules exist for a reason!

### Disable a Single Line

```jsx
// eslint-disable-next-line <rule-name>
<Button variant="outlined">Not allowed</Button>
```

### Disable a Block

```jsx
/* eslint-disable <rule-name> */
<div style={{ color: '#3B4960' }}>
  Non-compliant code
</div>
/* eslint-enable <rule-name> */
```

### Disable a File

```jsx
/* eslint-disable */
// Entire file ignored
```

**Note**: Disabling should be rare. Usually indicates a design system exception, which should be documented.

---

## Debugging Validation Issues

### "Rule XYZ is not found"

The custom plugin isn't loaded. Check:
- `package.json` has both plugins
- `eslint-plugin-design-system/` exists
- `stylelint-plugin-design-system/` exists

### "Validation succeeds locally but fails in CI"

Different Node/npm versions. Fix:
- Run `npm install` to update lockfile
- Check CI uses same Node/npm versions
- Commit lockfile changes

### "I fixed an error but validation still fails"

File wasn't saved. Verify:
- Check the file was saved (look at tab in editor)
- Run `npm run validate-design-system` again
- Clear any build cache: `npm run clean` (if available)

---

## Learning More

- **Design rules**: See [Design Rules](Design-Rules)
- **Design tokens**: See [Design Tokens](Design-Tokens)
- **Component priority**: See [Component Priority](Component-Priority)
- **ESLint docs**: https://eslint.org/docs
- **StyleLint docs**: https://stylelint.io/

---

## Summary

| Task | Command |
|------|---------|
| Check everything | `npm run validate-design-system` |
| Check JS/JSX only | `npm run lint` |
| Check CSS only | `npm run lint:css` |
| Auto-fix JS/JSX | `npm run lint:fix` |
| Auto-fix CSS | `npm run lint:css:fix` |
| Auto-fix all | `npm run lint:fix && npm run lint:css:fix` |

**Always run before committing:**
```bash
npm run lint:fix && npm run lint:css:fix
npm run validate-design-system
```

If it passes, you're ready to commit!
