# Writing Stories

How to document and showcase components in Storybook, the interactive component browser.

---

## What is Storybook?

Storybook is an interactive component browser running at `http://localhost:6006`. It lets you:
- **View** all components in isolation
- **Test** different props and states
- **Document** usage with examples
- **Share** component catalog with team

Run it with: `npm run storybook`

---

## Story File Structure

One story file per component, located in `src/stories/`:

```
src/stories/
├── Button.stories.js
├── TextField.stories.js
├── DataGrid.stories.js
└── MyComponent.stories.js    # Your stories
```

**Naming convention**: `ComponentName.stories.js` (matches component name)

---

## Basic Story Template

**`src/stories/MyComponent.stories.js`**

```jsx
import { MyComponent } from '../playbook-components';

export default {
  title: 'Category/MyComponent',  // Storybook sidebar path
  component: MyComponent,          // The component being documented
  argTypes: {
    label: {
      control: 'text',
      description: 'Label text displayed to user',
    },
    error: {
      control: 'boolean',
      description: 'Show error state',
    },
    disabled: {
      control: 'boolean',
      description: 'Disable the component',
    },
  },
};

// Default story (shows in Storybook list)
export const Default = {
  args: {
    label: 'Label text',
    error: false,
    disabled: false,
  },
};

// Error state story
export const WithError = {
  args: {
    label: 'Input name',
    error: true,
    helperText: 'This field is required',
  },
};

// Disabled state story
export const Disabled = {
  args: {
    label: 'Label text',
    disabled: true,
  },
};
```

---

## Story Categories

Stories are organized by category in the sidebar:

| Category | Examples |
|----------|----------|
| Inputs | Button, TextField, Select, Checkbox, Autocomplete |
| DataDisplay | Chip, Badge, Avatar, DataGrid |
| Feedback | Alert, Snackbar, ConfirmationModal, Toasts |
| Surfaces | Card, Paper, Accordion |
| Navigation | Drawer, TabBar, Menu, Breadcrumbs |
| Layout | Box, Grid, Stack |
| DateAndTimePickers | DatePicker, DateRangePicker, TimePicker |
| Utils | Tooltip, Modal, Popover |

**Use the correct category** so stories are grouped logically.

---

## argTypes: Interactive Props

The `argTypes` section makes props interactive in Storybook:

```jsx
argTypes: {
  // Text input
  label: {
    control: 'text',
    description: 'Label text',
  },

  // Boolean toggle
  disabled: {
    control: 'boolean',
    description: 'Disable component',
  },

  // Number input
  count: {
    control: 'number',
    description: 'Number of items',
  },

  // Color picker
  color: {
    control: 'color',
    description: 'Text color',
  },

  // Dropdown select
  variant: {
    control: 'select',
    options: ['small', 'medium', 'large'],
    description: 'Size variant',
  },

  // Radio buttons
  placement: {
    control: 'radio',
    options: ['top', 'bottom', 'left', 'right'],
    description: 'Tooltip placement',
  },

  // Object/complex prop (use with controls disabled)
  sx: {
    table: { disable: true },
  },
},
```

---

## Multiple Stories Per Component

Show different states as separate stories:

```jsx
export const Default = {
  args: {
    label: 'Input name',
    error: false,
  },
};

export const WithError = {
  args: {
    label: 'Input name',
    error: true,
    helperText: 'This field is required',
  },
};

export const Disabled = {
  args: {
    label: 'Input name',
    disabled: true,
  },
};

export const WithLongLabel = {
  args: {
    label: 'This is a very long label that might wrap to multiple lines',
  },
};

export const Required = {
  args: {
    label: 'Email address',
    required: true,
  },
};
```

---

## Story with Custom Render

For complex interactions, use a custom render function:

```jsx
import { useState } from 'react';
import { MyComponent } from '../playbook-components';

export default {
  title: 'Inputs/MyComponent',
  component: MyComponent,
};

// Simple story (uses component directly)
export const Default = {
  args: { label: 'Name' },
};

// Custom story with state and interactions
export const Interactive = {
  render: function RenderMyComponentInteractive() {
    const [value, setValue] = useState('');

    return (
      <div>
        <MyComponent
          label="Enter text"
          value={value}
          onChange={(e) => setValue(e.target.value)}
        />
        <p style={{ marginTop: '10px' }}>
          You entered: <strong>{value}</strong>
        </p>
      </div>
    );
  },
};
```

---

## Storybook Categories Explained

### Inputs

Components for user input: buttons, text fields, selects, checkboxes.

```jsx
export default {
  title: 'Inputs/Button',  // Location in sidebar
  component: Button,
};
```

### DataDisplay

Components for showing information: tables, chips, avatars, badges.

```jsx
export default {
  title: 'DataDisplay/DataGrid',
  component: DataGrid,
};
```

### Feedback

Components for notifications and confirmations: alerts, modals, toasts.

```jsx
export default {
  title: 'Feedback/ConfirmationModal',
  component: ConfirmationModal,
};
```

### Surfaces

Containers and layout: cards, panels, accordions.

```jsx
export default {
  title: 'Surfaces/Card',
  component: Card,
};
```

### Navigation

Components for navigation: menus, drawers, tabs, breadcrumbs.

```jsx
export default {
  title: 'Navigation/TabBar',
  component: TabBar,
};
```

### Layout

Layout helpers: grid, stack, box, container.

```jsx
export default {
  title: 'Layout/Grid',
  component: Grid,
};
```

---

## Complete Example

**`src/stories/Button.stories.js`**

```jsx
import { Button } from '../playbook-components';
import { PlusOutlined } from '@mui/icons-material';

export default {
  title: 'Inputs/Button',
  component: Button,
  argTypes: {
    variant: {
      control: false,  // Don't allow changing (it's "contained" only)
    },
    size: {
      control: 'select',
      options: ['small', 'medium', 'large'],
      description: 'Button size',
    },
    color: {
      control: 'select',
      options: ['primary', 'error', 'success', 'warning'],
      description: 'Button color',
    },
    disabled: {
      control: 'boolean',
      description: 'Disable button',
    },
    fullWidth: {
      control: 'boolean',
      description: 'Take full width',
    },
  },
};

export const Default = {
  args: {
    children: 'Click me',
    size: 'small',
  },
};

export const Small = {
  args: {
    children: 'Small button',
    size: 'small',
  },
};

export const Medium = {
  args: {
    children: 'Medium button',
    size: 'medium',
  },
};

export const Large = {
  args: {
    children: 'Large button',
    size: 'large',
  },
};

export const PrimaryColor = {
  args: {
    children: 'Primary action',
    color: 'primary',
  },
};

export const ErrorColor = {
  args: {
    children: 'Delete',
    color: 'error',
  },
};

export const SuccessColor = {
  args: {
    children: 'Confirm',
    color: 'success',
  },
};

export const Disabled = {
  args: {
    children: 'Disabled button',
    disabled: true,
  },
};

export const FullWidth = {
  args: {
    children: 'Full width button',
    fullWidth: true,
  },
};

export const WithIcon = {
  args: {
    children: 'Add athlete',
    startIcon: <PlusOutlined />,
  },
};
```

---

## Viewing Stories

### Start Storybook

```bash
npm run storybook
```

Opens http://localhost:6006 in your browser.

### Navigate Stories

- **Sidebar**: Click to view different stories
- **Canvas**: Main area showing the component
- **Docs**: Tab showing prop documentation and usage
- **Controls**: Interactive props (if `argTypes` are set)
- **Actions**: Shows component events/interactions

---

## Tips for Good Stories

### 1. Test Real Scenarios

Include stories for common use cases:

```jsx
// Default use case
export const Default = { args: { label: 'Input', required: false } };

// Required field
export const Required = { args: { label: 'Email', required: true } };

// Error state
export const WithError = { args: { label: 'Email', error: true } };

// Disabled
export const Disabled = { args: { label: 'Input', disabled: true } };
```

### 2. Provide Clear Descriptions

```jsx
argTypes: {
  label: {
    control: 'text',
    description: 'Text displayed above the input. Required.',
  },
  error: {
    control: 'boolean',
    description: 'Show error styling and message below input.',
  },
},
```

### 3. Show Edge Cases

```jsx
// Empty/minimal
export const Minimal = { args: { label: 'Input' } };

// Long text
export const LongLabel = {
  args: { label: 'This is a very long label that might require multiple lines in the UI' },
};

// With helper text
export const WithHelper = {
  args: { label: 'Password', helperText: 'At least 8 characters' },
};
```

### 4. Use Consistent Naming

- `Default` — Default state
- `WithError` — Showing error state
- `Disabled` — Disabled state
- `Loading` — Loading state
- `Empty` — Empty/minimal data
- `LongContent` — Testing long text/content

---

## Common Patterns

### Controlled Component Story

```jsx
export const Controlled = {
  render: function Render() {
    const [value, setValue] = useState('');
    return (
      <TextField
        value={value}
        onChange={(e) => setValue(e.target.value)}
        label="Controlled input"
      />
    );
  },
};
```

### Multiple Variants Side-by-Side

```jsx
export const AllSizes = {
  render: function Render() {
    return (
      <div style={{ display: 'flex', gap: '10px' }}>
        <Button size="small">Small</Button>
        <Button size="medium">Medium</Button>
        <Button size="large">Large</Button>
      </div>
    );
  },
};
```

### With Form Context

```jsx
export const InForm = {
  render: function Render() {
    const [form, setForm] = useState({ name: '', email: '' });
    return (
      <form style={{ maxWidth: '400px' }}>
        <TextField
          label="Name"
          value={form.name}
          onChange={(e) => setForm({ ...form, name: e.target.value })}
        />
        <TextField
          label="Email"
          value={form.email}
          onChange={(e) => setForm({ ...form, email: e.target.value })}
          style={{ marginTop: '10px' }}
        />
        <Button style={{ marginTop: '10px' }}>Submit</Button>
      </form>
    );
  },
};
```

---

## Validation

Stories should automatically validate component compliance:

```bash
npm run validate-design-system
```

This checks:
- ✅ Components use correct design tokens
- ✅ Buttons use `variant="contained"`
- ✅ Icons are `*Outlined` variants
- ✅ Text is sentence case

---

## Commit

After writing stories:

```bash
git add src/stories/MyComponent.stories.js
git commit -m "Add stories for MyComponent with all use cases"
```

---

## Need More?

- **Storybook docs**: https://storybook.js.org/docs/react/writing-stories/introduction
- **Existing stories**: Check `src/stories/` for examples
- **Component patterns**: See [Creating Components](Creating-Components)
