# ADR-003: State Management & Data Flow

## Status
ACCEPTED

## Context
A clinical trials application needs to manage multiple types of state: server data (trials from API), UI state (filters, pagination), user context (saved trials, profile), and derived state (match scores, insights). Clear patterns prevent state synchronization bugs and unnecessary re-renders.

## Decision
Use a layered state management approach: React Context for cross-cutting concerns, component state for UI, and server components for initial data.

## State Categories

### 1. Server State (API Data)
- Fetched in Server Components
- Passed to Client Components as props
- Refreshed via client-side fetch when filters change

```typescript
// Server Component (page.tsx)
export default async function Page() {
  const initialData = await fetchTrials({ status: "Recruiting" });
  return <TrialsExplorer initialTrials={initialData.trials} />;
}

// Client Component refreshes data
const fetchTrials = useCallback(async (filters: FilterState) => {
  setIsLoading(true);
  const response = await fetch(`/api/trials?${params}`);
  const data = await response.json();
  setTrials(data.trials);
  setIsLoading(false);
}, []);
```

### 2. UI State (Component Local)
Managed with `useState` in the component that owns it:
- Filters, sort order
- Pagination (currentPage, pageTokenHistory)
- Expanded/collapsed sections
- Modal open/close
- View mode selection

```typescript
const [filters, setFilters] = useState<FilterState>({ ... });
const [currentPage, setCurrentPage] = useState(1);
const [viewMode, setViewMode] = useState<ViewMode>("enhanced");
const [isExpanded, setIsExpanded] = useState(false);
```

### 3. Cross-Cutting State (React Context)
For state needed across multiple components in a feature:

#### Pattern: Provider at Layout Level
```typescript
// app/clinical-trials/layout.tsx
import { TrialsProviders } from "./TrialsProviders";

export default function Layout({ children }) {
  return <TrialsProviders>{children}</TrialsProviders>;
}

// app/clinical-trials/TrialsProviders.tsx
"use client";
export function TrialsProviders({ children }) {
  return (
    <SavedTrialsProvider>
      <CompareProvider>
        {children}
      </CompareProvider>
    </SavedTrialsProvider>
  );
}
```

#### Context Implementation Pattern
```typescript
// 1. Define types
interface ContextValue {
  items: Item[];
  addItem: (item: Item) => void;
  removeItem: (id: string) => void;
  isItemSelected: (id: string) => boolean;
}

// 2. Create context with null default
const Context = createContext<ContextValue | null>(null);

// 3. Provider with state
export function Provider({ children }: { children: ReactNode }) {
  const [items, setItems] = useState<Item[]>([]);
  
  // Memoize callbacks to prevent unnecessary re-renders
  const addItem = useCallback((item: Item) => {
    setItems(prev => [...prev, item]);
  }, []);
  
  const removeItem = useCallback((id: string) => {
    setItems(prev => prev.filter(i => i.id !== id));
  }, []);
  
  const isItemSelected = useCallback((id: string) => {
    return items.some(i => i.id === id);
  }, [items]);
  
  // IMPORTANT: Memoize the value object
  const value = useMemo(() => ({
    items,
    addItem,
    removeItem,
    isItemSelected,
  }), [items, addItem, removeItem, isItemSelected]);
  
  return <Context.Provider value={value}>{children}</Context.Provider>;
}

// 4. Custom hook with error boundary
export function useContext() {
  const context = useContext(Context);
  if (!context) {
    throw new Error("useContext must be used within Provider");
  }
  return context;
}
```

### 4. Derived State (useMemo)
Computed from other state, memoized for performance:

```typescript
const matchScore = useMemo(
  () => calculateMatch(userProfile, trial),
  [userProfile, trial]
);

const insights = useMemo(
  () => generateTrialInsights(trial),
  [trial]
);

const filteredTrials = useMemo(
  () => trials.filter(t => matchesFilters(t, filters)),
  [trials, filters]
);
```

### 5. Persistent State (localStorage)
For data that survives page refreshes:

```typescript
// Load on mount
useEffect(() => {
  const stored = localStorage.getItem(STORAGE_KEY);
  if (stored) {
    setState(JSON.parse(stored));
  }
  setIsLoaded(true);
}, []);

// Save on change
useEffect(() => {
  if (isLoaded) {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
  }
}, [state, isLoaded]);

// Cross-tab sync
useEffect(() => {
  const handleStorage = (e: StorageEvent) => {
    if (e.key === STORAGE_KEY && e.newValue) {
      setState(JSON.parse(e.newValue));
    }
  };
  window.addEventListener('storage', handleStorage);
  return () => window.removeEventListener('storage', handleStorage);
}, []);
```

## Data Flow Patterns

### Filter → Fetch → Display
```
User changes filter
    ↓
handleFilterChange()
    ↓
setFilters(newFilters)
setCurrentPage(1)
fetchTrials(newFilters)
    ↓
API returns results
    ↓
setTrials(results)
setTotalCount(count)
    ↓
Component re-renders with new data
```

### User Profile → Match Score
```
User enters profile data
    ↓
setUserProfile(data)
    ↓
TrialCard receives userProfile prop
    ↓
useMemo calculates match score
    ↓
MatchScore component displays result
```

### Save Trial Flow
```
User clicks Save button
    ↓
SaveTrialButton calls saveTrial(trial)
    ↓
Context updates state
    ↓
localStorage updated
    ↓
SavedTrialsIndicator re-renders with new count
    ↓
Other tabs receive storage event
```

## Pagination Pattern
Token-based pagination (required by ClinicalTrials.gov API):

```typescript
const [currentPage, setCurrentPage] = useState(1);
const [nextPageToken, setNextPageToken] = useState<string | null>(null);
const [pageTokenHistory, setPageTokenHistory] = useState<string[]>([]);

const goToNextPage = useCallback(() => {
  if (nextPageToken) {
    setPageTokenHistory(prev => [...prev, nextPageToken]);
    setCurrentPage(prev => prev + 1);
    fetchTrials(filters, nextPageToken);
  }
}, [nextPageToken, filters, fetchTrials]);

const goToPrevPage = useCallback(() => {
  if (currentPage > 1) {
    const history = [...pageTokenHistory];
    history.pop();
    const prevToken = history[history.length - 1];
    setPageTokenHistory(history);
    setCurrentPage(prev => prev - 1);
    fetchTrials(filters, prevToken);
  }
}, [currentPage, pageTokenHistory, filters, fetchTrials]);
```

## Error Handling
```typescript
const [error, setError] = useState<string | null>(null);
const [isLoading, setIsLoading] = useState(false);

const fetchData = async () => {
  setIsLoading(true);
  setError(null);
  
  try {
    const response = await fetch(url);
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    const data = await response.json();
    setData(data);
  } catch (err) {
    setError(err instanceof Error ? err.message : "Unknown error");
    setData([]);
  } finally {
    setIsLoading(false);
  }
};

// UI renders based on state
{isLoading && <LoadingSkeleton />}
{error && <ErrorCard message={error} onRetry={fetchData} />}
{!isLoading && !error && <DataDisplay data={data} />}
```

## Consequences

### Positive
- Clear ownership of each state piece
- Predictable data flow
- Easy to debug state issues
- Performance optimized with memoization

### Negative
- More boilerplate than global state libraries
- Need to carefully manage context value memoization
- localStorage sync requires explicit handling
