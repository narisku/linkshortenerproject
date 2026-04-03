# UI Components

> **Non-Negotiable:** Every UI element in this app MUST use a **shadcn/ui** component. Never create custom components from scratch. If a shadcn component does not exist yet, add it via the CLI — do not hand-roll it.

## Rules

- **Never create custom UI components.** Always use a shadcn component. If you need one that isn't installed, run `npx shadcn@latest add <component>`.
- **Never build custom UI primitives** (buttons, inputs, dialogs, cards, etc.). shadcn has them — use those.
- **Never edit files in `components/ui/`.** These are managed by the shadcn CLI.
- **No `@radix-ui` packages.** This project uses the `base-nova` style which is built on `@base-ui/react`.
- Import components from `@/components/ui/<component>`.

## Style & Config

- **Style:** `base-nova` (see `components.json`)
- **Icon library:** `lucide-react`
- **Base color:** `neutral` with CSS variables

## Adding a New Component

```bash
npx shadcn@latest add <component-name>
```

The component file will be placed in `components/ui/` automatically. After adding, import and use it — do not modify the generated file.

## Button Variants

The `Button` component (from `@/components/ui/button`) supports these variants:

| Variant | Use case |
|---|---|
| `default` | Primary action |
| `outline` | Secondary / bordered action |
| `secondary` | Lower-emphasis action |
| `ghost` | Minimal, icon-adjacent actions |
| `destructive` | Dangerous or delete actions |
| `link` | Inline text link style |

Sizes: `xs`, `sm`, `default`, `lg`, `icon`.

## Icons

Use `lucide-react` icons. Import directly:

```tsx
import { Link2, Copy, Trash2 } from "lucide-react";
```

Place icons inside `Button` or as standalone elements. SVGs without an explicit `size-*` class default to `size-4`.
