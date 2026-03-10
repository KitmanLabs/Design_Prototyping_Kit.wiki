# Component Priority

Understanding which components to use and when. The design system follows a **three-tier import hierarchy**.

---

## The Three Tiers

Always import components in this order:

### Tier 1: Playbook Components (First Choice)

**What**: Custom Material-UI wrappers that enforce design system rules. These are pre-configured with correct props.

**Where**: `src/playbook-components` → exported from `src/playbook-components/index.js`

**Import**:
```jsx
import { Button, TextField, Select, Drawer, Toasts } from '../playbook-components';
```

**Examples**: Button, TextField, SelectWrapper, DatePicker, DataGrid, ConfirmationModal, Chip, Autocomplete, TabBar, Toasts, FileDropzone

**Why**: These components have design tokens, validation, and correct defaults baked in. They guarantee compliance.

### Tier 2: App Components (Second Choice)

**What**: Application-level composite components built from playbook components. Business logic and specific UI needs.

**Where**: `src/components` → exported from `src/components/index.js`

**Import**:
```jsx
import { Card, Icon, PlayerAvatar, StatusChip, LogoImage } from '../components';
```

**Examples**: Card, Icon, PlayerAvatar, StatusChip, MainNavigation, LayoutWithMainNav, AthleteDataGrid, EventTooltip

**Why**: These are reusable across the app and follow design system rules.

### Tier 3: MUI Fallback (Last Resort)

**What**: Generic Material-UI components. Use only when Tier 1 and Tier 2 have no equivalent.

**Where**: Direct import from `@mui/material`

**Import**:
```jsx
import { Tooltip, CircularProgress, Menu } from '@mui/material';
```

**When**: Use MUI directly only for:
- Generic components with no playbook equivalent (Tooltip, CircularProgress)
- Components where the playbook version adds no value

**Why**: Direct MUI imports bypass design system enforcement. Only use as a fallback.

---

## Import Examples

### ❌ Wrong

```jsx
// Wrong: MUI Button doesn't enforce design system rules
import { Button } from '@mui/material';

// Wrong: TextField without design system wrapping
import { TextField } from '@mui/material';

// Wrong: Chip without customization
import { Chip } from '@mui/material';

export const MyComponent = () => (
  <>
    <Button variant="outlined">Not allowed variant</Button>
    <TextField variant="outlined" />
    <Chip size="large" />
  </>
);
```

### ✅ Correct

```jsx
// Right: Playbook components first
import { Button, TextField, Chip } from '../playbook-components';

// Right: App components
import { Card, PlayerAvatar } from '../components';

// Right: MUI fallback only when needed
import { Tooltip } from '@mui/material';

export const MyComponent = () => (
  <Tooltip title="Help text">
    <Card>
      <PlayerAvatar name="John Smith" />
      <Button onClick={handleClick}>Add athlete</Button>
      <TextField size="small" label="Name" />
      <Chip label="Active" color="success" />
    </Card>
  </Tooltip>
);
```

---

## Component Categories

### Input Components

| Component | Tier | Purpose |
|-----------|------|---------|
| `Button` | 1️⃣ | Primary CTA, actions |
| `TextField` | 1️⃣ | Text input, search |
| `SelectWrapper` / `DummySelect` | 1️⃣ | Dropdown selection |
| `Autocomplete` / `LazyAutocomplete` | 1️⃣ | Searchable dropdown |
| `Checkbox` | 1️⃣ | Boolean toggle |
| `RadioGroup` | 1️⃣ | Exclusive selection |
| `Switch` | 1️⃣ | Boolean toggle |
| `RichTextEditor` | 1️⃣ | Rich text editing |
| `FileDropzone` / `FileUploads` | 1️⃣ | File upload |
| `FavoriteCheckbox` | 1️⃣ | Favorite toggle |
| `AvailabilityLabel` | 1️⃣ | Availability status |

### Data Display

| Component | Tier | Purpose |
|-----------|------|---------|
| `DataGrid` | 1️⃣ | Standard table |
| `DataGridPremium` | 1️⃣ | Advanced table |
| `Chip` | 1️⃣ | Badges, tags, pills |
| `Card` | 2️⃣ | Container, card layout |
| `Typography` | 3️⃣ | Text, headings (MUI) |
| `Avatar` | 3️⃣ | User image (MUI) |
| `PlayerAvatar` | 2️⃣ | Athlete image + info |
| `StatusChip` | 2️⃣ | Status badge |
| `Divider` | 3️⃣ | Visual separator |

### Feedback

| Component | Tier | Purpose |
|-----------|------|---------|
| `Toasts` | 1️⃣ | Success/error notifications |
| `ConfirmationModal` | 1️⃣ | Confirm deletion/action |
| `Alert` | 3️⃣ | Warning/success/error message |
| `Snackbar` | 3️⃣ | Temporary notification |
| `Dialog` | 3️⃣ | Modal dialog |

### Navigation

| Component | Tier | Purpose |
|-----------|------|---------|
| `TabBar` | 1️⃣ | Tab navigation |
| `Drawer` | 1️⃣ | Side panel navigation |
| `MainNavigation` | 2️⃣ | App-level left sidebar |
| `AppBar` | 3️⃣ | Top bar (MUI) |
| `Menu` | 3️⃣ | Dropdown menu |
| `Breadcrumbs` | 3️⃣ | Navigation path |

### Date & Time

| Component | Tier | Purpose |
|-----------|------|---------|
| `DatePicker` | 1️⃣ | Single date selection |
| `DatePickerWrapper` | 1️⃣ | Wrapped date picker |
| `DateRangePicker` | 1️⃣ | Date range selection |
| `TimePicker` | 3️⃣ | Time selection (MUI) |

### Layout

| Component | Tier | Purpose |
|-----------|------|---------|
| `LayoutWithMainNav` | 2️⃣ | App layout with sidebar |
| `Container` | 3️⃣ | Width-constrained wrapper |
| `Grid` | 3️⃣ | 12-column grid layout |
| `Box` | 3️⃣ | Generic div with styling |
| `Stack` | 3️⃣ | Flex column/row container |

---

## Decision Tree: Which Component?

```
Need a button?
├─ Yes → Use <Button /> from playbook-components
│
Need a text input?
├─ Yes → Use <TextField /> from playbook-components
│
Need a dropdown?
├─ Yes → Use <SelectWrapper /> or <DummySelect /> from playbook-components
│
Need to display a table?
├─ Yes → Use <DataGrid /> from playbook-components
│
Need to display an avatar?
├─ Yes → Is it an athlete/player?
│   ├─ Yes → Use <PlayerAvatar /> from app components
│   └─ No → Use MUI <Avatar /> as fallback
│
Need a tooltip/help text?
├─ Yes → Use <Tooltip /> from MUI (no playbook equivalent)
│
Need a card/container?
├─ Yes → Use <Card /> from app components
│
Need a success/error notification?
├─ Yes → Use <Toasts /> from playbook-components
│
Need to confirm an action?
├─ Yes → Use <ConfirmationModal /> from playbook-components
│
Not found in tiers 1-2?
└─ Check MUI documentation for remaining components
```

---

## Common Imports (Copy-Paste Ready)

### Minimal Button Example

```jsx
import { Button } from '../playbook-components';

export const MyComponent = () => (
  <Button onClick={handleClick}>Add athlete</Button>
);
```

### Form with Multiple Inputs

```jsx
import { Button, TextField, SelectWrapper } from '../playbook-components';

export const AthleteForm = () => (
  <>
    <TextField variant="filled" size="small" label="Name" />
    <SelectWrapper options={teams} label="Team" />
    <Button variant="contained">Save</Button>
  </>
);
```

### Data Display with Card

```jsx
import { Card } from '../components';
import { DataGrid } from '../playbook-components';

export const AthletesPage = () => (
  <Card>
    <DataGrid rows={athletes} />
  </Card>
);
```

### Navigation Layout

```jsx
import { LayoutWithMainNav } from '../components';
import { Button } from '../playbook-components';

export const AthletesPage = () => (
  <LayoutWithMainNav>
    <Button>Create athlete</Button>
    {/* Content */}
  </LayoutWithMainNav>
);
```

### Complex Page

```jsx
import { LayoutWithMainNav, Card, PlayerAvatar } from '../components';
import {
  Button,
  TextField,
  DataGrid,
  ConfirmationModal,
  Toasts,
} from '../playbook-components';
import { Menu } from '@mui/material'; // MUI fallback

export const AthletesPage = () => (
  <LayoutWithMainNav>
    <Card>
      <Button>Add athlete</Button>
      <DataGrid rows={athletes} />
      <ConfirmationModal
        open={openDelete}
        onConfirm={handleDelete}
        title="Delete athlete?"
      />
      <Toasts />
    </Card>
  </LayoutWithMainNav>
);
```

---

## MUI Direct Imports (When Tier 1-2 Not Available)

These are safe to use directly from MUI:

```jsx
// Safe MUI fallback components
import {
  Tooltip,           // Help text
  CircularProgress,  // Loading spinner
  LinearProgress,    // Progress bar
  Skeleton,          // Placeholder loading
  Divider,           // Visual separator
  Menu,              // Dropdown menu
  MenuItem,          // Menu item
  Popover,           // Floating popover
  Accordion,         // Collapsible content
  Stepper,           // Step indicator
  Breadcrumbs,       // Navigation path
} from '@mui/material';

export const MyComponent = () => (
  <>
    <Tooltip title="Help">
      <div>Hover me</div>
    </Tooltip>
    <CircularProgress />
    <Divider />
  </>
);
```

---

## Prop Requirements by Tier

### Tier 1: Playbook Components

Playbook components come pre-configured. You usually just need:

```jsx
// Button
<Button>Click me</Button>  // Variant, size already set

// TextField
<TextField label="Name" />  // Variant, size already set

// Select
<SelectWrapper options={items} label="Choose" />  // Variant already set
```

### Tier 2: App Components

App components are composites, use as-is:

```jsx
<Card>Content</Card>
<PlayerAvatar name="John" />
<StatusChip severity="success" />
```

### Tier 3: MUI Fallback

Standard MUI props apply:

```jsx
<Tooltip title="Help">Text</Tooltip>
<CircularProgress size={40} />
```

---

## Verification

After writing imports, run:

```bash
npm run validate-design-system
```

This checks that:
- ✅ You're not importing components that have playbook equivalents from MUI
- ✅ Buttons use correct props
- ✅ No hardcoded colors in component usage
- ✅ Icons are Outlined variants

---

## Quick Reference: "Should I use this component?"

| Question | Answer | Component |
|----------|--------|-----------|
| Is it a button? | Yes | Use `Button` from playbook |
| Is it a dropdown? | Yes | Use `SelectWrapper` from playbook |
| Is it a data table? | Yes | Use `DataGrid` from playbook |
| Is it a success message? | Yes | Use `Toasts` from playbook |
| Is it an athlete avatar? | Yes | Use `PlayerAvatar` from app |
| Is it a generic container? | Yes | Use `Card` from app |
| Is it something else? | Yes | Use MUI component |

---

**Still unsure?** Check [Playbook Components](Playbook-Components) catalog or run Storybook (`npm run storybook`) to see components in action.
