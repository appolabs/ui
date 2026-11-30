# @appolabs/ui

The React components of Appo's dashboard and website: Radix UI primitives styled with
Tailwind CSS, a glass variant for translucent surfaces, and light and dark
themes driven by CSS variables.

## Installation

```bash
npm install @appolabs/ui
# or
yarn add @appolabs/ui
# or
pnpm add @appolabs/ui
```

Peer dependencies: `react` and `react-dom` 18 or 19, and `tailwindcss`. The root
entry, `@appolabs/ui`, imports `react-hook-form` and `recharts`, so install both
when you import from it. With single-component imports you need them only for
`Form` (`react-hook-form`) and `Chart` (`recharts`).

## Setup

### 1. Import the CSS variables

Import the variables in your main stylesheet, before the Tailwind directives:

```css
/* app.css or globals.css */
@import '@appolabs/ui/styles/variables.css';

@tailwind base;
@tailwind components;
@tailwind utilities;
```

`@appolabs/ui/styles/globals.css` is also available: the Tailwind directives,
base border and body colours, and a `hide-scrollbar` utility.

### 2. Configure Tailwind CSS

Add the preset, and include the package in `content` so Tailwind keeps the
classes the components use:

```js
// tailwind.config.js
import { appolabsUIPreset } from '@appolabs/ui/tailwind';

export default {
  presets: [appolabsUIPreset],
  content: [
    // ... your content paths
    './node_modules/@appolabs/ui/dist/**/*.{js,cjs}',
  ],
  // ... rest of your config
};
```

The preset adds:

- Theme colours (`primary`, `secondary`, `muted`, `accent`, `destructive` and
  the rest of the shadcn/ui set), read from the CSS variables
- Appo brand colours under `appo`
- Glass colours, blur and shadow (`bg-glass`, `backdrop-blur-glass`,
  `shadow-glass` and their variants)
- Animations: `accordion-down`, `accordion-up`, `gradient`, `float`,
  `glow-pulse`, `shimmer`, `fade-in-up`, `scale-in`, `pulse-slow`
- Radius tokens, `darkMode: ['class']` and the `tailwindcss-animate` plugin

### 3. Add the Toaster

Render `<Toaster />` once at the root of your app for toast notifications:

```tsx
// app.tsx or layout.tsx
import { Toaster } from '@appolabs/ui';

function App({ children }) {
  return (
    <>
      {children}
      <Toaster />
    </>
  );
}
```

## Usage

### Basic components

```tsx
import { Button, Card, Input } from '@appolabs/ui';

function MyForm() {
  return (
    <Card>
      <Input placeholder="Enter your email" />
      <Button>Submit</Button>
    </Card>
  );
}
```

### Glass components

Glass components have a translucent background with backdrop blur:

```tsx
import { Button, GlassCard, Input } from '@appolabs/ui';

function AuthForm() {
  return (
    <GlassCard variant="auth" padding="lg">
      <Input variant="glass" placeholder="Email" />
      <Input variant="glass" type="password" placeholder="Password" />
      <Button>Sign in</Button>
    </GlassCard>
  );
}
```

`GlassCard` variants: `default`, `elevated`, `subtle`, `interactive`, `hero`,
`stat`, `auth`. Padding: `none` (default), `sm`, `default`, `lg`.

### Toast notifications

```tsx
import { Button, useToast } from '@appolabs/ui';

function MyComponent() {
  const { toast } = useToast();

  const handleClick = () => {
    toast({
      title: 'Saved',
      description: 'Your changes are live.',
      variant: 'default', // or 'destructive'
    });
  };

  return <Button onClick={handleClick}>Save</Button>;
}
```

### Importing one component

Every component also has its own entry point:

```tsx
import { CookieBanner } from '@appolabs/ui/cookie-banner';
```

A single-component import loads only that component, so it does not need
`react-hook-form` or `recharts` unless the component is `Form` or `Chart`. Component files ship with the `"use client"` directive.

## Components

Exported from `@appolabs/ui`:

| Group | Components |
| --- | --- |
| Layout and navigation | Accordion, Aspect Ratio, Breadcrumb, Carousel, Collapsible, Navigation Menu, Pagination, Resizable, Scroll Area, Separator, Sidebar, Simple Tabs, Tabs |
| Overlays and menus | Alert Dialog, Command, Context Menu, Dialog, Drawer, Dropdown Menu, Hover Card, Menubar, Popover, Sheet, Tooltip |
| Forms | Button, Calendar, Checkbox, Form, Input, Input OTP, Label, Radio Group, Select, Slider, Switch, Textarea, Toggle, Toggle Group |
| Data and feedback | Alert, Avatar, Badge, Banner, Card, Chart, Data Table, Empty State, Progress, Skeleton, Status Badge, Table, Toast, Toaster |
| Chat | Chat Bubble, Chat Composer |
| Glass | Glass Card, Glass Header, Glass Overlay, Glass Tabs; the `glass` variants of Input and Separator |
| Brand and page | Animated Background (with Gradient Orb), Cookie Banner, Logo |

Hooks and utilities: `useToast`, `toast`, `useIsMobile`, `cn`.

## Theme customization

The components read their colours from CSS variables. Override them in your
CSS:

```css
:root {
  --primary: 230 100% 77%;
  --primary-foreground: 230 30% 15%;
  /* ... other variables */
}

.dark {
  --primary: 230 100% 77%;
  --primary-foreground: 230 30% 10%;
  /* ... dark mode variables */
}
```

`@appolabs/ui/styles/variables.css` lists every variable.

## Development

```bash
pnpm lint && pnpm typecheck && pnpm test && pnpm build
```

CI runs the same steps. Every push to `master` publishes a new version to npm:
the release workflow bumps the patch version when the current one is already
tagged, then publishes with provenance and creates a GitHub release.

## License

MIT, see [LICENSE](LICENSE).
