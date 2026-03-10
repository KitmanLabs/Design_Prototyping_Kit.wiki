# Getting Started

Get up and running with the Design Prototyping Kit in 5 minutes.

---

## Prerequisites

- **Node.js** 16+ (check with `node --version`)
- **npm** 8+ (check with `npm --version`)
- **Git** for version control
- A code editor (VS Code recommended, includes pre-built design system tasks)

---

## Installation

### 1. Use This Template

This is a **template repository**. Create your own copy:

1. Go to https://github.com/KitmanLabs/Design_Prototyping_Kit
2. Click **"Use this template"** → **"Create a new repository""
3. Name your repo and click **"Create repository from template""
4. Clone your new repo locally:

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git
cd YOUR-REPO-NAME
```

### 2. Install Dependencies

```bash
npm install
```

This installs:
- **React 18** + Vite 7 for fast development
- **Material-UI 5** + Emotion for components and styling
- **Custom design system plugins** (ESLint & StyleLint)
- **Storybook 9** for component documentation
- **Testing tools** (Vitest, React Testing Library)

### 3. Verify Installation

```bash
npm run validate-design-system
```

Should complete without errors. This checks:
- ESLint rules pass
- StyleLint rules pass
- No hardcoded colors, invalid button variants, non-Outlined icons, or non-sentence-case text

---

## Running the Dev Server

```bash
npm run dev
```

Open **http://localhost:3001** in your browser. The page will reload as you edit files.

**Note**: Vite watches `src/` for changes and hot-reloads automatically.

---

## Exploring Components with Storybook

```bash
npm run storybook
```

Opens **http://localhost:6006** with an interactive component browser showing:
- All 63+ Storybook stories
- Props documentation for each component
- Live component previews
- Code examples

This is the **best way to explore** what components are available and how to use them.

---

## Running Tests

```bash
npm run test
```

Runs unit tests with Vitest. Tests are minimal and focused on smoke tests (does it render? does navigation work?).

---

## Validation & Linting

### Check for Issues

```bash
npm run lint                # ESLint (JS/JSX)
npm run lint:css            # StyleLint (CSS)
npm run validate-design-system  # Full design system check
```

### Auto-Fix Issues

```bash
npm run lint:fix            # Auto-fix ESLint issues
npm run lint:css:fix        # Auto-fix StyleLint issues
```

**Pre-commit hooks** automatically run `npm run validate-design-system` before every commit, so issues are caught early.

---

## Building for Production

```bash
npm run build
```

Outputs optimized, minified code to `dist/`. The build process:
- Strips Flow types (custom `strip-flow.js` script)
- Minifies JavaScript
- Optimizes CSS
- Generates source maps

Preview the build locally with:
```bash
npm run preview
```

---

## Project Structure Overview

```
src/
├── components/              # App-level UI (Button, Card, PlayerAvatar, etc.)
├── playbook-components/     # Design system components (edit here)
├── playbook-components-build/  # Auto-generated (never edit)
├── pages/                   # Full-page views (Athletes, Calendar, Messaging, etc.)
├── data/                    # Mock data, constants, form templates
├── styles/                  # Design tokens, global styles
├── utils/                   # Shared utilities
└── main.jsx                 # App entry point
```

See [Project Structure](Project-Structure) for full architecture documentation.

---

## Common First Tasks

| Task | Command/Resource |
|------|------------------|
| **See what components exist** | `npm run storybook` → Browse stories |
| **Understand design rules** | [Design Rules](Design-Rules) article |
| **Create a new component** | [Creating Components](Creating-Components) guide |
| **Create a new page** | [Creating Pages](Creating-Pages) guide |
| **Debug a linting error** | [Validation & Linting](Validation-and-Linting) guide |
| **Check design tokens (colors, spacing, etc.)** | [Design Tokens](Design-Tokens) reference |

---

## Next Steps

1. **Explore the codebase** — Spend 10 minutes looking at `src/components/` and `src/playbook-components/`
2. **Run Storybook** — Get a visual tour of available components
3. **Read [Component Priority](Component-Priority)** — Understand which components to import
4. **Review [Design Rules](Design-Rules)** — Know the constraints before writing code
5. **Check out [Development Workflow](Development-Workflow)** — Daily commands and git workflow

---

## Troubleshooting

### "Port 3001 is already in use"

Kill the process or use a different port:
```bash
npm run dev -- --port 3002
```

### "node_modules not found"

Reinstall dependencies:
```bash
rm -rf node_modules package-lock.json
npm install
```

### "npm run validate-design-system fails"

Common issues and fixes:
- **Hardcoded color**: Use `var(--color-primary)` instead of `#3B4960`
- **Button variant**: Use `variant="contained"` only, no `outlined` or `text`
- **Icon type**: Use `DashboardOutlined`, not `Dashboard`
- **Text casing**: Use "Add athlete", not "Add Athlete"

See [Validation & Linting](Validation-and-Linting) for detailed fix instructions.

### "Storybook won't start"

```bash
# Clear Storybook cache and rebuild
rm -rf node_modules/.vite
npm run storybook
```

---

## Need Help?

- **Setup issues?** → See [Troubleshooting](Troubleshooting)
- **Unsure what to do next?** → [Development Workflow](Development-Workflow)
- **Want to create a component?** → [Creating Components](Creating-Components)
- **Can't find a component?** → [Playbook Components](Playbook-Components)
