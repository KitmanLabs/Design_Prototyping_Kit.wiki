# Creating Pages

Step-by-step guide to creating a new page or full-page view in the design system.

---

## Quick Checklist

Before starting, think about:
- **Route path**: Where does this page live? (`/athletes`, `/messaging`, etc.)
- **Layout**: Does it use `LayoutWithMainNav` (sidebar) or custom layout?
- **Data**: Where does the data come from? (Mock data in `src/data/` or API)
- **Components**: Which playbook/app components do I need?

---

## Page Structure

```
src/pages/
├── PageName.jsx                # Page component
└── (optional) PageName/
    ├── components/             # Page-specific components
    ├── hooks/                  # Page-specific hooks
    └── data.js                 # Page-specific mock data
```

---

## Step 1: Create the Page File

**`src/pages/MyPage.jsx`**

```jsx
import React, { useState } from 'react';
import { LayoutWithMainNav } from '../components';
import { Button, DataGrid } from '../playbook-components';
import { myData } from '../data/myData';

/**
 * MyPage - Brief description of the page
 *
 * Shows [what this page displays].
 * Allows users to [what actions are possible].
 */
export const MyPage = () => {
  const [data, setData] = useState(myData);
  const [openDialog, setOpenDialog] = useState(false);

  const handleAddItem = () => {
    setOpenDialog(true);
  };

  const handleDelete = (id) => {
    setData(prev => prev.filter(item => item.id !== id));
  };

  return (
    <LayoutWithMainNav>
      <div style={{ padding: 'var(--spacing-md)' }}>
        <h1>My Page Title</h1>

        <div style={{ marginBottom: 'var(--spacing-md)' }}>
          <Button onClick={handleAddItem}>Add item</Button>
        </div>

        <DataGrid
          rows={data}
          columns={[
            { field: 'id', headerName: 'ID' },
            { field: 'name', headerName: 'Name' },
          ]}
          onDelete={handleDelete}
        />
      </div>
    </LayoutWithMainNav>
  );
};
```

---

## Step 2: Add Route to App

**`src/App.jsx`** - Add your route

```jsx
import { MyPage } from './pages/MyPage';

export const App = () => {
  return (
    <Routes>
      {/* Existing routes */}
      <Route path="/athletes" element={<AthletesPage />} />
      <Route path="/calendar" element={<CalendarPage />} />

      {/* Your new route */}
      <Route path="/my-page" element={<MyPage />} />
    </Routes>
  );
};
```

---

## Step 3: Add Mock Data (if needed)

If the page displays data, add it to `src/data/`:

**`src/data/myData.js`**

```jsx
export const myData = [
  { id: 1, name: 'Item 1', status: 'active' },
  { id: 2, name: 'Item 2', status: 'inactive' },
  { id: 3, name: 'Item 3', status: 'active' },
];
```

---

## Step 4: Use Correct Layout

### Option A: With Navigation Sidebar

Use `LayoutWithMainNav` (most common):

```jsx
import { LayoutWithMainNav } from '../components';

export const MyPage = () => (
  <LayoutWithMainNav>
    {/* Your page content */}
  </LayoutWithMainNav>
);
```

### Option B: Custom Layout

Create a custom layout for special pages:

```jsx
import { Container } from '@mui/material';

export const MyPage = () => (
  <Container maxWidth="lg">
    <div style={{ padding: 'var(--spacing-md)' }}>
      {/* Your page content */}
    </div>
  </Container>
);
```

---

## Step 5: Add Navigation Link

If the page should appear in the main navigation, update `MainNavigation`:

**`src/components/MainNavigation.jsx`**

```jsx
const navigationItems = [
  {
    label: 'Athletes',
    icon: PeopleOutlined,
    path: '/athletes',
  },
  {
    label: 'My page',  // New item
    icon: MyPageIconOutlined,
    path: '/my-page',
  },
];
```

---

## Step 6: Test the Page

### 1. Start dev server

```bash
npm run dev
```

### 2. Visit your route

Navigate to `http://localhost:3001/my-page`

### 3. Test functionality

- Can you interact with components?
- Do buttons work?
- Does data display correctly?

---

## Page Patterns

### List/Table Page

```jsx
import { LayoutWithMainNav } from '../components';
import { Button, DataGrid } from '../playbook-components';

export const AthletesPage = () => {
  const [athletes, setAthletes] = useState(athleteData);

  const handleAdd = () => {
    // Open form or dialog
  };

  const handleDelete = (id) => {
    setAthletes(prev => prev.filter(a => a.id !== id));
  };

  return (
    <LayoutWithMainNav>
      <Button onClick={handleAdd}>Add athlete</Button>
      <DataGrid
        rows={athletes}
        columns={athleteColumns}
        onDelete={handleDelete}
      />
    </LayoutWithMainNav>
  );
};
```

### Form Page

```jsx
import { useState } from 'react';
import { LayoutWithMainNav } from '../components';
import { Button, TextField, SelectWrapper } from '../playbook-components';

export const AddAthletePage = () => {
  const [form, setForm] = useState({ name: '', team: '' });

  const handleChange = (field, value) => {
    setForm(prev => ({ ...prev, [field]: value }));
  };

  const handleSubmit = () => {
    // Submit form
  };

  return (
    <LayoutWithMainNav>
      <div style={{ maxWidth: '600px' }}>
        <h1>Add athlete</h1>
        <TextField
          label="Name"
          value={form.name}
          onChange={(e) => handleChange('name', e.target.value)}
        />
        <SelectWrapper
          label="Team"
          value={form.team}
          onChange={(v) => handleChange('team', v)}
          options={teamOptions}
        />
        <Button onClick={handleSubmit}>Save</Button>
      </div>
    </LayoutWithMainNav>
  );
};
```

### Detail Page

```jsx
import { useState, useEffect } from 'react';
import { useParams } from 'react-router-dom';
import { LayoutWithMainNav, Card } from '../components';
import { Button, Drawer } from '../playbook-components';

export const AthletePage = () => {
  const { id } = useParams();
  const [athlete, setAthlete] = useState(null);
  const [openEdit, setOpenEdit] = useState(false);

  useEffect(() => {
    // Load athlete by ID
    const data = athleteData.find(a => a.id === parseInt(id));
    setAthlete(data);
  }, [id]);

  if (!athlete) return <div>Loading...</div>;

  return (
    <LayoutWithMainNav>
      <Card>
        <h1>{athlete.name}</h1>
        <p>Team: {athlete.team}</p>
        <p>Position: {athlete.position}</p>
        <Button onClick={() => setOpenEdit(true)}>Edit</Button>
      </Card>

      <Drawer
        open={openEdit}
        onClose={() => setOpenEdit(false)}
        title="Edit athlete"
      >
        {/* Edit form */}
      </Drawer>
    </LayoutWithMainNav>
  );
};
```

### Dashboard Page

```jsx
import { LayoutWithMainNav, Card } from '../components';
import { Button, DataGrid } from '../playbook-components';

export const DashboardPage = () => (
  <LayoutWithMainNav>
    <div style={{ display: 'grid', gridTemplateColumns: '1fr 1fr', gap: 'var(--spacing-md)' }}>
      <Card>
        <h2>Stat 1</h2>
        <p>42</p>
      </Card>

      <Card>
        <h2>Stat 2</h2>
        <p>156</p>
      </Card>

      <Card style={{ gridColumn: '1 / -1' }}>
        <h2>Recent activities</h2>
        <DataGrid rows={recentData} />
      </Card>
    </div>
  </LayoutWithMainNav>
);
```

---

## Page Checklist

Before committing a page:

- ✅ **Route added** to `src/App.jsx`
- ✅ **Mock data** in `src/data/` (if needed)
- ✅ **Uses correct layout** (`LayoutWithMainNav` or custom)
- ✅ **Components imported** correctly (Tier 1 → 2 → MUI)
- ✅ **No hardcoded colors** (use design tokens only)
- ✅ **Text is sentence case** ("Add athlete", not "ADD ATHLETE")
- ✅ **No console errors** when visiting the page
- ✅ **Mobile responsive** (test on small screens)
- ✅ **Validation passes**: `npm run validate-design-system`
- ✅ **Navigation updated** (if page should appear in nav)
- ✅ **Story/documentation** created (optional, for page previews)

---

## Styling Pages

### Using Design Tokens

```jsx
<div style={{
  padding: 'var(--spacing-lg)',
  backgroundColor: 'var(--color-bg-primary)',
  color: 'var(--color-text-primary)',
}}>
  Content
</div>
```

### Using MUI Box

```jsx
import { Box } from '@mui/material';

<Box sx={{
  padding: 'var(--spacing-lg)',
  backgroundColor: 'var(--color-bg-primary)',
  display: 'grid',
  gridTemplateColumns: '1fr 1fr',
  gap: 'var(--spacing-md)'
}}>
  Content
</Box>
```

### Using CSS Files (Optional)

Create a CSS file for complex styling:

**`src/pages/MyPage.css`**

```css
.my-page {
  padding: var(--spacing-lg);
  background-color: var(--color-bg-primary);
}

.my-page-header {
  font-size: var(--font-size-2xl);
  font-weight: var(--font-weight-bold);
  color: var(--color-text-primary);
  margin-bottom: var(--spacing-md);
}

.my-page-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: var(--spacing-md);
}
```

Then import and use:

```jsx
import './MyPage.css';

export const MyPage = () => (
  <div className="my-page">
    <h1 className="my-page-header">Title</h1>
    <div className="my-page-grid">
      {/* Cards */}
    </div>
  </div>
);
```

---

## Validation

Before committing:

```bash
npm run validate-design-system
npm run test
npm run lint:fix
```

All should pass.

---

## Commit

```bash
git add src/pages/MyPage.jsx src/App.jsx src/data/myData.js src/components/MainNavigation.jsx
git commit -m "Add MyPage with athletes list"
```

---

## Troubleshooting

### "Page doesn't appear in navigation"

Check `src/components/MainNavigation.jsx` — did you add the route?

### "Validation fails with color error"

Replace hardcoded colors with `var(--color-xxx)` from [Design Tokens](Design-Tokens).

### "Page has layout/spacing issues"

Use `var(--spacing-md)`, `var(--spacing-lg)`, not hardcoded pixel values.

### "Component doesn't render"

Check browser console for errors. Common issues:
- Missing import
- Typo in component name
- Component not exported from `index.js`

---

See [Creating Components](Creating-Components) for component-specific guidance.
