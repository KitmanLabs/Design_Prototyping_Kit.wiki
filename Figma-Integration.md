# Figma Integration

Document and sync components between Figma and code using Code Connect.

---

## What is Code Connect?

**Code Connect** is Figma's feature for linking design system components to source code. It enables:
- **View code** directly in Figma design files
- **Keep documentation** synced between design and code
- **Share implementation details** with designers
- **Reduce duplication** of component documentation

---

## Setup

### Prerequisites

- Figma account with edit access to design file
- Figma CLI installed locally
- `figma.config.json` configured in repository

### Figma Config

**`figma.config.json`** (repository root)

```json
{
  "file_key": "YOUR_FIGMA_FILE_KEY",
  "api_token": "YOUR_FIGMA_API_TOKEN",
  "outdir": "./out"
}
```

**Getting your credentials:**

1. **File key**: Open design file in Figma → URL contains key
   ```
   https://www.figma.com/file/ABC123DEF456/Design-System
   File key = ABC123DEF456
   ```

2. **API token**: 
   - Go to https://www.figma.com/developers
   - Create new personal access token
   - Copy token value

Commit `figma.config.json` with file key, but **never commit API token**. Use environment variables in CI/CD.

---

## Writing Code Connect

Code Connect snippets live in component files (`.figma.tsx` or `.figma.jsx`):

### Example: Button Component

**`src/playbook-components/Button/Button.figma.tsx`**

```tsx
import { figma } from 'react-figma';
import { Button } from './Button';

figma.connect(
  Button,
  'https://www.figma.com/file/ABC123/Design-System?node-id=1234%3A5678',
  {
    example: (props) => (
      <Button variant="contained" size="small">
        {props.label}
      </Button>
    ),
    description: 'Primary action button with design system defaults.',
    props: {
      label: figma.string('Button text'),
      onClick: figma.function('Click handler'),
      color: figma.enum('Color', {
        primary: 'primary',
        error: 'error',
        success: 'success',
      }),
    },
  }
);
```

### Example: TextField Component

**`src/playbook-components/TextField/TextField.figma.tsx`**

```tsx
import { figma } from 'react-figma';
import { TextField } from './TextField';

figma.connect(
  TextField,
  'https://www.figma.com/file/ABC123/Design-System?node-id=2345%3A6789',
  {
    example: (props) => (
      <TextField
        variant="filled"
        size="small"
        label={props.label}
        value={props.value}
      />
    ),
    description: 'Text input with filled variant and small size.',
    props: {
      label: figma.string('Field label'),
      value: figma.string('Input value'),
      error: figma.boolean('Show error'),
      disabled: figma.boolean('Disable input'),
    },
  }
);
```

---

## Code Connect Document Structure

Each Code Connect has:

1. **Component Reference** — Which React component to link
2. **Figma URL** — Direct link to the component in Figma
3. **Example** — Live code example showing typical usage
4. **Description** — Human-readable component description
5. **Props** — Parameter documentation

### Props Documentation

Common prop types:

```ts
props: {
  // String prop
  label: figma.string('Label text'),
  
  // Boolean prop
  disabled: figma.boolean('Disable state'),
  
  // Enum/select prop
  variant: figma.enum('Size', {
    small: 'small',
    medium: 'medium',
    large: 'large',
  }),
  
  // Number prop
  count: figma.number('Item count'),
  
  // Function/handler
  onClick: figma.function('Click event'),
  
  // React node/children
  children: figma.reactNode('Content'),
}
```

---

## Publishing to Figma

### Publish Code Snippets

```bash
npm run figma:publish
```

This:
1. Reads all `.figma.tsx` files in `src/`
2. Extracts Code Connect snippets
3. Publishes to your Figma file
4. Updates Figma components with code references

### Workflow

1. **Write Code Connect** in component file
2. **Update with changes** as component API changes
3. **Publish** when ready to sync with Figma
4. **Designers see code** in Figma design file

---

## Viewing Code in Figma

In Figma design file:

1. Click a component you've linked
2. Right panel → "Code" tab
3. See preview, description, and props documentation

Example card in Figma might show:

```
Button Component

Primary action button with design system defaults.

Code:
<Button variant="contained" size="small">
  Click me
</Button>

Props:
- label: Button text
- color: Color (primary, error, success)
- onClick: Click handler
```

---

## Best Practices

### 1. Link All Components

Document every component you code:
- Playbook wrappers (Button, TextField, etc.)
- App composites (Card, PlayerAvatar, etc.)
- Custom layouts (LayoutWithMainNav)

### 2. Write Clear Examples

Show **realistic usage**, not edge cases:

```tsx
// ✅ Good — Real-world example
example: (props) => (
  <Button variant="contained" size="small">
    Add athlete
  </Button>
)

// ❌ Poor — Edge case, not typical
example: (props) => (
  <Button variant="contained" disabled>
    {props.extremelyLongLabel}
  </Button>
)
```

### 3. Document All Props

Explain each prop's purpose:

```ts
props: {
  label: figma.string('Button text displayed to user'),
  disabled: figma.boolean('Disable interactivity'),
  size: figma.enum('Button size for different contexts', {
    small: 'small',      // Compact forms, inline
    medium: 'medium',    // Standard dialogs
    large: 'large',      // Hero section CTAs
  }),
}
```

### 4. Keep Descriptions Short

One-liner descriptions:

```ts
description: 'Primary action button with design system defaults.'
```

Not:

```ts
description: 'This is a button component that wraps the Material-UI Button 
component with the design system styling. It enforces variant="contained" 
and can be customized with different colors and sizes. The button is used 
throughout the application for...'
```

### 5. Update Code Connect When Component Changes

If the component API changes, update Code Connect:

```tsx
// Component signature changed
export const Button = ({ label, size = 'small', color = 'primary', ...props })

// Update code connect to match
figma.connect(
  Button,
  'https://...',
  {
    props: {
      label: figma.string('Button text'),
      size: figma.enum('Size', { small: 'small', medium: 'medium' }),
      color: figma.enum('Color', { primary: 'primary', error: 'error' }),
      // Removed obsolete props, added new ones
    },
  }
);
```

---

## Troubleshooting

### "Figma file not found"

Check `figma.config.json`:
```json
{
  "file_key": "ABC123"  // Verify this is correct from URL
}
```

### "Code Connect not appearing in Figma"

1. Run `npm run figma:publish`
2. Make sure `.figma.tsx` files exist for components
3. Check Figma browser console for errors
4. Refresh Figma page

### "API token expired"

Re-generate in Figma developer settings and update CI/CD secrets.

### "Publish fails with auth error"

Check environment variable is set (in CI/CD):
```bash
export FIGMA_API_TOKEN="your_token_here"
```

---

## CI/CD Integration

### GitHub Actions Example

```yaml
name: Publish to Figma

on:
  push:
    branches: [main]

jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm install
      - run: npm run figma:publish
        env:
          FIGMA_API_TOKEN: ${{ secrets.FIGMA_API_TOKEN }}
```

---

## Resources

- **Figma Code Connect**: https://www.figma.com/developers/api/code-connect
- **Figma file key**: Open any Figma file, key is in URL
- **Figma API tokens**: https://www.figma.com/developers
- **Example Code Connects**: See `src/playbook-components/**/*.figma.tsx`

---

## Summary

**Code Connect workflow:**
1. Write `.figma.tsx` file in component directory
2. Link to Figma component with URL
3. Document example usage and props
4. Run `npm run figma:publish` to sync
5. Designers see code in Figma design file

**Keep in sync:**
- Update Code Connect when component changes
- Publish regularly (`npm run figma:publish`)
- Use in CI/CD for automatic syncing
