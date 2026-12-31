# Reference Templates

Use these templates as the exact formatting, naming, and CSS cascade reference. Include only the token groups and primitives the target project actually uses; keep the naming pattern, selector specificity, fallback chains, and `color-mix(in oklab, ...)` conventions intact.

## Token Naming Rules

- **Semantic base palette** (`base.css`): `--background`, `--foreground`, `--card`, `--popover`, `--primary`, `--secondary`, `--muted`, `--accent`, `--destructive`, `--border`, `--input`, `--ring`, `--radius`.
- **Role tokens** (`tokens.css`): `--<component>-<variant>-<property>-<state>` (e.g. `--button-primary-bg-hover`, `--button-outline-border-focus`, `--input-shadow-invalid`).
- **Fallback chains**: Chain state tokens (`-active` → `-hover` → rest) so a theme overriding only `-bg-hover` automatically updates `-bg-active` too.
- **Theme-local palette helpers** (`<theme>.css`): Prefix raw theme-internal colors with `--t-*` (e.g. `--t-line`, `--t-bg-hard`, `--t-accent-dim`) so theme files stay DRY without adding to the global token contract.
- **Color derivation**: Prefer `color-mix(in oklab, var(--token) N%, transparent)` over hardcoded alpha values.

---

## 1. `src/styles/themes/base.css`

```css
:root {
  --radius: 0.625rem;
  --background: oklch(0.985 0 0);
  --foreground: oklch(0.145 0 0);
  --card: oklch(1 0 0);
  --card-foreground: oklch(0.145 0 0);
  --popover: oklch(1 0 0);
  --popover-foreground: oklch(0.145 0 0);
  --primary: oklch(0.205 0 0);
  --primary-foreground: oklch(0.985 0 0);
  --secondary: oklch(0.955 0 0);
  --secondary-foreground: oklch(0.205 0 0);
  --muted: oklch(0.955 0 0);
  --muted-foreground: oklch(0.556 0 0);
  --accent: oklch(0.955 0 0);
  --accent-foreground: oklch(0.205 0 0);
  --destructive: oklch(0.577 0.245 27.325);
  --border: oklch(0.922 0 0);
  --input: oklch(0.922 0 0);
  --ring: oklch(0.708 0 0);
}

:where(html).dark {
  --background: oklch(0.265 0.006 95);
  --foreground: oklch(0.9 0.006 95);
  --card: oklch(0.3 0.007 95);
  --card-foreground: oklch(0.9 0.006 95);
  --popover: oklch(0.34 0.008 95);
  --popover-foreground: oklch(0.92 0.006 95);
  --primary: oklch(0.86 0.01 95);
  --primary-foreground: oklch(0.22 0.006 95);
  --secondary: oklch(0.34 0.008 95);
  --secondary-foreground: oklch(0.92 0.006 95);
  --muted: oklch(0.34 0.008 95);
  --muted-foreground: oklch(0.7 0.008 95);
  --accent: oklch(0.34 0.008 95);
  --accent-foreground: oklch(0.94 0.006 95);
  --destructive: oklch(0.704 0.191 22.216);
  --border: oklch(0.9 0.008 95 / 13%);
  --input: oklch(0.9 0.008 95 / 17%);
  --ring: oklch(0.78 0.02 95);
}
```

---

## 2. `src/styles/themes/tokens.css`

```css
:root,
[data-palette] {
  --page-lift: oklch(1 0 0 / 70%);
  --surface-lit-edge: inset 0 1px 0 oklch(1 0 0 / 60%);
  --surface-shadow: 0 1px 2px oklch(0 0 0 / 5%), 0 12px 32px -16px oklch(0 0 0 / 12%);
  --hover-fill: oklch(0 0 0 / 5%);
  --well-fill: color-mix(in oklab, var(--background) 60%, transparent);

  --control-lift: 0 1px 3px 0 rgb(0 0 0 / 10%), 0 1px 2px -1px rgb(0 0 0 / 10%);
  --float-shadow: 0 4px 6px -1px rgb(0 0 0 / 10%), 0 2px 4px -2px rgb(0 0 0 / 10%);
  --toast-shadow: 0 10px 15px -3px rgb(0 0 0 / 10%), 0 4px 6px -4px rgb(0 0 0 / 10%);
  --toast-bg: var(--background);
  --dialog-shadow: 0 20px 25px -5px rgb(0 0 0 / 10%), 0 8px 10px -6px rgb(0 0 0 / 10%);
  --overlay-bg: rgb(0 0 0 / 40%);
  --warning: oklch(0.769 0.188 70.08);
  --warning-foreground: oklch(0.473 0.137 46.201);

  --focus-width: 2px;
  --focus-color: var(--ring);
  --focus-offset: 2px;

  --ease-out-strong: cubic-bezier(0.23, 1, 0.32, 1);
  --ease-drawer: cubic-bezier(0.32, 0.72, 0, 1);
  --wait-loop: 1.4s;
  --swap: 180ms var(--ease-out-strong);
  --swap-blur: 3px;
  --enter: 200ms var(--ease-out-strong);
  --enter-rise: 4px;
  --enter-blur: 2px;
  --disclosure: 240ms var(--ease-out-strong);
  --hover-fade: 120ms;
  --hover-glide: 150ms;
  --press: 160ms;
  --press-transform: scale(0.97);
  --row-press-transform: scale(0.995);
  --surface-in-scale: 0.98;
  --surface-in-duration: 180ms;
  --surface-in-ease: var(--ease-out-strong);
  --surface-out-duration: calc(var(--surface-in-duration) * 2 / 3);

  --radius-full: 9999px;
  --pill-radius: var(--radius-full);
  --card-radius: calc(var(--radius) + 4px);
  --inner-radius: min(var(--radius), var(--card-radius));

  --button-radius: calc(var(--radius) - 2px);
  --button-weight: 500;
  --button-tracking: normal;
  --button-case: none;
  --button-opacity-disabled: 0.5;
  --button-primary-bg: var(--primary);
  --button-primary-fg: var(--primary-foreground);
  --button-primary-shadow: none;
  --button-primary-bg-hover: color-mix(in oklab, var(--primary) 90%, transparent);
  --button-primary-fg-hover: var(--button-primary-fg);
  --button-primary-shadow-hover: var(--button-primary-shadow);
  --button-primary-bg-active: var(--button-primary-bg-hover);
  --button-primary-fg-active: var(--button-primary-fg-hover);
  --button-primary-shadow-active: var(--button-primary-shadow-hover);
  --button-primary-focus-color: var(--focus-color);
  --button-outline-bg: var(--background);
  --button-outline-fg: currentColor;
  --button-outline-border: var(--border);
  --button-outline-shadow: 0 1px 2px 0 rgb(0 0 0 / 5%);
  --button-outline-bg-hover: var(--button-outline-bg);
  --button-outline-fg-hover: var(--button-outline-fg);
  --button-outline-border-hover: var(--button-outline-border);
  --button-outline-shadow-hover: var(--button-outline-shadow);
  --button-outline-bg-active: var(--button-outline-bg-hover);
  --button-outline-shadow-active: var(--button-outline-shadow-hover);
  --button-outline-border-focus: var(--button-outline-border);
  --button-ghost-bg-hover: var(--hover-fill);
  --button-ghost-fg-hover: var(--accent-foreground);
  --button-ghost-shadow-hover: none;
  --button-ghost-bg-active: var(--button-ghost-bg-hover);
  --button-ghost-shadow-active: var(--button-ghost-shadow-hover);
  --button-danger-bg: var(--destructive);
  --button-danger-fg: #fff;
  --button-danger-shadow: none;
  --button-danger-bg-hover: color-mix(in oklab, var(--destructive) 90%, transparent);
  --button-danger-fg-hover: var(--button-danger-fg);
  --button-danger-shadow-hover: var(--button-danger-shadow);

  --input-radius: calc(var(--radius) - 2px);
  --input-bg: transparent;
  --input-fg: currentColor;
  --input-border: var(--input);
  --input-shadow: 0 1px 2px 0 rgb(0 0 0 / 5%);
  --input-placeholder-fg: var(--muted-foreground);
  --input-caret: auto;
  --input-border-focus: var(--ring);
  --input-shadow-focus: 0 0 0 3px color-mix(in oklab, var(--ring) 50%, transparent), 0 1px 2px 0 rgb(0 0 0 / 5%);
  --input-border-invalid: var(--destructive);
  --input-shadow-invalid: var(--input-shadow);
  --input-shadow-invalid-focus: var(--input-shadow-invalid);
  --checkbox-radius: min(4px, var(--inner-radius));
  --checkbox-border: var(--muted-foreground);
  --switch-thumb-off: var(--foreground);

  --menu-bg: var(--popover);
  --menu-border: var(--border);
  --menu-radius: calc(var(--radius) + 4px);
  --menu-item-radius: calc(var(--menu-radius) - 4px);
  --menu-shadow: 0 10px 15px -3px rgb(0 0 0 / 10%), 0 4px 6px -4px rgb(0 0 0 / 10%);
  --menu-item-bg-hover: var(--hover-fill);
  --menu-item-shadow-hover: none;
  --menu-item-outline-focus: var(--focus-width) solid var(--focus-color);

  --selection-bg: Highlight;
  --selection-fg: HighlightText;
}

:root {
  --popover-muted-foreground: var(--muted-foreground);
  --popover-muted: var(--muted);
  --popover-primary: var(--primary);
  --popover-primary-foreground: var(--primary-foreground);
  --popover-border: var(--border);
  --popover-input: var(--input);
  --popover-destructive: var(--destructive);
  --popover-hover-fill: var(--hover-fill);
}

:where(html).dark,
:where(.dark) [data-palette] {
  color-scheme: dark;
  --warning-foreground: oklch(0.924 0.12 95.746);
  --toast-bg: var(--popover);
  --page-lift: oklch(1 0 0 / 3.5%);
  --surface-lit-edge: inset 0 1px 0 oklch(1 0 0 / 5%);
  --surface-shadow: 0 1px 2px oklch(0 0 0 / 12%), 0 12px 32px -16px oklch(0 0 0 / 35%);
  --hover-fill: oklch(1 0 0 / 7%);
  --button-outline-bg: color-mix(in oklab, var(--input) 30%, transparent);
  --button-outline-border: var(--input);
  --button-danger-bg: color-mix(in oklab, var(--destructive) 60%, transparent);
}
```

---

## 3. `src/styles/themes/<theme-id>.css`

Two blocks only:
1. `[data-theme='<id>']` — token overrides (never `:root[data-theme]`, so `[data-palette='popover']` can re-evaluate derived tokens).
2. Optional `:root[data-theme='<id>']` — rare decorations unique to this theme.

```css
[data-theme='matte-black'] {
  --radius: 0.25rem;
  --card-radius: 2px;
  --pill-radius: 2px;
  --t-line: #333333;

  --background: #121212;
  --foreground: #bebebe;
  --card: #161616;
  --card-foreground: #bebebe;
  --popover: #1a1a1a;
  --popover-foreground: #d6d6d6;
  --primary: #e68e0d;
  --primary-foreground: #121212;
  --secondary: #1e1e1e;
  --secondary-foreground: #d6d6d6;
  --muted: #1e1e1e;
  --muted-foreground: #8a8a8d;
  --accent: #222;
  --accent-foreground: #eaeaea;
  --border: #262626;
  --input: #3a3a3a;
  --ring: #e68e0d;
  --destructive: #d35f5f;

  --hover-fill: var(--border);
  --page-lift: #0000;
  --surface-lit-edge: 0 0 #0000;
  --surface-shadow: 0 0 #0000;
  --selection-bg: var(--primary);
  --selection-fg: var(--background);

  --hover-fade: 80ms;
  --press: 100ms;
  --press-transform: scale(0.98);
  --surface-in-scale: 1;
  --surface-in-duration: 120ms;

  --button-radius: 2px;
  --button-primary-bg-hover: #f59e0b;
  --button-primary-bg-active: #c77a0b;
  --button-primary-focus-color: var(--accent-foreground);
  --button-outline-bg: transparent;
  --button-outline-fg: var(--foreground);
  --button-outline-border: var(--input);
  --button-outline-shadow: none;
  --button-outline-fg-hover: var(--accent-foreground);
  --button-outline-border-hover: var(--primary);
  --button-outline-bg-active: var(--muted);
  --button-ghost-bg-active: var(--t-line);
  --button-danger-bg: color-mix(in oklab, var(--destructive) 14%, transparent);
  --button-danger-fg: var(--destructive);
  --button-danger-shadow: inset 0 0 0 1px var(--destructive);
  --button-danger-bg-hover: var(--destructive);
  --button-danger-fg-hover: var(--background);

  --input-radius: 2px;
  --input-bg: #0d0d0d;
  --input-border: var(--t-line);
  --input-shadow: none;
  --input-border-focus: var(--primary);
  --input-shadow-focus: inset 0 -2px 0 var(--primary);
  --input-shadow-invalid: inset 0 -2px 0 var(--destructive);

  --menu-border: #2a2a2a;
  --menu-radius: 2px;
  --menu-shadow: 0 12px 32px -8px rgb(0 0 0 / 70%);
  --menu-item-shadow-hover: inset 2px 0 0 var(--primary);
}

:root[data-theme='matte-black'] {
  & .section-header > span:first-child::before {
    content: '';
    display: inline-block;
    width: 6px;
    height: 6px;
    margin-right: 8px;
    background: var(--primary);
  }
}
```

For a theme with an **inverted popover** (e.g., light popover on dark page), set concrete `--popover-*` values inside `[data-theme='<id>']` (never referencing the page token back, e.g. `--popover-primary: #2d4f67`, not `var(--primary)`).

---

## 4. `src/styles/themes/index.css`

```css
@import './base.css';
@import './tokens.css';
@import './matte-black.css';
/* import additional themes here */

:root [data-palette='popover'],
:root.dark [data-palette='toast'] {
  --foreground: var(--popover-foreground);
  --muted-foreground: var(--popover-muted-foreground);
  --muted: var(--popover-muted);
  --primary: var(--popover-primary);
  --primary-foreground: var(--popover-primary-foreground);
  --border: var(--popover-border);
  --input: var(--popover-input);
  --destructive: var(--popover-destructive);
  --hover-fill: var(--popover-hover-fill);
}
```

---

## 5. `src/main.tsx` & `src/index.css`

`src/main.tsx`:
```tsx
import './index.css'
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import App from './App'
```

`src/index.css`:
```css
@import 'tailwindcss';
@import './styles/themes/index.css';
@import './components/ui/button.css';
@import './components/ui/input.css';

@custom-variant can-hover (@media (hover: hover) and (pointer: fine));

@layer base {
  * {
    @apply border-border;
  }

  body {
    @apply bg-background text-foreground;
  }

  :focus-visible {
    outline: var(--focus-width) solid var(--focus-color);
    outline-offset: var(--focus-offset);
  }

  [tabindex='-1']:focus-visible {
    outline: none;
  }
}

@theme inline {
  --radius-sm: calc(var(--radius) - 4px);
  --radius-md: calc(var(--radius) - 2px);
  --radius-lg: var(--inner-radius);
  --radius-xl: var(--card-radius);
  --radius-pill: var(--pill-radius);
  --color-background: var(--background);
  --color-foreground: var(--foreground);
  --color-card: var(--card);
  --color-card-foreground: var(--card-foreground);
  --color-popover: var(--popover);
  --color-popover-foreground: var(--popover-foreground);
  --color-primary: var(--primary);
  --color-primary-foreground: var(--primary-foreground);
  --color-secondary: var(--secondary);
  --color-secondary-foreground: var(--secondary-foreground);
  --color-muted: var(--muted);
  --color-muted-foreground: var(--muted-foreground);
  --color-accent: var(--accent);
  --color-accent-foreground: var(--accent-foreground);
  --color-destructive: var(--destructive);
  --color-border: var(--border);
  --color-input: var(--input);
  --color-ring: var(--ring);
  --color-hover-fill: var(--hover-fill);
  --color-well-fill: var(--well-fill);
  --color-overlay: var(--overlay-bg);
  --color-warning: var(--warning);
  --color-warning-foreground: var(--warning-foreground);
  --shadow-control-lift: var(--control-lift);
  --shadow-float: var(--float-shadow);
  --shadow-dialog: var(--dialog-shadow);
}

::view-transition-group(root),
::view-transition-old(root),
::view-transition-new(root) {
  animation-duration: 200ms;
}

:root[data-theme-switching] *,
:root[data-theme-switching] *::before,
:root[data-theme-switching] *::after {
  transition: none !important;
}

@layer components {
  .focus-ring {
    outline: none;
  }

  .focus-ring:focus-visible,
  .focus-ring-within:has(:focus-visible) {
    outline: var(--focus-width) solid var(--focus-color);
    outline-offset: var(--focus-offset);
  }
}

.hover-transition {
  transition:
    background-color var(--hover-fade) ease,
    border-color var(--hover-fade) ease,
    color var(--hover-fade) ease,
    box-shadow var(--hover-fade) ease;
}

.press-scale {
  transition:
    transform var(--press) var(--ease-out-strong),
    background-color var(--hover-fade) ease,
    border-color var(--hover-fade) ease,
    color var(--hover-fade) ease,
    box-shadow var(--hover-fade) ease,
    opacity var(--hover-fade) ease;
}

.press-scale:active:not(:disabled):not([aria-disabled='true']) {
  transform: var(--press-transform);
}

@media (prefers-reduced-motion: reduce) {
  .press-scale:active:not(:disabled):not([aria-disabled='true']) {
    transform: none;
  }
}
```

---

## 6. Button Primitive (`src/components/ui/button*`)

`button_style.ts`:
```ts
import { cn } from '@/lib/utils'

const buttonBaseClassName =
  'press-scale inline-flex shrink-0 items-center justify-center gap-2 whitespace-nowrap text-sm disabled:pointer-events-none [&_svg]:pointer-events-none [&_svg:not([class*=size-])]:size-4 [&_svg]:shrink-0'

const buttonSizeClassNames = {
  default: 'h-9 px-4 py-2 has-[>svg]:px-3',
  sm: 'h-8 gap-1.5 px-3 has-[>svg]:px-2.5',
  xs: 'h-6 gap-1 px-1.5 text-xs',
  menu: 'h-auto w-full justify-start gap-2 px-3 py-2',
  icon: 'size-9',
  'icon-sm': 'size-8',
} as const

export type ButtonStyle = {
  variant?: 'default' | 'destructive' | 'outline' | 'ghost'
  size?: keyof typeof buttonSizeClassNames
  tone?: 'muted' | 'destructive'
  shape?: 'pill'
}

export const buttonClassName = ({ size = 'default' }: ButtonStyle = {}) =>
  cn(buttonBaseClassName, buttonSizeClassNames[size])

export const buttonDataAttributes = ({ variant = 'default', size = 'default', tone, shape }: ButtonStyle = {}) => ({
  'data-slot': 'button',
  'data-variant': variant,
  'data-size': size,
  'data-tone': tone,
  'data-shape': shape,
})
```

`button.tsx`:
```tsx
import * as React from 'react'
import { cn } from '@/lib/utils'
import { buttonClassName, buttonDataAttributes } from './button_style'
import type { ButtonStyle } from './button_style'

type ButtonProps = React.ComponentProps<'button'> & ButtonStyle

export const Button = React.forwardRef<HTMLButtonElement, ButtonProps>(function Button(
  { className, variant, size, tone, shape, type = 'button', ...props },
  ref,
) {
  return (
    <button
      ref={ref}
      type={type}
      {...buttonDataAttributes({ variant, size, tone, shape })}
      className={cn(buttonClassName({ size }), className)}
      {...props}
    />
  )
})
```

`button.css` (imported from `src/index.css`):
```css
@layer components {
  [data-slot='button'] {
    border-radius: var(--button-radius);
    outline: none;
    font-weight: var(--button-weight);
    letter-spacing: var(--button-tracking);
    text-transform: var(--button-case);
  }

  [data-slot='button']:focus-visible {
    outline: var(--focus-width) solid var(--focus-color);
    outline-offset: var(--focus-offset);
  }

  [data-slot='button']:disabled,
  [data-slot='button'][aria-disabled='true'] {
    opacity: var(--button-opacity-disabled);
  }

  [data-slot='button'][data-variant='default'] {
    background: var(--button-primary-bg);
    color: var(--button-primary-fg);
    box-shadow: var(--button-primary-shadow);
  }

  [data-slot='button'][data-variant='default']:focus-visible {
    outline-color: var(--button-primary-focus-color);
  }

  [data-slot='button'][data-variant='outline'] {
    border: 1px solid var(--button-outline-border);
    background: var(--button-outline-bg);
    color: var(--button-outline-fg);
    box-shadow: var(--button-outline-shadow);
  }

  [data-slot='button'][data-variant='destructive'] {
    background: var(--button-danger-bg);
    color: var(--button-danger-fg);
    box-shadow: var(--button-danger-shadow);
  }

  @media (hover: hover) and (pointer: fine) {
    [data-slot='button'][data-variant='default']:not([aria-disabled='true']):hover {
      background: var(--button-primary-bg-hover);
      color: var(--button-primary-fg-hover);
      box-shadow: var(--button-primary-shadow-hover);
    }

    [data-slot='button'][data-variant='outline']:not([aria-disabled='true']):hover {
      border-color: var(--button-outline-border-hover);
      background: var(--button-outline-bg-hover);
      color: var(--button-outline-fg-hover);
      box-shadow: var(--button-outline-shadow-hover);
    }

    [data-slot='button'][data-variant='ghost']:not([aria-disabled='true']):is(:hover, [data-state='open']) {
      background: var(--button-ghost-bg-hover);
      color: var(--button-ghost-fg-hover);
      box-shadow: var(--button-ghost-shadow-hover);
    }

    [data-slot='button'][data-variant='destructive']:not([aria-disabled='true']):hover {
      background: var(--button-danger-bg-hover);
      color: var(--button-danger-fg-hover);
      box-shadow: var(--button-danger-shadow-hover);
    }
  }

  [data-slot='button'][data-shape='pill'] {
    border-radius: var(--pill-radius);
  }

  [data-slot='button'][data-tone='muted'] {
    color: var(--muted-foreground);
  }

  [data-slot='button'][data-tone='destructive'] {
    color: var(--destructive);
  }

  [data-slot='button'][data-variant='default']:active:not(:disabled):not([aria-disabled='true']) {
    background: var(--button-primary-bg-active);
    color: var(--button-primary-fg-active);
    box-shadow: var(--button-primary-shadow-active);
  }

  [data-slot='button'][data-variant='outline']:active:not(:disabled):not([aria-disabled='true']) {
    background: var(--button-outline-bg-active);
    box-shadow: var(--button-outline-shadow-active);
  }

  [data-slot='button'][data-variant='ghost']:active:not(:disabled):not([aria-disabled='true']) {
    background: var(--button-ghost-bg-active);
    box-shadow: var(--button-ghost-shadow-active);
  }
}
```

---

## 7. Token Reader & `cn()` Helpers

`src/lib/design_token.ts`:
```ts
export const designToken = (name: `--${string}`, element: Element = document.documentElement) =>
  getComputedStyle(element).getPropertyValue(name).trim()

export const designDuration = (name: `--${string}`, element: Element = document.documentElement) => {
  const value = getComputedStyle(element).getPropertyValue(name).trim()
  const amount = Number.parseFloat(value)
  return value.endsWith('ms') ? amount : value.endsWith('s') ? amount * 1000 : amount
}
```

`src/lib/utils.ts`:
```ts
import { clsx } from 'clsx'
import type { ClassValue } from 'clsx'
import { extendTailwindMerge } from 'tailwind-merge'

const twMerge = extendTailwindMerge({
  extend: {
    theme: {
      radius: ['pill'],
      shadow: ['control-lift', 'float', 'dialog'],
    },
  },
})

export const cn = (...inputs: ClassValue[]) => twMerge(clsx(inputs))
```
