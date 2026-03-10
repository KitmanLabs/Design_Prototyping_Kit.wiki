# Development Workflow

Daily development commands, testing, validation, and git workflow.

---

## Daily Commands

### Start the Dev Server

```bash
npm run dev
```

Opens http://localhost:3001. Files in `src/` auto-reload with hot module replacement (HMR). No manual refresh needed.

### Component Browser (Storybook)

```bash
npm run storybook
```

Opens http://localhost:6006. Best for:
- Exploring available components
- Checking component props and usage
- Viewing live component previews
- Reading code examples in the "Docs" tab

**Tip**: Keep Storybook open while developing. It's your reference guide.

### Run Tests

```bash
npm run test
```

Runs Vitest in watch mode. Tests are minimal (smoke tests only):
- Does the component render?
- Does the page route correctly?
- Do critical interactions work?

Press `w` in the test runner to toggle watch mode options (run all, run by filename, etc.).

### Check for Design System Issues

```bash
npm run validate-design-system
```

Runs **ESLint + StyleLint + custom design system checks**. Must pass before committing (enforced by pre-commit hooks).

#### Common Issues & Fixes

| Issue | Fix | Command |
|-------|-----|---------|
| All linting issues | Auto-fix most common problems | `npm run lint:fix && npm run lint:css:fix` |
| Hardcoded colors | Use CSS custom properties (`var(--color-primary)`) | See [Design Tokens](Design-Tokens) |
| Invalid button variant | Only `variant="contained"` allowed | Remove `outlined` or `text` |
| Icon variant | Only `*Outlined` icons (e.g., `DashboardOutlined`) | Import correct icon variant |
| Text casing | Sentence case only ("Add athlete", not "ADD ATHLETE") | Fix casing in jsx/tsx |

See [Validation & Linting](Validation-and-Linting) for detailed rules.

---

## Git Workflow

### Create a Feature Branch

```bash
git checkout -b feature/your-feature-name
```

Branch naming convention:
- `feature/new-component-name` — New component or feature
- `fix/issue-description` — Bug fix
- `docs/page-name` — Documentation
- `refactor/what-changed` — Code refactoring

### Make Changes & Commit

```bash
# See what changed
git status

# Stage files
git add src/components/MyComponent.jsx

# Commit with message
git commit -m "Add MyComponent with validation"
```

**Commit message format**:
- Start with verb: "Add", "Fix", "Update", "Remove", "Refactor"
- Be specific: "Add PlayerAvatar component" not "stuff"
- Keep under 50 characters for the summary

### Pre-Commit Validation

Before each commit, **pre-commit hooks automatically run**:
```bash
npm run validate-design-system
```

If it fails, the commit is blocked. Fix the issues and try again:
```bash
npm run lint:fix && npm run lint:css:fix
npm run validate-design-system  # Verify
git add .
git commit -m "Your message"
```

### Push & Create a Pull Request

```bash
# Push your branch
git push origin feature/your-feature-name

# Then create a PR on GitHub
# Title: Short summary ("Add PlayerAvatar component")
# Description: Why? What changed? Any design decisions?
```

### Code Review Process

1. Assign a reviewer (design system team member)
2. Address feedback
3. Once approved, merge to `main`

---

## Editing & Testing Workflow

### Scenario: Modify an Existing Component

1. **Open Storybook** to see current state
   ```bash
   npm run storybook
   ```

2. **Edit the component** in `src/playbook-components/Button.jsx` (or your component)

3. **Hot reload** happens automatically. Refresh Storybook to see changes.

4. **Update the story** (if needed) in `src/stories/Button.stories.js`

5. **Test** — manual in Storybook, plus:
   ```bash
   npm run test
   ```

6. **Validate** before committing
   ```bash
   npm run validate-design-system
   ```

7. **Commit**
   ```bash
   git add src/playbook-components/Button.jsx src/stories/Button.stories.js
   git commit -m "Improve Button documentation"
   ```

### Scenario: Create a New Component

See [Creating Components](Creating-Components) for the full checklist, but in brief:

1. Create component file: `src/playbook-components/MyComponent/MyComponent.jsx`
2. Create story: `src/stories/MyComponent.stories.js`
3. Export from `src/playbook-components/index.js`
4. Validate: `npm run validate-design-system`
5. Commit

### Scenario: Create a New Page

See [Creating Pages](Creating-Pages) for the full pattern, but in brief:

1. Create page file: `src/pages/MyPage.jsx`
2. Import into `src/App.jsx` and add route
3. Add data to `src/data/` if needed
4. Validate: `npm run validate-design-system`
5. Commit

---

## Design System Compliance Checklist

Before **every commit**, ensure:

- ✅ No hardcoded colors (use `var(--color-primary)`, etc.)
- ✅ Buttons use `variant="contained"` only
- ✅ Icons use `*Outlined` variants only
- ✅ Text uses sentence case only
- ✅ All components imported from Playbook first, then App, then MUI
- ✅ Data in `src/data/`, never inline
- ✅ `npm run validate-design-system` passes
- ✅ Commit message is clear and descriptive

Run this before committing:
```bash
npm run lint:fix
npm run lint:css:fix
npm run validate-design-system
npm run test
```

If all pass, you're good to commit!

---

## Useful VS Code Extensions (Optional)

- **ESLint** — Real-time linting feedback
- **StyleLint** — CSS validation
- **Prettier** — Code formatter (optional, not required)
- **Storybook** — Storybook sidebar integration
- **Thunder Client** — REST API testing (for testing backend calls)

---

## Keyboard Shortcuts in Dev Server

| Shortcut | Action |
|----------|--------|
| `r` | Restart server (if it gets stuck) |
| `u` | Show network URL (for viewing on other devices) |
| `c` | Clear console |
| `q` | Quit dev server |

---

## Keyboard Shortcuts in Storybook

| Shortcut | Action |
|----------|--------|
| `?` | Show all shortcuts |
| `d` | Toggle dark/light mode |
| `t` | Toggle theme (if configured) |
| `s` | Toggle sidebar |
| `a` | Toggle toolbar |
| `g` | Toggle grid |

---

## Performance Tips

### Dev Server Performance

- **Don't open too many tabs** — Each browser tab runs React devtools
- **Use Storybook for isolated component work** — Faster than running full app
- **Restart dev server if changes don't appear** — Press `r` in the terminal

### Build Performance

```bash
npm run build
```

Outputs size info. If build is slow:
- Check if unnecessary dependencies are imported
- Use dynamic imports for large features
- See build output for optimization suggestions

---

## Troubleshooting Common Issues

### Validation Fails After Editing

**Hardcoded color error:**
```json
{
  "error": "Hardcoded color #3B4960 found instead of design token"
}
```
Fix by using:
```jsx
color: var(--color-primary)  // Instead of #3B4960
```

**Button variant error:**
```json
{
  "error": "Button variant should be 'contained', not 'outlined'"
}
```
Fix:
```jsx
<Button variant="contained">Click me</Button>
```

**Icon variant error:**
```json
{
  "error": "Icon variant should be 'Outlined', not 'Filled'"
}
```
Fix:
```jsx
import { DashboardOutlined } from '@mui/icons-material';
```

**Text casing error:**
```json
{
  "error": "Text should be sentence case: 'Add athlete', not 'ADD ATHLETE'"
}
```
Fix:
```jsx
<Button>Add athlete</Button>  // Not "Add Athlete" or "ADD ATHLETE"
```

### Hot Reload Not Working

```bash
# Restart the dev server
npm run dev
```

### Git Hook Fails Before Commit

```bash
# Fix issues automatically
npm run lint:fix && npm run lint:css:fix

# Verify all checks pass
npm run validate-design-system

# Try committing again
git commit -m "Your message"
```

### Storybook Stories Don't Update

```bash
# Clear Storybook cache and restart
rm -rf node_modules/.storybook_cache
npm run storybook
```

---

## Need Help?

- **Linting errors?** → [Validation & Linting](Validation-and-Linting)
- **Component questions?** → [Playbook Components](Playbook-Components)
- **Design rule issues?** → [Design Rules](Design-Rules)
- **Still stuck?** → [Troubleshooting](Troubleshooting)
