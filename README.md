# Spec-Driven Development

A complete spec-driven development workflow for **Cursor IDE** and **Claude Code**. Clone into any project to get structured specifications, tests, and design system documentation.

**Repository**: https://github.com/AdrianRogowski/spec-driven-development

## What is Spec-Driven Development?

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   DESIGN    │ ──▶ │    SPEC     │ ──▶ │    TEST     │ ──▶ │ IMPLEMENT   │
│ (tokens +   │     │ (Gherkin +  │     │  (failing)  │     │ (loop until │
│  stubs)     │     │  mockup)    │     │             │     │ tests pass) │
└─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘
```

**Spec-first** means you define what you're building before you build it:
- **Gherkin scenarios** describe expected behavior
- **ASCII mockups** show UI layout and structure
- **Design tokens** ensure visual consistency
- **Tests** verify implementation matches spec

---

## Quick Start

### One-Time Setup: Create Git Alias

Add the `sdd` alias to your git config:

```bash
git config --global alias.sdd '!f() { \
  git clone --depth 1 https://github.com/AdrianRogowski/spec-driven-development.git .sdd-temp && \
  cp -r .sdd-temp/.cursor . && \
  cp -r .sdd-temp/.specs . && \
  cp -r .sdd-temp/.claude . && \
  cp .sdd-temp/CLAUDE.md . && \
  rm -rf .sdd-temp && \
  echo "✅ SDD installed! Use /spec-first or /spec-init to get started."; \
}; f'
```

**SSH version** (if you clone repos via SSH):
```bash
git config --global alias.sdd '!f() { \
  git clone --depth 1 git@github.com:AdrianRogowski/spec-driven-development.git .sdd-temp && \
  cp -r .sdd-temp/.cursor . && \
  cp -r .sdd-temp/.specs . && \
  cp -r .sdd-temp/.claude . && \
  cp .sdd-temp/CLAUDE.md . && \
  rm -rf .sdd-temp && \
  echo "✅ SDD installed! Use /spec-first or /spec-init to get started."; \
}; f'
```

Or add manually to `~/.gitconfig`:

```ini
[alias]
    sdd = "!f() { \
        git clone --depth 1 https://github.com/AdrianRogowski/spec-driven-development.git .sdd-temp && \
        cp -r .sdd-temp/.cursor . && \
        cp -r .sdd-temp/.specs . && \
        cp -r .sdd-temp/.claude . && \
        cp .sdd-temp/CLAUDE.md . && \
        rm -rf .sdd-temp && \
        echo \"✅ SDD installed! Use /spec-first or /spec-init to get started.\"; \
    }; f"
```

> **Why the temp directory?** Git can't clone directly into an existing folder. The alias clones to `.sdd-temp`, copies the relevant directories to your project, then deletes the temp folder. Your project's README and other files are untouched.

### Using SDD in a Project

```bash
# In any project directory
cd your-project
git sdd

# Now in Cursor or Claude Code:
# - New project: /spec-first {feature}
# - Existing project: /spec-init
```

---

## Tool Support

### Cursor IDE

Uses `.cursor/rules/` for workflow enforcement and `.cursor/commands/` for slash commands.

### Claude Code

Uses `CLAUDE.md` for workflow context (loaded in every conversation) and `.claude/commands/` for slash commands.

Both tools have the same 15 commands with identical functionality.

---

## Workflows

### Greenfield (New Project)

```bash
mkdir my-new-app && cd my-new-app
git init
git sdd
```

Then in Cursor or Claude Code:
```
/spec-first landing page with hero and signup form
```

This will:
1. Create default design tokens (`.specs/design-system/tokens.md`)
2. Create feature spec with Gherkin scenarios
3. Create ASCII mockup of the UI
4. Create component stubs for new components
5. **STOP** for your approval

After approval:
- Tests are written (failing)
- You implement until tests pass
- Component stubs get filled in

### Existing Project

```bash
cd existing-project
git sdd
```

Then in Cursor or Claude Code:
```
/spec-init
```

This will:
1. Scan entire codebase
2. Detect existing design system (or create default)
3. Generate feature specs for all source files
4. Write tests for uncovered files
5. Create documentation
6. Loop until 100% coverage

---

## Directory Structure

After running `git sdd`, your project will have:

```
your-project/
├── .cursor/                          # Cursor IDE config
│   ├── rules/
│   │   ├── specs-workflow.mdc        # Main workflow rules
│   │   └── design-tokens.mdc         # Design token guidelines
│   └── commands/                     # 15 slash commands
│       ├── spec-first.md
│       ├── spec-init.md
│       └── ...
│
├── .claude/                          # Claude Code config
│   └── commands/                     # 15 slash commands
│       ├── spec-first.md
│       ├── spec-init.md
│       └── ...
│
├── CLAUDE.md                         # Claude Code context (workflow + design system)
│
├── .specs/
│   ├── features/                     # (empty - specs go here)
│   ├── test-suites/                  # (empty - test docs go here)
│   ├── design-system/
│   │   ├── tokens.md                 # Default design tokens template
│   │   └── components/
│   │       └── _template.md          # Component doc template
│   ├── mapping.md                    # Links features ↔ tests ↔ code
│   └── README.md                     # How to use .specs/
│
└── (your existing files)
```

The `.specs/features/` and `.specs/test-suites/` directories start empty—they get populated as you use `/spec-first` and `/spec-init`.

---

## Commands Reference

### Core Workflow

| Command | Description |
|---------|-------------|
| `/spec-first {feature}` | Create feature spec with Gherkin + ASCII mockup |
| `/spec-init` | Bootstrap spec-driven workflow on existing codebase |

### Design System

| Command | Description |
|---------|-------------|
| `/design-tokens` | Create or update design tokens |
| `/design-component {name}` | Document a component pattern |

### Development Flow

| Command | Description |
|---------|-------------|
| `/document-code` | Generate specs from existing code |
| `/prototype` | Rapid prototyping (no specs) |
| `/formalize` | Convert prototype to production with specs |

### Bug Fixing & Maintenance

| Command | Description |
|---------|-------------|
| `/fix-bug` | Investigate and fix with regression test |
| `/refactor` | Refactor while keeping tests green |
| `/check-coverage` | Find gaps in spec/test coverage |
| `/verify-test-counts` | Reconcile documented vs actual tests |
| `/catch-drift` | Detect and reconcile spec ↔ code drift |
| `/update-test-docs` | Sync test documentation with actual tests |

### Git Workflow

| Command | Description |
|---------|-------------|
| `/start-feature` | Sync with main and create feature branch |
| `/code-review` | Review against senior engineering standards |

---

## Feature Spec Example

```markdown
# User Login

**Source File**: `app/login/page.tsx`
**Design System**: `.specs/design-system/tokens.md`

## Feature: User Authentication

### Scenario: Successful login
Given a registered user
When they enter valid email and password
And click the sign in button
Then they should be redirected to the dashboard
And a success toast should appear

### Scenario: Invalid credentials
Given a user with incorrect password
When they attempt to login
Then an error message should be displayed
And they should remain on the login page

## UI Mockup

┌─────────────────────────────────────────────────────────────┐
│                         LOGO                                │
│                                                             │
│  ┌───────────────────────────────────────────────────────┐  │
│  │ Email                                                 │  │
│  └───────────────────────────────────────────────────────┘  │
│                                                             │
│  ┌───────────────────────────────────────────────────────┐  │
│  │ Password                                              │  │
│  └───────────────────────────────────────────────────────┘  │
│                                                             │
│  ┌───────────────────────────────────────────────────────┐  │
│  │              Sign In (primary)                        │  │
│  └───────────────────────────────────────────────────────┘  │
│                                                             │
│  Forgot password?              Don't have an account?       │
│                                Sign up                      │
└─────────────────────────────────────────────────────────────┘

## Component References

| Component | Status | File |
|-----------|--------|------|
| Button | ✅ Exists | `.specs/design-system/components/button.md` |
| Input | 📝 Stub | `.specs/design-system/components/input.md` |
```

---

## Design System

SDD includes a design token system for visual consistency:

### Default Tokens

- **Colors**: Primary, secondary, semantic (success, error, warning)
- **Typography**: Font families, sizes, weights
- **Spacing**: Consistent spacing scale
- **Radii**: Border radius options
- **Shadows**: Elevation levels

### Component Documentation

Components start as stubs when referenced in mockups, then get filled in after implementation:

```
📝 Stub (created) → Implementation → ✅ Documented
```

---

## Philosophy

1. **Spec before code** - Define behavior before implementing
2. **Visual specs** - ASCII mockups show intent without Figma
3. **Design tokens** - Ensure consistency from spec to implementation
4. **Living documentation** - Specs stay synced with code
5. **Autonomous where possible** - `/spec-init` runs without intervention

---

## Customization

### Update Design Tokens

Edit `.specs/design-system/tokens.md` to match your brand:

```markdown
| Token | Value | Usage |
|-------|-------|-------|
| `color-primary` | `#YOUR_COLOR` | Primary actions |
```

### Add Test ID Prefixes

Edit `.cursor/rules/specs-workflow.mdc` (or `CLAUDE.md` for Claude Code) to add prefixes for your modules:

```markdown
| Prefix | Component/Module |
|--------|------------------|
| AUTH | authentication |
| DASH | dashboard |
```

---

## Contributing

1. Fork this repository
2. Make your changes
3. Test by running `git sdd` in a sample project
4. Submit a PR

---

## License

MIT
