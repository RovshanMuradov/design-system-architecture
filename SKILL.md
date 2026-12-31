---
name: design-system-architecture
description: >-
  Refactor a frontend project into a unified, token-driven design system with
  layered CSS themes, role-based design tokens (colors, radii, shadows, motion),
  thin data-attribute UI primitives, FOUC-free theme switching, and a DESIGN.md
  source of truth. Use when setting up or reorganizing a project's styling,
  theming, buttons, inputs, surfaces, or animations under one coherent architecture.
---

# Design System & Theme Architecture Refactor

Reorganize the frontend so **every visual value** (colors, radii, shadows, typography roles, focus rings, hover/press/surface animations) flows from one CSS token contract, components stay theme-agnostic, and `DESIGN.md` acts as the single rulebook.

Keep it lean: apply the full token/theme/primitive/motion core, and **skip heavy linters** unless the user explicitly asks for them.

Read [references/templates.md](./references/templates.md) before writing CSS or primitives so token naming, fallback chains, theme blocks, and `data-slot` styles match the exact convention.

## Target File Structure

Adapt paths to the project's frontend root (e.g., `src/` or `frontend/src/`):

```text
DESIGN.md                          # Rules, token-by-role map, component inventory
AGENTS.md                          # If it exists: note to read DESIGN.md on UI changes
public/theme-init.js               # Pre-bundle synchronous theme boot (zero FOUC)
src/
├── main.tsx                       # `import './index.css'` MUST be line 1
├── index.css                      # Tailwind v4 + @theme inline + shared motion/focus utilities
├── styles/
│   └── themes/
│       ├── index.css              # Layer order: base → tokens → themes → [data-palette] remap
│       ├── base.css               # Default light (:root) & dark (:where(html).dark) semantic palette
│       ├── tokens.css             # Complete role token contract (controls, surfaces, radii, motion)
│       └── <theme-id>.css         # Per-theme overrides ([data-theme='<id>'] + optional :root block)
├── context/
│   ├── themes.ts                  # Typed theme registry (id, label, mode, optional preview swatches)
│   └── theme.tsx                  # ThemeProvider + useTheme (system/light/dark/named + View Transition)
├── lib/
│   ├── utils.ts                   # cn() with extendTailwindMerge for custom @theme tokens
│   └── design_token.ts            # designToken() & designDuration() safe for CSS minifiers
└── components/
    └── ui/
        ├── button.tsx             # Action primitive (variant, size, tone, shape)
        ├── button_style.ts        # Class & data-attribute helpers (reusable on <a> links)
        ├── button.css             # @layer components styling driven purely by --button-* tokens
        ├── pressable.tsx          # Unstyled semantic <button> + .focus-ring for rows/cards/chips
        ├── input.tsx + input.css  # Form control driven by --input-* tokens
        ├── action_surface.ts/.css # Shared popover/menu/dialog surface, palette & pointer-vs-keyboard motion
        └── ...                    # Dialog, Popover, Menu, Checkbox, Switch, Tooltip as needed
```

## Architecture Invariants (Do Not Break)

### 1. Three-Layer Theme Stylesheets (`src/styles/themes/`)
- **`base.css`**: Defines core semantic palette variables (`--radius`, `--background`, `--foreground`, `--card`, `--card-foreground`, `--popover`, `--popover-foreground`, `--primary`, `--primary-foreground`, `--secondary`, `--secondary-foreground`, `--muted`, `--muted-foreground`, `--accent`, `--accent-foreground`, `--destructive`, `--border`, `--input`, `--ring`) on `:root` and `:where(html).dark`.
  - Use `:where(html).dark` (specificity `0,1,0`)—not `html.dark`—so `[data-theme='<id>']` (`0,1,0`) overrides cleanly without specificity wars.
- **`tokens.css`**: Defines **every** role token and its default light/dark values on `:root, [data-palette]` and `:where(html).dark, :where(.dark) [data-palette]`:
  - **Surfaces & feedback**: `--hover-fill`, `--well-fill`, `--overlay-bg`, `--warning`, `--warning-foreground`, `--control-lift`, `--float-shadow`, `--toast-shadow`, `--dialog-shadow`, `--focus-width`, `--focus-color`, `--focus-offset`.
  - **3-knob radius hierarchy**: `--radius` (controls), `--card-radius` (cards/dialogs/panels, mapped to `--radius-xl`), `--pill-radius` (pills/badges, mapped to `--radius-pill`), plus `--radius-full: 9999px` (circles/dots/spinners only) and `--inner-radius: min(var(--radius), var(--card-radius))`. Every component radius default must derive from one of these knobs (e.g. `min(4px, var(--inner-radius))`, `calc(var(--radius) - 2px)`, `var(--pill-radius)`), never a bare `px`/`rem`, so square themes (`--radius: 0rem`) stay square. Zero-radius overrides must keep units (`0rem`) for `calc()`/`min()`.
  - **Controls**: Follow `--<component>-<variant>-<property>-<state>` naming and chain state fallbacks (`-active` → `-hover` → rest), using `color-mix(in oklab, ...)` for derived hover/tint states: `--button-*` (`radius`, `weight`, `tracking`, `case`, `opacity-disabled`, plus `primary`/`outline`/`ghost`/`danger` `bg`/`fg`/`border`/`shadow` for rest, `hover`, `active`, `focus`), `--input-*` (`radius`, `bg`, `fg`, `border`, `shadow`, `placeholder-fg`, `border-focus`, `shadow-focus`, `border-invalid`), `--checkbox-*`, `--switch-*`, `--menu-*` (`bg`, `border`, `radius`, `item-radius: calc(var(--menu-radius) - 4px)`, `shadow`, `item-bg-hover`).
  - **Motion**:
    - Easing: `--ease-out-strong: cubic-bezier(0.23, 1, 0.32, 1)` (default), `--ease-drawer: cubic-bezier(0.32, 0.72, 0, 1)` (sheets/drawers/panels).
    - Durations & transforms: `--hover-fade: 120ms`, `--hover-glide: 150ms`, `--press: 160ms`, `--press-transform: scale(0.97)`, `--surface-in-scale: 0.98`, `--surface-in-duration: 180ms`, `--surface-in-ease: var(--ease-out-strong)`, `--surface-out-duration: calc(var(--surface-in-duration) * 2 / 3)`, `--swap: 180ms var(--ease-out-strong)`, `--swap-blur: 3px`, `--enter: 200ms var(--ease-out-strong)`, `--enter-rise: 4px`, `--enter-blur: 2px`, `--disclosure: 240ms var(--ease-out-strong)`, `--wait-loop: 1.4s`.
  - **Popover palette twins (on `:root` only)**: `--popover-muted-foreground`, `--popover-muted`, `--popover-primary`, `--popover-primary-foreground`, `--popover-border`, `--popover-input`, `--popover-destructive`, `--popover-hover-fill` defaulting to their page tokens.
- **`<theme-id>.css`**:
  - **Block 1 — `[data-theme='<id>']`**: Top-level token overrides ONLY. Prefix theme-local raw palette helpers with `--t-*` (e.g. `--t-line`, `--t-bg-hard`) so theme files stay DRY without expanding the global contract. Never use `:root[data-theme='<id>']` here (that would freeze page values inside inverted popovers).
  - **Block 2 (optional) — `:root[data-theme='<id>']`**: Rare decorations unique to this single theme (using CSS nesting `& ...`). The moment a second theme wants the same styling hook, promote it to a token in `tokens.css`.
- **`themes/index.css`**:
  1. `@import './base.css';`
  2. `@import './tokens.css';`
  3. `@import './<theme-id>.css';` for each theme
  4. **Last**: `:root [data-palette='popover']` remapping `--foreground`, `--muted-foreground`, `--muted`, `--primary`, `--primary-foreground`, `--border`, `--input`, `--destructive`, `--hover-fill` to their `--popover-*` twins. Any theme with an inverted popover (e.g., light popover on dark page) simply sets `--popover-*` to concrete values (never referencing the page token back, avoiding CSS variable cycles) and every child component re-resolves automatically.

### 2. Cascade Layer Order & Tailwind v4 Bridge (`src/main.tsx` + `src/index.css`)
- `import './index.css'` **must be the first import** in `src/main.tsx` so Tailwind's layer order (`theme, base, components, utilities`) locks before any component CSS loads.
- In `src/index.css`:
  - `@import 'tailwindcss';`
  - `@import './styles/themes/index.css';`
  - `@import` every `@layer components` primitive stylesheet (`button.css`, `input.css`, etc.) from `index.css`—not from JS—so Vite does not split layered CSS ahead of Tailwind.
  - Define `@custom-variant can-hover (@media (hover: hover) and (pointer: fine));` so hover states never stick on touch devices.
  - Map semantic tokens into Tailwind via `@theme inline` (`--color-background: var(--background)`, `--radius-xl: var(--card-radius)`, `--radius-pill: var(--pill-radius)`, `--shadow-control-lift: var(--control-lift)`, `--shadow-float: var(--float-shadow)`, `--shadow-dialog: var(--dialog-shadow)`, etc.).
  - Define global `@layer base` defaults (`* { @apply border-border; }`, `body { @apply bg-background text-foreground; }`, `:focus-visible` using `--focus-*`, `[tabindex='-1']:focus-visible { outline: none; }`).
  - Define shared utilities: `.focus-ring` / `.focus-ring-within` (in `@layer components`), `.hover-transition`, `.press-scale`, and reduced-motion overrides (`@media (prefers-reduced-motion: reduce)`).
  - Register custom Tailwind token names (`text`, `radius`, `shadow`) in `extendTailwindMerge` inside `src/lib/utils.ts` so `cn()` never drops color classes when combined with custom text sizes.

### 3. Theme-Agnostic UI Primitives (`src/components/ui/`)
- **No `dark:`, `.dark`, `prefers-color-scheme`, raw hex/rgb/oklch colors, raw shadows, or raw `cubic-bezier()` in components.** Themes own values; components consume tokens.
- **Data-attribute styling**: Primitives expose semantic props (`variant`, `size`, `tone`, `shape`) mapped to `data-slot`, `data-variant`, `data-size`, `data-tone`, `data-shape`. Component CSS lives in `@layer components` targeting `[data-slot='...']` and reading `--<role>-*` tokens.
  - Callers pass **layout classes only** (`className` for margin, flex, width)—never restyle button/input colors or borders inline.
  - Gate hover styles in CSS behind `@media (hover: hover) and (pointer: fine)`.
- **Core primitives to establish**:
  - `Button` (+ `buttonClassName` / `buttonDataAttributes` for `<a>` links styled as buttons).
  - `Pressable` (semantic `<button type="button">` with `.focus-ring` and zero visual chrome, for clickable rows/cards/chips).
  - `Input`, `Textarea`, `Select`, `Checkbox`, `Switch` (only `components/ui/` renders native form controls).
  - Floating surfaces (`Dialog`, `Popover`, `Menu`): wrap in `.action-surface` / dialog classes, spread `useSurfacePalette()` (`data-palette="popover"`, `data-theme={activeTheme}`), and track trigger modality via `useActionSurfaceMotion()` (`pointer` animates, `keyboard` opens instantly).
- **Separation of concerns**: `components/ui/` takes only data and callbacks—no API calls, auth, or app state inside primitives.

### 4. Motion & Zero-FOUC Theme Switching
- **Motion rules**:
  - Never use `ease-in`, `scale(0)`, or `transition: all`.
  - Every animation/transform must have a `@media (prefers-reduced-motion: reduce)` fallback (opacity fade or none).
  - Read tokens from JS/WAAPI using `designToken('--ease-out-strong')` and `designDuration('--surface-in-duration')` (`src/lib/design_token.ts`)—never `parseFloat(getPropertyValue(...))` directly, because production CSS minifiers convert `280ms` to `.28s`.
- **Zero-FOUC boot**:
  - Add synchronous `<script src="/theme-init.js"></script>` in `index.html` `<head>` that reads `localStorage` + `matchMedia('(prefers-color-scheme: dark)')` and stamps `.dark` + `data-theme` on `<html>` before first paint.
  - In `ThemeProvider`, wrap interactive theme switches in `document.startViewTransition()` (skipping on initial hydration when `<html>` already matches) and set `data-theme-switching` on `:root` (`transition: none !important`) during the 200ms root crossfade so elements don't ease colors individually underneath.

### 5. `DESIGN.md` & `AGENTS.md`
- Create a concise `DESIGN.md` at the frontend root covering:
  1. **Rules** (no literal colors/shadows/curves outside `styles/themes/`, token-first rule, primitive-first rule, no `dark:` in components, reduced motion, no `ease-in`/`scale(0)`/`transition: all`, spacing/hierarchy basics).
  2. **Tokens by role** (concise bullet list mapping UI intent → exact class or CSS variable).
  3. **Components** (what each primitive in `src/components/ui/` is for, and _Not for_).
  4. **Adding a theme** (copy closest `<id>.css`, import in `themes/index.css`, register in `context/themes.ts`).
- If `AGENTS.md` already exists, add one line: `Read and follow DESIGN.md on every UI change; update it when adding a new token role or UI primitive.` Do not create `AGENTS.md` if the repository does not have one.

## Execution Steps

1. **Audit the existing project**:
   - Inspect `package.json`, `index.html`, entry file (`main.tsx`), CSS setup (Tailwind v4 vs v3 vs plain CSS), existing theme/dark-mode code, components, and hardcoded colors/shadows/animations.
   - Identify the project's actual UI inventory (buttons, inputs, cards, modals, menus, etc.) so you only build tokens and primitives this project actually uses—do not copy unused domain tokens.
   - Confirm whether the user wants 1 light + 1 dark theme, or named themes (and ask once if unclear).

2. **Build the token & theme foundation**:
   - Create `src/styles/themes/{base.css,tokens.css,index.css}` and any named theme files (`<id>.css`).
   - Wire `src/index.css` (`@theme inline`, `@layer base`, shared utilities, reduced motion) and ensure `import './index.css'` is first in `src/main.tsx`.
   - Create `src/context/themes.ts`, `src/context/theme.tsx`, `public/theme-init.js` (+ script tag in `index.html`), `src/lib/design_token.ts`, and update `src/lib/utils.ts` (`cn`).

3. **Create or refactor `src/components/ui/` primitives**:
   - Build token-driven `Button` (`button.tsx`, `button_style.ts`, `button.css`), `Pressable`, form controls (`Input`, etc.), and overlay surfaces (`Dialog`, `Popover`, `Menu` if used) using `action_surface.ts/.css`.
   - Ensure all hover rules respect `@media (hover: hover) and (pointer: fine)` and all animations respect `prefers-reduced-motion`.

4. **Migrate existing screens & components**:
   - Replace raw `<button>`/`<input>`/styled overlays with `components/ui/` primitives.
   - Replace all literal colors (`#...`, `rgb(...)`, `bg-gray-500`, `text-white`), `dark:*` classes, raw shadows (`shadow-lg`), arbitrary radii (`rounded-2xl`), `transition-all`, `ease-in`, and raw `cubic-bezier(...)` with role tokens or shared utility classes.
   - Promote any repeated custom visual value to a role-named token in `tokens.css` instead of duplicating it.

5. **Clean up & simplify (fresh pass)**:
   - Inspect the frontend fresh—not just your last diff—so two styling systems never coexist.
   - Delete legacy theme hooks/providers, unused stylesheets (`App.css`, old `variables.css`/`dark.css`), dead CSS rules/keyframes, obsolete Tailwind theme overrides, and single-use wrapper components superseded by `components/ui/`.
   - Remove unused tokens from `tokens.css` that no component or theme references.
   - Preserve real capabilities and product features—never remove user-facing behavior as "cleanup".

6. **Document & optionally guard**:
   - Write `DESIGN.md` tailored to the project's actual tokens and primitives, and reference it in `AGENTS.md` if it exists.
   - **Linters are opt-in**: Do NOT add heavy ESLint/Oxlint AST plugins, import-boundary linters, or contrast math parsers unless requested. If the user wants lightweight guardrails, offer a single zero-dependency ~50-line Node script (`scripts/design_lint.mjs`) that flags raw hex/rgb/oklch, `dark:`, `cubic-bezier(`, `ease-in`, `scale(0)`, and `transition-all` outside `src/styles/themes/`.

7. **Verify**:
   - Run the project's typecheck and production build (`npm run build` / `tsc --noEmit`).
   - Grep `src/` (excluding `src/styles/themes/` and `src/context/themes.ts`) to confirm zero leftover `dark:`, raw hex/rgb/oklch colors, `cubic-bezier(`, `ease-in`, `scale(0)`, or `transition-all`.
   - Verify theme switching (light ↔ dark / named themes) and reload persistence produce no flash and no broken contrast on page, cards, or popovers.

## Completion Checklist

End your final reply with this short checklist (check only what is actually done and verified; briefly list removed legacy files/wrappers and anything you could not verify):

- [ ] Theme & token layers wired (`base.css`, `tokens.css`, themes, `themes/index.css`, `theme-init.js`, `index.css` first in `main.tsx`)
- [ ] UI primitives in `src/components/ui/` created and styled via `data-slot` tokens
- [ ] Existing screens migrated (zero leftover `dark:`, raw colors, `cubic-bezier(`, `ease-in`, `scale(0)`, `transition-all`)
- [ ] Legacy styling cleaned up (old theme code, unused CSS files, duplicate wrappers, dead tokens removed)
- [ ] `DESIGN.md` written (and `AGENTS.md` updated if it exists)
- [ ] Build & typecheck pass
