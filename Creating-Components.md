# Creating Components

Step-by-step guide to creating a new reusable component in the design system.

---

## Quick Checklist

Before starting, determine:
- **Playbook component** or **app component**? (See [Component Priority](Component-Priority))
- **Where it lives**: `src/playbook-components/` or `src/components/`
- **What it does**: Button? Input? Container? Card?
- **Dependencies**: Does it depend on other components?

---

## Component Types

### Playbook Components (Design System Wrappers)

**What**: Custom MUI wrappers that enforce design system rules. Pre-configured with correct defaults.

**When to create**:
- Wraps an MUI component to add design system compliance
- Used across multiple pages/features
- Needs to enforce specific props (e.g., `variant="filled"` on inputs)

**Examples**: Button (wraps MUI Button), TextField (wraps MUI TextField), CustomDateRangePicke, SelectWrapper

**Location**: `src/playbook-components/ComponentName/`

### App Components (Business Logic)

**What**: Composite components combining multiple playbook/MUI components. Contains app-specific logic.

**When to create**:
- Multiple components combined (not just a single MUI wrapper)
- App-specific logic or data handling
- Reused across multiple pages

**Examples**: Card, PlayerAvatar, StatusChip, MainNavigation, LayoutWithMainNav

**Location**: `src/components/ComponentName.jsx`

---

## Creating a Playbook Component

### File Structure

```
src/playbook-components/
├── MyComponent/
│   ├── MyComponent.jsx          # Main component file
│   ├── MyComponent.figma.tsx    # (Optional) Figma Code Connect
│   ├── index.js                 # Export wrapper
│   └── styles.css               # Component-specific styles
└── index.js                     # Main barrel export
```

### Step 1: Create the Component Directory

```bash
mkdir -p src/playbook-components/MyComponent
```

### Step 2: Write the Component

**`src/playbook-components/MyComponent/MyComponent.jsx`**

```jsx
import React from 'react';
import { MuiComponent } from '@mui/material';

/**
 * MyComponent - Brief description
 *
 * Wraps MUI's MuiComponent with design system defaults.
 * Enforces correct props and styling.
 *
 * @param {object} props - Standard component props
 * @returns {JSX.Element}
 */
export const MyComponent = ({
  label,
  error = false,
  helperText = '',
  ...props
}) => {
  return (
    <MuiComponent
      variant="filled"    // Design system enforced
      size="small"        // Design system enforced
      label={label}
      error={error}
      helperText={helperText}
      sx={{
        // Use design tokens only
        color: 'var(--color-primary)',
        padding: 'var(--spacing-sm)',
        '&:hover': {
          backgroundColor: 'var(--color-secondary-light)',
        },
      }}
      {...props}
    />
  );
};
```

### Step 3: Export from Component Directory

**`src/playbook-components/MyComponent/index.js`**

```jsx
export { MyComponent } from './MyComponent';
```

### Step 4: Export from Main Barrel

**`src/playbook-components/index.js`** - Add this line:

```jsx
export { MyComponent } from './MyComponent';
```

### Step 5: Create a Story (Documentation)

**`src/stories/MyComponent.stories.js`**

```jsx
import { MyComponent } from '../playbook-components';

export default {
  title: 'Inputs/MyComponent',  // Storybook category
  component: MyComponent,
  argTypes: {
    label: { control: 'text', description: 'Label text' },
    error: { control: 'boolean', description: 'Show error state' },
    disabled: { control: 'boolean', description: 'Disable component' },
  },
};

export const Default = {
  args: {
    label: 'My component',
  },
};

export const WithError = {
  args: {
    label: 'My component',
    error: true,
    helperText: 'Please enter valid input',
  },
};

export const Disabled = {
  args: {
    label: 'My component',
    disabled: true,
  },
};
```

### Step 6: Validate

```bash
npm run validate-design-system
```

Should pass with no errors.

### Step 7: Test the Story

```bash
npm run storybook
```

Visit http://localhost:6006 and look for your component under "Inputs/MyComponent".

### Step 8: Commit

```bash
git add src/playbook-components/MyComponent/ src/stories/MyComponent.stories.js src/playbook-components/index.js
git commit -m "Add MyComponent - brief description"
```

---

## Creating an App Component

### File Structure

```
src/components/
├── MyComponent.jsx         # Component file
└── index.js                # Export wrapper
```

### Step 1: Write the Component

**`src/components/MyComponent.jsx`**

```jsx
import React from 'react';
import { Button, Card } from '../playbook-components';
import { someHelper } from '../utils';

/**
 * MyComponent - Brief description
 *
 * Combines multiple playbook components for app-specific UI.
 *
 * @param {object} props - Component props
 * @returns {JSX.Element}
 */
export const MyComponent = ({ title, onAction, children }) => {
  const handleClick = () => {
    onAction?.();
  };

  return (
    <Card sx={{ padding: 'var(--spacing-md)' }}>
      <h2>{title}</h2>
      <p>{children}</p>
      <Button onClick={handleClick}>Take action</Button>
    </Card>
  );
};
```

### Step 2: Export from `src/components/index.js`

```jsx
export { MyComponent } from './MyComponent';
```

### Step 3: Create a Story

**`src/stories/MyComponent.stories.js`** (same as Step 5 above, but import from `../components`)

### Step 4: Use It

```jsx
import { MyComponent } from '../components';

export const AthletesPage = () => (
  <MyComponent title="Athletes" onAction={handleRefresh}>
    Athlete list goes here
  </MyComponent>
);
```

### Step 5: Validate & Commit

```bash
npm run validate-design-system
git add src/components/MyComponent.jsx src/components/index.js
git commit -m "Add MyComponent - brief description"
```

---

## Component Checklist

Before committing your component, verify:

- ✅ **Naming**: PascalCase, descriptive name (e.g., `PlayerAvatar` not `Player`)
- ✅ **Props**: Documented with JSDoc comments
- ✅ **Design tokens**: Only `var(--color-xxx)` colors, no hardcoded values
- ✅ **Buttons**: Only `variant="contained"`, `size="small"`, `disableElevation={true}`
- ✅ **Text**: Sentence case only ("Add athlete", not "ADD ATHLETE")
- ✅ **Icons**: Only `*Outlined` variants (e.g., `EditOutlined`)
- ✅ **Inputs**: Only `variant="filled"`, `size="small"`
- ✅ **Story**: Created with examples and props
- ✅ **Validation**: `npm run validate-design-system` passes
- ✅ **Storybook**: Component appears in Storybook at correct path
- ✅ **Exports**: Added to `index.js` (component directory and parent)
- ✅ **Imports**: Used Tier 1 → Tier 2 → MUI order

---

## Common Patterns

### Controlled Input Component

```jsx
export const MyInput = ({ value, onChange, error, ...props }) => {
  return (
    <TextField
      value={value}
      onChange={(e) => onChange?.(e.target.value)}
      error={error}
      {...props}
    />
  );
};
```

### Stateful Wrapper

```jsx
import { useState } from 'react';

export const MyModal = ({ onClose, children }) => {
  const [open, setOpen] = useState(false);

  const handleClose = () => {
    setOpen(false);
    onClose?.();
  };

  return (
    <ConfirmationModal open={open} onClose={handleClose}>
      {children}
    </ConfirmationModal>
  );
};
```

### Props Spread Pattern

```jsx
// Allow all standard HTML props to be passed through
export const MyButton = ({ label, ...props }) => (
  <Button variant="contained" {...props}>
    {label}
  </Button>
);

// Usage:
<MyButton label="Click" onClick={handleClick} disabled={false} />
```

### Composed Components

```jsx
// Combine multiple components
export const FormActions = ({ onSave, onCancel }) => (
  <Stack direction="row" gap="var(--spacing-sm)">
    <Button variant="contained" onClick={onSave}>Save</Button>
    <Button onClick={onCancel} sx={{ color: 'var(--color-text-secondary)' }}>Cancel</Button>
  </Stack>
);
```

---

## Design System Compliance Tips

1. **Import order**: Playbook → App → MUI
2. **Colors**: Always `var(--color-xxx)`, never `#ABC` or `rgb(...)`
3. **Spacing**: Use `var(--spacing-sm)`, `var(--spacing-md)`, etc.
4. **Typography**: Use `var(--font-size-base)`, `var(--font-weight-bold)`
5. **Radius**: Use `var(--radius-md)`, `var(--radius-lg)`

These get checked automatically by ESLint/StyleLint at commit time.

---

## Troubleshooting

### "Component won't validate"

Run:
```bash
npm run lint:fix && npm run lint:css:fix
npm run validate-design-system
```

Check error messages for hardcoded colors, button variants, or text casing issues.

### "Component not in Storybook"

Verify:
1. Story file created at `src/stories/ComponentName.stories.js`
2. Component is imported correctly in the story
3. Story file follows naming convention
4. Restart Storybook: `npm run storybook`

### "Storybook shows wrong props"

Update the `argTypes` in the story file to match component props.

---

## Next Steps

- **See it live**: Run Storybook and find your component
- **Use it**: Import in a page and test the functionality
- **Refine**: Adjust based on feedback
- **Deploy**: Commit and push to main branch

---

See [Writing Stories](Writing-Stories) for more detailed story documentation patterns.
