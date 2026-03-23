# AGENTS.md

## Tech Stack

- **Framework:** React 19 + Vite
- **Language:** TypeScript
- **Styling:** Tailwind CSS v4
- **UI Components:** Shadcn UI with Radix UI primitives
- **Icons:** Lucide React
- **Package Manager:** pnpm (v10.32.1)
- **React:** 19

## Build/Lint/Test Commands

```bash
pnpm dev              # Development server
pnpm build            # Production build (runs tsc then vite build)
pnpm lint             # Run ESLint
pnpm preview          # Preview production build
```

## Shadcn UI

- Components are in `src/components/ui/`
- Use the CLI to add new components: `pnpm dlx shadcn@latest add <component>`
- Configuration in `components.json`
- Style: "default" variant, base color: neutral

## Adding New Components

1. For Shadcn components, use the CLI
2. For custom components, create in `src/components/` directory and follow existing patterns

## Theme System

- Custom ThemeProvider in `src/components/theme-provider.tsx`
- Supports light, dark, and system themes
- CSS variables defined in `src/index.css`
- Use `useTheme()` hook to access theme state
