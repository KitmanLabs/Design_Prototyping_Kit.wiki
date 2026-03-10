# Troubleshooting

Common issues, solutions, and FAQ.

---

## Setup & Installation

### "npm install fails with dependency errors"

**Problem**: `npm install` fails with version conflicts or missing dependencies.

**Solution**:
```bash
# Clear npm cache
npm cache clean --force

# Remove old files
rm -rf node_modules package-lock.json

# Fresh install
npm install
```

### "Node version mismatch"

**Problem**: Error mentions unsupported Node version.

**Solution**:
```bash
# Check your Node version
node --version

# Should be 16+. If not, update from https://nodejs.org/
```

### "Port 3001 already in use"

**Problem**: Dev server won't start because port is occupied.

**Solution**:
```bash
# Use a different port
npm run dev -- --port 3002

# Or kill the process using port 3001 (macOS/Linux)
lsof -i :3001
kill -9 <PID>
```

---

## Development Server

### "Dev server won't start"

**Try**:
1. Clear Vite cache: `rm -rf node_modules/.vite`
2. Restart server: `npm run dev`
3. Check for console errors in terminal

### "Page shows blank/white screen"

**Debugging**:
1. Open browser dev tools (F12)
2. Check Console tab for errors
3. Check Network tab for failed requests
4. Look at terminal output for server errors

**Likely causes**:
- Syntax error in component (check console)
- Missing data import (check file exists in `src/data/`)
- Wrong import path

### "Changes aren't reflecting in browser"

**Try**:
1. Hard refresh browser: `Cmd+Shift+R` (Mac) or `Ctrl+Shift+R` (Windows)
2. Clear browser cache
3. Restart dev server: Stop with `q`, then `npm run dev`

### "Hot reload not working"

**Solution**:
```bash
# Restart dev server
npm run dev
```

If that doesn't work:
1. Check for syntax errors in your file
2. Check that file is being watched (should be in `src/`)

---

## Components & Imports

### "Component not found / undefined"

**Problem**: `Uncaught TypeError: Cannot read property 'MyComponent' of undefined`

**Causes**:
1. **Not exported** from `index.js`
2. **Wrong import path** (relative path issue)
3. **Files not saved** before hot reload

**Fix**:
1. **Check export**: Open `src/playbook-components/index.js` or `src/components/index.js`
   ```js
   export { MyComponent } from './MyComponent';  // Should exist
   ```

2. **Check import path**:
   ```jsx
   // ✅ Correct (relative)
   import { Button } from '../playbook-components';

   // ❌ Wrong (absolute path)
   import { Button } from 'playbook-components';

   // ❌ Wrong (incorrect path)
   import { Button } from '../components/playbook-components';
   ```

3. **Save file** after making changes

### "Component doesn't appear in Storybook"

**Check**:
1. Story file exists: `src/stories/ComponentName.stories.js`
2. Story imports correct component: `import { MyComponent } from '../playbook-components'`
3. Default export has a `component` property
4. Restart Storybook: Stop, then `npm run storybook`

---

## Linting & Validation

### "Validation fails with color error"

**Error**:
```
Hardcoded color #3B4960 found. Use var(--color-primary) instead.
```

**Fix**:
```jsx
// ❌ Wrong
<div style={{ color: '#3B4960' }}>Text</div>

// ✅ Correct
<div style={{ color: 'var(--color-primary)' }}>Text</div>
```

See [Design Tokens](Design-Tokens) for all available colors.

### "Validation fails with button variant error"

**Error**:
```
Button variant 'outlined' not allowed. Use variant="contained" only.
```

**Fix**:
```jsx
// ❌ Wrong
<Button variant="outlined">Click</Button>

// ✅ Correct
<Button variant="contained">Click</Button>
```

### "Validation fails with icon error"

**Error**:
```
Icon 'Dashboard' (Filled) not allowed. Use 'DashboardOutlined' instead.
```

**Fix**:
```jsx
// ❌ Wrong
import { Dashboard } from '@mui/icons-material';

// ✅ Correct
import { DashboardOutlined } from '@mui/icons-material';
<DashboardOutlined />
```

### "Validation fails with text casing error"

**Error**:
```
Text 'ADD ATHLETE' should be sentence case. Use 'Add athlete' instead.
```

**Fix**:
```jsx
// ❌ Wrong
<Button>ADD ATHLETE</Button>
<h2>Add Athlete</h2>

// ✅ Correct
<Button>Add athlete</Button>
<h2>Add athlete</h2>
```

### "Auto-fix doesn't work for my error"

**Try**:
1. Read the error message carefully
2. Manually apply the fix
3. Run validation again
4. Some errors (like text casing) must be manually fixed

### "Validation passes locally but fails in CI"

**Cause**: Different tool versions between local and CI environment.

**Fix**:
```bash
# Update local tools to match CI
npm install

# Commit the updated package-lock.json
git add package-lock.json
git commit -m "Update dependencies"
```

---

## Storybook

### "Storybook won't start"

**Try**:
```bash
# Clear cache
rm -rf node_modules/.storybook_cache

# Restart
npm run storybook
```

### "Storybook shows wrong component"

**Check**:
1. Story file has correct import: `import { MyComponent } from '../playbook-components'`
2. Story `title` is correct: `title: 'Inputs/MyComponent'`
3. Tale file name is correct: `MyComponent.stories.js`

### "Props don't show in Storybook"

**Check** story file has `argTypes`:
```jsx
export default {
  title: 'Inputs/Button',
  component: Button,
  argTypes: {
    label: { control: 'text' },
    disabled: { control: 'boolean' },
  },
};
```

---

## Styling & CSS

### "Styles aren't applying"

**Check**:
1. CSS file is imported: `import './Component.css'`
2. Class name matches in HTML: `className="card-style"`
3. CSS selector is correct: `.card-style { ... }`
4. No typos in class name

### "MUI default styles override my styles"

**Use** `sx` prop for specificity:
```jsx
// Lower specificity (may be overridden)
<Button style={{ color: 'var(--color-primary)' }}>Click</Button>

// Higher specificity (takes precedence)
<Button sx={{ color: 'var(--color-primary)' }}>Click</Button>
```

---

## Routing & Pages

### "Page doesn't load / shows 404"

**Check**:
1. Route added to `src/App.jsx`
   ```jsx
   <Route path="/athletes" element={<AthletesPage />} />
   ```

2. Page component exported from file
   ```jsx
   export const AthletesPage = () => { ... }
   ```

3. URL matches route path exactly

### "Navigation doesn't navigate"

**Check**:
1. Link path matches route: `<Link to="/athletes">`
2. Route exists in `App.jsx`
3. Using React Router Link component (not `<a>` tag)

---

## Data & State

### "Data doesn't display"

**Debugging**:
1. **Check data exists**: `console.log(data)` in browser dev tools
2. **Check component receives data**: Is it passed as prop?
3. **Check rendering**: Is component mapping over data correctly?

**Fix**:
```jsx
// Make sure data is passed as prop
<DataGrid rows={athletes} columns={columns} />

// Check component receives it
export const DataDisplay = ({ rows }) => {
  return rows?.map(row => ...)  // Use optional chaining
}
```

### "Props undefined in component"

**Check**:
1. Parent component passes the prop: `<Child data={myData} />`
2. Child component receives it in params: `export const Child = ({ data }) => ...`
3. Prop name matches exactly (case-sensitive)

---

## Build & Production

### "Build fails"

**Check**:
1. Validation passes: `npm run validate-design-system`
2. No syntax errors: Run `npm run lint` to check
3. Terminal output for specific error message

**Try**:
```bash
npm run clean  # If available
npm run build
```

### "Build output is huge"

**Likely causes**:
- Unused dependencies imported
- Large libraries not tree-shaken
- Images not optimized

**Fix**:
- Remove unused imports
- Use dynamic imports for large features
- Optimize images before adding

---

## Git & Commits

### "Commit blocked by pre-commit hook"

**Cause**: `npm run validate-design-system` failed.

**Fix**:
```bash
# Auto-fix what you can
npm run lint:fix && npm run lint:css:fix

# Manually fix remaining issues
npm run validate-design-system

# Commit again
git commit -m "Your message"
```

### "Can't push to repository"

**Check**:
1. You're on correct branch
2. Origin is configured: `git remote -v`
3. You have push permissions
4. All commits are valid

**Try**:
```bash
# Pull latest changes first
git pull

# Then push
git push
```

---

## Performance

### "App is slow"

**Check**:
1. Dev server is running (vs production build)
2. Not too many browser tabs open
3. No infinite loops in components
4. No large bundled libraries

**Optimize**:
```bash
# Production build will be much faster
npm run build
npm run preview
```

### "Storybook is slow**

**Try**:
```bash
# Clear cache
rm -rf node_modules/.storybook_cache
npm cache clean --force

# Restart
npm run storybook
```

---

## Getting Help

### Before asking for help:

1. **Check the error message** — It often tells you exactly what's wrong
2. **Search this wiki** — Most issues are documented
3. **Check console** — Browser dev tools (F12) show JavaScript errors
4. **Try restarting** — Kill dev server and restart
5. **Clear cache** — `npm cache clean --force`, `rm -rf node_modules/.vite`

### Resources:

- **Design system questions**: See [Design Rules](Design-Rules) or [Design Tokens](Design-Tokens)
- **Component questions**: See [Playbook Components](Playbook-Components) or [Component Priority](Component-Priority)
- **Linting questions**: See [Validation & Linting](Validation-and-Linting)
- **Creating components**: See [Creating Components](Creating-Components)
- **Creating pages**: See [Creating Pages](Creating-Pages)

### Still stuck?

1. Take a screenshot of the error
2. Note the file name and line number
3. Describe what you were trying to do
4. Share with team members for help

---

## FAQ

**Q: Can I use hardcoded colors?**  
A: No. Use design tokens from [Design Tokens](Design-Tokens). Eslint will block you.

**Q: Can I use `variant="outlined"` buttons?**  
A: No. Only `variant="contained"` allowed. The linter will catch this.

**Q: Can I import from MUI directly?**  
A: Yes, but only as a fallback. Check [Component Priority](Component-Priority) first.

**Q: How do I create a new component?**  
A: Follow [Creating Components](Creating-Components).

**Q: How do I create a new page?**  
A: Follow [Creating Pages](Creating-Pages).

**Q: How do I run tests?**  
A: `npm run test`

**Q: How do I validate my changes?**  
A: `npm run validate-design-system`

**Q: Can I commit if validation fails?**  
A: No. Pre-commit hooks will block it.

**Q: How do I fix validation errors automatically?**  
A: `npm run lint:fix && npm run lint:css:fix`

**Q: Where do I put mock data?**  
A: In `src/data/` — never inline in components.

**Q: How do I check Storybook?**  
A: `npm run storybook` then visit http://localhost:6006

**Q: How do I sync with Figma?**  
A: `npm run figma:publish` (requires config setup)

---

## Still Stuck?

Re-read the relevant section of this wiki:
- Setup issues → [Getting Started](Getting-Started)
- Component issues → [Creating Components](Creating-Components)
- Style issues → [Design Tokens](Design-Tokens)
- Linting issues → [Validation & Linting](Validation-and-Linting)
- Page issues → [Creating Pages](Creating-Pages)
