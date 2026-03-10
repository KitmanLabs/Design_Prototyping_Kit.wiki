# Project Structure

Overview of the Design Prototyping Kit directory structure, architecture, and key files.

---

## High-Level Structure

```
Design_Prototyping_Kit/
├── src/                        # Source code
├── public/                      # Static assets
├── scripts/                     # Build scripts
├── node_modules/               # Dependencies (ignore)
├── dist/                        # Production build (generated)
├── .storybook/                 # Storybook configuration
├── package.json                # Dependencies & scripts
├── vite.config.js              # Vite build configuration
├── README.md                    # Project overview
├── CLAUDE.md                    # AI assistant context
├── DESIGN_SYSTEM.md             # Design rules reference
├── DEV_GUIDE.md                 # Developer onboarding
└── PROJECT_STANDARDS.md         # Code standards
```

---

## `src/` Directory (Source Code)

```
src/
├── App.jsx                      # App entry point, routing
├── main.jsx                     # React root mount
├── components/                  # App-level composite components
│   ├── index.js                 # Barrel export
│   ├── Button.jsx               # App-level button (wraps playbook)
│   ├── Card.jsx                 # Card component
│   ├── MainNavigation.jsx        # Left sidebar navigation
│   ├── LayoutWithMainNav.jsx     # Layout wrapper with sidebar
│   ├── PlayerAvatar.jsx          # Athlete avatar display
│   ├── StatusChip.jsx            # Status badge component
│   ├── Icon.jsx                  # Icon wrapper
│   ├── LogoImage.jsx             # Logo display
│   ├── Calendar/                 # Calendar-specific components
│   ├── forms/                    # Form-specific components
│   └── AddEventSidebar.jsx       # Event creation sidebar (example)
│
├── playbook-components/         # Design system components (EDIT HERE)
│   ├── index.js                 # Main barrel export (100+ components)
│   ├── Button.figma.tsx         # Button + Figma Code Connect
│   ├── TextField.figma.tsx      # TextField + Figma Code Connect
│   ├── Select.figma.tsx         # Select + Figma Code Connect
│   ├── Chip.figma.tsx           # Chip + Figma Code Connect
│   ├── TabBar.figma.tsx         # TabBar + Figma Code Connect
│   ├── hooks.js                 # Custom React hooks
│   ├── icons.js                 # Icon utilities
│   ├── themes.js                # MUI theme definition
│   ├── providers.js             # Context providers
│   ├── Button/                  # Example component directory
│   │   ├── Button.jsx           # Component file
│   │   ├── index.js             # Export
│   │   └── styles.css           # Component styles
│   ├── Autocomplete/            # Wrapper for autocomplete
│   ├── ConfirmationModal/       # Modal component
│   ├── DataGrid/                # Data table wrapper
│   ├── DatePicker/              # Date selection
│   ├── Drawer/                  # Side panel
│   ├── FileDropzone/            # File upload area
│   ├── FileUploads/             # File upload manager
│   ├── Toasts/                  # Notification system
│   ├── RichTextEditor/          # Advanced text editing
│   ├── TabBar/                  # Tab navigation
│   ├── wrappers/                # MUI component wrappers
│   ├── common/                  # Shared utilities
│   ├── modules/                 # Feature modules
│   └── utils/                   # Helper functions
│
├── playbook-components-build/   # AUTO-GENERATED (NEVER EDIT)
│   ├── index.js                 # Generated barrel (same as source)
│   ├── Button.figma.tsx         # Generated (from strip-flow.js)
│   ├── etc...
│   └── ...                      # Mirror of playbook-components/
│
├── pages/                       # Full-page views
│   ├── SimplePage.jsx           # Simple page example
│   ├── NotificationsPage.jsx    # Notifications view
│   ├── Athletes.jsx             # Athletes list/management
│   ├── Calendar/                # Calendar feature
│   │   ├── Calendar.jsx         # Main calendar page
│   │   ├── CalendarHeader.jsx   # Calendar header
│   │   ├── EventDetailsDialog.jsx # Event details modal
│   │   ├── EventTooltip.jsx     # Event hover tooltip
│   │   ├── FiltersSidebar.jsx   # Event filtering
│   │   ├── CopyCalendarUrl.jsx  # Share calendar
│   │   └── EventToastMessages.jsx
│   ├── Messaging/               # Messaging feature
│   │   └── Messaging.jsx        # Messages view
│   └── forms/                   # Form pages
│       ├── FormPage.jsx         # Generic form page
│       └── ...                  # Other form pages
│
├── data/                        # Mock data & constants (SINGLE SOURCE OF TRUTH)
│   ├── index.js                 # Main data exports
│   ├── athletes.json            # Mock athlete data
│   ├── users_staff.json         # Mock staff data
│   ├── assessments.json         # Mock assessment data
│   ├── injuries_medical.json    # Medical/injury data
│   ├── games_matches.json       # Game/match data
│   ├── training_sessions.json   # Training session data
│   ├── questionnaires_wellbeing.json # Wellbeing data
│   ├── calendar_events.json     # Calendar events
│   ├── squads_teams.json        # Team/squad data
│   ├── saved_locations.json     # Location data
│   ├── messaging.js             # Messaging data
│   ├── layout.js                # Layout constants
│   ├── forms_templates.json     # Form field definitions
│   └── formTemplates/           # Form template directory
│       ├── athleteFormFields.js
│       ├── sessionFormFields.js
│       └── ...
│
├── stories/                     # Storybook documentation
│   ├── (63+ stories)
│   ├── Button.stories.js
│   ├── TextField.stories.js
│   ├── DataGrid.stories.js
│   ├── Autocomplete.stories.js
│   └── ...
│
├── styles/                      # Design tokens & global styles
│   ├── design-tokens.css        # ALL design tokens (colors, spacing, etc.)
│   ├── global.css               # Global styles
│   └── themes.css               # Theme definitions
│
├── utils/                       # Shared utility functions
│   ├── helpers.js               # General helpers
│   ├── formatters.js            # Date, number formatting
│   ├── validators.js            # Form validation
│   └── constants.js             # App constants
│
├── config/                      # Config files
│   └── googleMaps.js            # Google Maps API config
│
├── test/                        # Test utilities
│   └── setup.js                 # Test setup
│
├── i18n.js                      # Internationalization
├── data.js                      # Legacy data export
└── babelHelpersPolyfill.js      # Babel helpers
```

---

## Key Directories Explained

### `src/components/` — App-Level Components

**Purpose**: Composite, reusable UI components specific to the athlete management app.

**Examples**:
- `Card.jsx` — Container component
- `MainNavigation.jsx` — Left sidebar with nav items
- `PlayerAvatar.jsx` — Athlete profile avatar
- `StatusChip.jsx` — Status indicator

**Rule**: Built from Playbook Components + MUI, never hardcoded styling.

### `src/playbook-components/` — Design System Wrappers

**Purpose**: Custom Material-UI wrappers that enforce design system rules. **Edit here when making component changes.**

**Key files**:
- `index.js` — Exports 100+ components (MUI + custom)
- `themes.js` — MUI theme with design tokens
- `hooks.js` — Custom React hooks
- `icons.js` — Icon utilities
- `Button/`, `TextField/`, etc. — Individual component wrappers

**Rule**: Never edit `playbook-components-build/` (it's auto-generated).

### `src/playbook-components-build/` — Auto-Generated

**Purpose**: Mirror of `playbook-components/` with Flow types stripped.

**How it's created**: Run `npm run strip-flow` (happens automatically at build/dev start).

**Rule**: ⚠️ **Never edit these files.** Changes will be overwritten.

### `src/pages/` — Full-Page Views

**Purpose**: Complete page/screen components. Route targets and feature containers.

**Examples**:
- `Athletes.jsx` — Athletes list management page
- `Calendar/Calendar.jsx` — Calendar feature page
- `Messaging/Messaging.jsx` — Messages page

**Structure**: Each feature in its own folder with sub-components.

### `src/data/` — Mock Data & Constants

**Purpose**: Centralized mock data, form templates, and constants. Single source of truth.

**Rule**: All mock data, constants, fixtures live here. Never inline.

**Examples**:
- `athletes.json` — Mock athlete data
- `formTemplates/athleteFormFields.js` — Form field definitions
- `layout.js` — Navigation and layout constants
- `messaging.js` — Message data

### `src/styles/` — Design Tokens

**Purpose**: All design tokens in CSS custom properties.

**Key file**: `design-tokens.css` — Colors, typography, spacing, shadows, z-index.

**Rule**: Use `var(--color-primary)`, never hardcoded values.

### `src/stories/` — Storybook Documentation

**Purpose**: Component documentation and interactive browser at http://localhost:6006.

**Structure**: One story file per component, mirroring components folder.

**Rule**: Keep stories updated when components change.

---

## File Organization Rules

### ❌ Wrong

```
src/
├── components/
│   ├── MyComponent.jsx
│   ├── data.js              # ❌ Data inline with component
│   ├── styles.css
│   └── nested/MyNestedComponent.jsx  # ❌ Unclear structure
```

### ✅ Correct

```
src/
├── components/
│   ├── MyComponent.jsx      # Component only
│   └── index.js             # Export
├── data/
│   └── myComponentData.js   # Data separated
├── styles/
│   └── design-tokens.css    # Global tokens
└── pages/
    └── MyPage.jsx           # Full page using MyComponent
```

---

## Architecture Layers

```
       User Interface
              ↓
    Pages (src/pages/)              ← Router targets, feature screens
              ↓
    Components (src/components/)   ← Composite, app-specific UI
              ↓
    Playbook Components            ← Design-system-compliant wrappers
    (src/playbook-components/)
              ↓
    Material-UI (@mui/material)    ← Base component library
              ↓
       Design Tokens                ← Color, spacing, typography
   (src/styles/design-tokens.css)
```

**Data flow**:
```
    API / Mock Data (src/data/)
              ↓
    Pages fetch & transform data ← Playbook Components display it
              ↓
          Components render UI with correct design tokens
```

---

## Import Paths (Reference)

| From | To | Syntax |
|------|----|----|
| Page | Playbook component | `import { Button } from '../playbook-components'` |
| Page | App component | `import { Card } from '../components'` |
| Page | Mock data | `import { athletes } from '../data/athletes.json'` |
| Component | Playbook component | `import { Button } from '../playbook-components'` |
| Component | MUI | `import { Tooltip } from '@mui/material'` |
| Playbook | MUI | `import { Button as MuiButton } from '@mui/material'` |

---

## Key Files

| File | Purpose |
|------|---------|
| `src/App.jsx` | Routes and app structure |
| `src/main.jsx` | React DOM mount point |
| `src/styles/design-tokens.css` | All design tokens |
| `src/playbook-components/index.js` | Component barrel export |
| `src/components/index.js` | App component exports |
| `src/data/index.js` | Mock data exports |
| `vite.config.js` | Build configuration |
| `package.json` | Dependencies & scripts |
| `.storybook/main.js` | Storybook configuration |

---

## Build Artifacts

### Development (`npm run dev`)

```
(In-memory files)
- Hot module replacement
- No intermediate files
```

### Production (`npm run build`)

```
dist/
├── index.html           # HTML entry point
├── assets/
│   ├── index-HASH.js    # Minified JavaScript
│   ├── index-HASH.css   # Minified CSS
│   ├── logos/           # Static image assets
│   └── ...
└── (source maps if enabled)
```

---

## Important Notes

⚠️ **Never edit**:
- `src/playbook-components-build/` — Auto-generated, overwritten each build
- `dist/` — Build output, overwritten each build
- `node_modules/` — Dependencies, managed by npm

✅ **Always edit**:
- `src/playbook-components/` — Source for component changes
- `src/components/` — App-level component changes
- `src/pages/` — Page/route changes
- `src/data/` — Mock data changes
- `src/styles/design-tokens.css` — Design token changes
- `src/stories/` — Storybook documentation

---

## Summary

The design system is organized in **layers**:

1. **Design Tokens** (`design-tokens.css`) — Foundation
2. **Playbook Components** (MUI wrappers) — Design-system-compliant UI
3. **App Components** (composite) — Reusable app-level UI
4. **Pages** (routing) — Full-page screens
5. **Data** (mock) — State and fixtures

All components flow downward from design tokens through layers. Horizontal imports (same layer) are allowed. Upward imports (lower layer importing higher layer) are not.

---

See [Component Priority](Component-Priority) for import rules and [Creating Components](Creating-Components) for how to add new components.
