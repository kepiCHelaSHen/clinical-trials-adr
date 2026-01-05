# ADR-001: LEGO Architecture (Zero-Magic Pattern)

## Status
ACCEPTED

## Context
Building a complex healthcare application requires predictable, maintainable code that can be understood and modified by multiple developers (human or AI). Traditional "magic" frameworks often hide complexity, making debugging difficult and coupling components in non-obvious ways.

## Decision
Adopt a "LEGO Block" architecture where each file has a single, predictable responsibility and components snap together through explicit interfaces.

## Principles

### 1. Single Responsibility Per File
- Each file does ONE thing
- File name describes its purpose exactly
- No hidden side effects
- Maximum file length: ~300-400 lines (split if larger)

### 2. Predictable Folder Structure
```
app/                          # Next.js App Router pages
  [feature]/                  # Feature-based routing
    page.tsx                  # Server component (data fetching)
    [FeatureName]Client.tsx   # Client component (interactivity)
    layout.tsx                # Optional layout wrapper

components/
  common/                     # Shared UI primitives
    Card.tsx
    Badge.tsx
    index.ts                  # Barrel exports
  [feature]/                  # Feature-specific components
    ComponentA.tsx
    ComponentB.tsx
    index.ts

lib/
  [feature]/                  # Feature-specific utilities
    types.ts                  # Type definitions
    api.ts                    # API client
    utils.ts                  # Pure utility functions
    index.ts                  # Barrel exports
  [service]-api.ts           # External API clients
```

### 3. Explicit Imports via Barrel Exports
Every folder with multiple files has an `index.ts`:
```typescript
// components/trials/index.ts
export { TrialCard } from "./TrialCard";
export { TrialFilters, type FilterState } from "./TrialFilters";
export { EligibilityChecker, type EligibilityData } from "./EligibilityChecker";
```

Import from barrel, not direct files:
```typescript
// ✅ Good
import { TrialCard, TrialFilters } from "@/components/trials";

// ❌ Bad
import { TrialCard } from "@/components/trials/TrialCard";
```

### 4. Component Patterns

#### Server Components (Default)
- Used for data fetching
- No `"use client"` directive
- Can use async/await directly
- Located in `app/` directory as `page.tsx`

#### Client Components
- Required for interactivity (useState, useEffect, onClick)
- Always start with `"use client"`
- Named as `[Feature]Client.tsx` or component files in `components/`

#### Wrapper Pattern for Providers
```typescript
// app/[feature]/layout.tsx
import { FeatureProviders } from "./FeatureProviders";

export default function FeatureLayout({ children }) {
  return <FeatureProviders>{children}</FeatureProviders>;
}

// app/[feature]/FeatureProviders.tsx
"use client";
export function FeatureProviders({ children }) {
  return (
    <ProviderA>
      <ProviderB>
        {children}
      </ProviderB>
    </ProviderA>
  );
}
```

### 5. Utility Function Patterns

#### Pure Functions Only
```typescript
// lib/trials/eligibility.ts
export function calculateMatch(user: UserProfile, trial: Trial): MatchResult {
  // Pure function - no side effects, same input = same output
}
```

#### Co-located Types
```typescript
// Types live with their utilities
export interface UserProfile { ... }
export interface MatchResult { ... }

export function calculateMatch(user: UserProfile, trial: Trial): MatchResult { ... }
```

### 6. API Integration Pattern
```typescript
// lib/[service]-api.ts
const API_BASE = "https://api.example.com";

// Raw API response types (what the API returns)
export interface APIResponse { ... }

// Normalized types (what our app uses)
export interface NormalizedType { ... }

// Transform function
function transformResponse(raw: APIResponse): NormalizedType { ... }

// Public API functions
export async function fetchData(): Promise<NormalizedType[]> {
  const response = await fetch(`${API_BASE}/endpoint`);
  const data: APIResponse = await response.json();
  return data.map(transformResponse);
}
```

## Consequences

### Positive
- Any file can be understood in isolation
- Easy to find where functionality lives
- Components are reusable and testable
- AI assistants can navigate and modify code predictably
- New developers onboard quickly

### Negative
- More files to manage
- Some boilerplate in index.ts files
- Requires discipline to maintain structure

## Examples

### Finding Functionality
Q: "Where is trial eligibility calculated?"
A: `lib/trials/eligibility.ts` (name matches purpose)

Q: "Where are trial cards rendered?"
A: `components/trials/TrialCard.tsx` or `TrialCardV2.tsx`

Q: "Where is the main trials page?"
A: `app/clinical-trials/page.tsx`
