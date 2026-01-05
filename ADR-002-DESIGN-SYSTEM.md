# ADR-002: Component Design System

## Status
ACCEPTED

## Context
A healthcare application needs a consistent, professional visual language that inspires trust while remaining accessible and usable. Components must be reusable across features while allowing feature-specific customization.

## Decision
Establish a hierarchical component system with shared primitives, feature components, and clear variant patterns.

## Design Tokens

### Color Palette
```typescript
// tailwind.config.ts
colors: {
  // Primary / Brand - Blue medical theme
  primary: {
    DEFAULT: "#1C6DD0",  // Main brand blue
    dark: "#0D1B2A",     // Dark blue for contrast
    light: "#E4F0FB",    // Light blue for backgrounds
  },
  
  // Neutrals - Clean medical aesthetic
  neutral: {
    0: "#FFFFFF",        // Pure white
    50: "#F5F7FA",       // Page backgrounds
    200: "#E0E5EB",      // Borders
    700: "#4E5968",      // Secondary text
    900: "#1F2A37",      // Primary text
  },
  
  // Semantic Accents
  accent: {
    teal: "#1EA6A6",     // Success, positive actions
    green: "#27AE60",    // Confirmed, complete
    amber: "#F2C94C",    // Warnings, attention
    orange: "#F2994A",   // Moderate alerts
    red: "#EB5757",      // Errors, critical
    purple: "#5A4FCF",   // Premium features
  },
}
```

### Typography
- Font: Inter (system fallbacks)
- Headings: `font-semibold text-neutral-900`
- Body: `text-neutral-700` or `text-neutral-600`
- Small/Captions: `text-xs text-neutral-500`

### Spacing & Sizing
- Border Radius: `rounded-lg` (8px) for inputs, `rounded-xl` (12px) for cards
- Padding: Cards `p-6`, Inputs `px-4 py-2.5`
- Max Container: `1280px`

## Component Hierarchy

### Level 1: Primitives (`components/common/`)

#### Card
```typescript
interface CardProps {
  children: ReactNode;
  className?: string;
  hover?: boolean;           // Adds hover shadow
  padding?: "none" | "sm" | "md" | "lg";
}
```

Usage patterns:
```tsx
// Standard card
<Card>Content</Card>

// Interactive card
<Card hover>Click me</Card>

// Custom styling
<Card className="bg-gradient-to-br from-primary-light/50 to-white">
  Gradient background
</Card>
```

#### Badge
```typescript
interface BadgeProps {
  children: ReactNode;
  variant?: "default" | "primary" | "success" | "warning" | "danger" | "info";
  size?: "sm" | "md" | "lg";
}
```

Variant meanings:
- `default`: Neutral information
- `primary`: Brand-related, emphasis
- `success`: Positive states (Recruiting, Match)
- `warning`: Caution states (Closing Soon, Partial Match)
- `danger`: Negative states (Terminated, No Match)
- `info`: Informational (Phase indicators, study type)

### Level 2: Feature Components (`components/[feature]/`)

Feature components compose primitives and add domain logic.

#### Variant Pattern
Components support multiple visual modes via `variant` prop:
```typescript
interface ComponentProps {
  variant?: "card" | "compact" | "inline" | "detailed";
}
```

Standard variants:
- `card`: Full card with header, body, actions
- `compact`: Minimal footprint, essential info only
- `inline`: Flows with text, no container
- `detailed`: Expanded view with all information

Example implementation:
```typescript
export function MatchScore({ variant = "card" }: MatchScoreProps) {
  if (variant === "badge") {
    return <Badge>...</Badge>;
  }
  
  if (variant === "compact") {
    return <div className="flex items-center gap-2">...</div>;
  }
  
  // Default card variant
  return <Card>...</Card>;
}
```

### Level 3: Page Compositions (`app/[feature]/`)

Pages compose feature components into complete UIs:
```typescript
// Server component fetches data
export default async function Page() {
  const data = await fetchData();
  return <PageClient initialData={data} />;
}

// Client component handles interactivity
"use client";
export function PageClient({ initialData }) {
  const [state, setState] = useState(initialData);
  return (
    <main>
      <HeroSection />
      <ContentSection data={state} />
      <Sidebar />
    </main>
  );
}
```

## Layout Patterns

### Two-Column Layout (Sidebar + Content)
```tsx
<div className="grid gap-8 lg:grid-cols-[320px_1fr]">
  {/* Left sidebar - fixed width */}
  <div className="space-y-6">
    <SidebarComponentA />
    <SidebarComponentB />
  </div>
  
  {/* Right content - flexible */}
  <div>
    <MainContent />
  </div>
</div>
```

### Hero Section Pattern
```tsx
<section className="relative overflow-hidden bg-gradient-to-br from-primary-dark via-primary to-primary-dark">
  {/* Background pattern */}
  <div className="absolute inset-0 opacity-10">...</div>
  
  {/* Content */}
  <div className="relative mx-auto max-w-7xl px-4 py-16">
    <div className="grid lg:grid-cols-2 gap-12 items-center">
      <div>{/* Text content */}</div>
      <div>{/* Visual content */}</div>
    </div>
  </div>
  
  {/* Bottom wave */}
  <div className="absolute bottom-0 left-0 right-0">
    <svg>...</svg>
  </div>
</section>
```

### Card Grid Patterns
```tsx
// Two columns
<div className="grid sm:grid-cols-2 gap-4">

// Responsive grid
<div className="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">

// List layout
<div className="space-y-4">
```

## Icon Usage
- Library: Lucide React
- Size standards: `h-4 w-4` (small), `h-5 w-5` (default), `h-6 w-6` (large)
- Color: Match text color or use `text-neutral-400` for decorative
- Always include meaningful icons in interactive elements

## CSS Utility Classes

### Global Classes (globals.css)
```css
.container-app { @apply mx-auto max-w-container px-4 sm:px-6 lg:px-8; }
.btn-primary { @apply inline-flex items-center justify-center rounded-lg bg-primary px-4 py-2 text-sm font-medium text-white...; }
.btn-secondary { @apply inline-flex items-center justify-center rounded-lg border border-neutral-200 bg-white px-4 py-2...; }
.input { @apply w-full rounded-lg border border-neutral-200 bg-white px-4 py-2.5...; }
.label { @apply block text-sm font-medium text-neutral-700 mb-1.5; }
```

## Consequences

### Positive
- Consistent visual language across features
- Components are reusable and composable
- Variants allow flexibility without code duplication
- Easy to maintain brand consistency

### Negative
- Learning curve for variant system
- Risk of over-componentization
- Need discipline to use existing components vs creating new ones
