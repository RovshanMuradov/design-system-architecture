# design-system-architecture

An agent skill for refactoring a frontend project into a unified, token-driven
design system with layered CSS themes, role-based tokens (colors, radii,
shadows, motion), thin data-attribute UI primitives, FOUC-free theme switching,
and a `DESIGN.md` source of truth—without forcing heavy linters.

## What It Sets Up

- **Three-layer CSS themes** (`base.css` → `tokens.css` → `<theme>.css` →
  `[data-palette='popover']` remap for inverted surfaces).
- **Single token contract** for colors, 3-knob radii (`--radius`,
  `--card-radius`, `--pill-radius`), shadows, focus rings, controls, and motion.
- **Theme-agnostic UI primitives** (`src/components/ui/`) styled via
  `data-slot` / `data-variant` in `@layer components`, keeping `dark:` and raw
  values out of components.
- **Zero-FOUC theme boot** (`public/theme-init.js`) + View Transition
  crossfade in `ThemeProvider`.
- **`DESIGN.md`** as the living rulebook (plus `AGENTS.md` if it exists; linters stay opt-in).

## Install

Using the Skills CLI:

```sh
npx skills add RovshanMuradov/design-system-architecture
```

Or clone directly into your agent harness's skills directory:

```sh
git clone https://github.com/RovshanMuradov/design-system-architecture.git \
  ~/.agents/skills/design-system-architecture
```

For a single project, clone into `<project>/.agents/skills/design-system-architecture`.

## Use

Ask your agent to refactor your project's frontend using the
`design-system-architecture` skill. It will audit the current UI, set up the
theme/token/primitive layers tailored to what the project actually uses, migrate
existing components, clean up superseded legacy styling, write `DESIGN.md`, and
report a short completion checklist.

## Files

- [SKILL.md](SKILL.md): architecture invariants, target structure, and step-by-step refactor workflow.
- [references/templates.md](references/templates.md): reference CSS/TS templates matching exact token naming, fallback chains, theme blocks, and `data-slot` primitives.
