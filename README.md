# Template Web CSR

A modern [React 19](https://react.dev/) + [Vite](https://vite.dev/) starter template pre-configured with [Tailwind CSS v4](https://tailwindcss.com/) and [Shadcn UI](https://ui.shadcn.com/) components.

## Features

- ⚛️ **React 19** - Latest React with concurrent features.
- ⚡ **Vite** - Fast HMR and build tool.
- 🎨 **Tailwind CSS v4** - The latest version of the utility-first CSS framework.
- 🧩 **Shadcn UI** - Reusable components built using Radix UI and Tailwind CSS.
- 🌓 **Dark Mode** - Built-in light and dark mode support.
- 🔔 **Sonner** - An opinionated toast component for React.
- 📱 **Responsive** - Mobile-first design principles.

## Tech Stack

- **Framework:** [React 19](https://react.dev/) + [Vite](https://vite.dev/)
- **Styling:** [Tailwind CSS v4](https://tailwindcss.com/)
- **UI Components:** [Shadcn UI](https://ui.shadcn.com/) (Radix UI)
- **Icons:** [Lucide React](https://lucide.dev/)
- **Router:** [React Router DOM](https://reactrouter.com/)
- **Language:** [TypeScript](https://www.typescriptlang.org/)

## Getting Started

First, run the development server:

```bash
npm run dev
# or
pnpm dev
```

Open [http://localhost:5173](http://localhost:5173) with your browser to see the result.

You can start editing the page by modifying `src/pages/Home.tsx`. The page auto-updates as you edit the file.

## Project Structure

```
src/
├── components/
│   ├── ui/              # Shadcn UI components
│   ├── mode-toggle.tsx  # Theme toggle component
│   └── theme-provider.tsx
├── pages/
│   └── Home.tsx         # Home page
├── lib/
│   └── utils.ts         # Utility functions
├── main.tsx             # Entry point
├── router.tsx           # Router configuration
└── index.css            # Global styles with CSS variables
```

## Shadcn UI

- Components are in `src/components/ui/`
- Use the CLI to add new components: `pnpm dlx shadcn@latest add <component>`
- Configuration in `components.json`
