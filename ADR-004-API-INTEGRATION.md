# ADR-004: API Integration Patterns

## Status
ACCEPTED

## Context
The Clinical Trials module integrates with the ClinicalTrials.gov API v2. External APIs have their own data shapes, error modes, and rate limits. We need consistent patterns for API integration that handle transformation, caching, and errors gracefully.

## Decision
Implement a layered API integration pattern with clear separation between raw API types, normalized application types, and transformation logic.

## API Client Structure

### File Location
```
lib/
  clinicaltrials-api.ts    # External API client
  
app/
  api/
    trials/
      route.ts             # Internal API route (proxy)
```

### Type Layers

#### Layer 1: Raw API Types (What the API returns)
```typescript
// Prefixed with API source identifier
export interface CTGStudy {
  protocolSection: {
    identificationModule: {
      nctId: string;
      briefTitle: string;
      // ... exact API structure
    };
    // ... other modules
  };
}

export interface CTGSearchResponse {
  studies?: CTGStudy[];
  totalCount?: number;
  nextPageToken?: string;
}
```

#### Layer 2: Normalized Types (What our app uses)
```typescript
// Clean, predictable structure
export interface Trial {
  id: string;
  nctId: string;
  title: string;
  conditions: string[];
  phase: string;           // "Phase 1", "Phase 2", etc.
  status: string;          // "Recruiting", "Completed", etc.
  sponsor: string;
  sponsorType: string;     // "Industry", "Government", etc.
  studyType: string;       // "Interventional", "Observational"
  summary: string;
  minAge: number;
  maxAge: number;
  eligibilityCriteria?: string;
  healthyVolunteers: boolean;
  startDate?: string;
  completionDate?: string;
  sites: TrialSite[];
}

export interface TrialSite {
  id: string;
  name: string;
  city: string;
  state: string;
  zip?: string;
  country: string;
  contactName?: string;
  contactPhone?: string;
  contactEmail?: string;
  lat?: number;
  lng?: number;
}
```

#### Layer 3: Mapping Constants
```typescript
// Bidirectional mappings for API ↔ Display values
const STATUS_MAP: Record<string, string> = {
  RECRUITING: "Recruiting",
  ACTIVE_NOT_RECRUITING: "Active, not recruiting",
  // ...
};

const STATUS_REVERSE_MAP: Record<string, string> = {
  "Recruiting": "RECRUITING",
  "Active, not recruiting": "ACTIVE_NOT_RECRUITING",
  // ...
};

const PHASE_MAP: Record<string, string> = {
  EARLY_PHASE1: "Early Phase 1",
  PHASE1: "Phase 1",
  // ...
};
```

### Transformation Function
```typescript
function transformStudy(study: CTGStudy): Trial {
  const protocol = study.protocolSection;
  const id = protocol.identificationModule;
  const status = protocol.statusModule;
  // ... extract all modules
  
  // Transform nested structures
  const sites: TrialSite[] = (contacts?.locations || [])
    .filter(loc => loc.country === "United States" || !loc.country)
    .slice(0, 10)  // Limit sites to prevent huge payloads
    .map((loc, index) => ({
      id: `${id.nctId}-site-${index}`,
      name: loc.facility || "Research Site",
      city: loc.city || "",
      state: loc.state || "",
      // ... transform all fields
    }));
  
  return {
    id: id.nctId,
    nctId: id.nctId,
    title: id.briefTitle,
    phase: formatPhase(design?.phases),  // Use helper for complex logic
    status: STATUS_MAP[status.overallStatus] || status.overallStatus,
    // ... all fields
    sites,
  };
}
```

### Public API Functions
```typescript
export interface TrialSearchOptions {
  filters?: TrialFilters;
  pageSize?: number;
  pageToken?: string;
  sort?: string;
}

export async function searchTrials(options: TrialSearchOptions = {}): Promise<{
  trials: Trial[];
  totalCount: number;
  nextPageToken?: string;
}> {
  const params = buildQueryParams(options);
  const url = `${API_BASE}/studies?${params.toString()}`;
  
  const response = await fetch(url, {
    headers: { "Accept": "application/json" },
    next: { revalidate: 300 },  // Cache for 5 minutes
  });
  
  if (!response.ok) {
    throw new Error(`API error: ${response.status}`);
  }
  
  const data: CTGSearchResponse = await response.json();
  
  return {
    trials: (data.studies || []).map(transformStudy),
    totalCount: data.totalCount ?? 0,
    nextPageToken: data.nextPageToken,
  };
}

export async function getTrialByNctId(nctId: string): Promise<Trial | null> {
  const response = await fetch(`${API_BASE}/studies/${nctId}`, {
    headers: { "Accept": "application/json" },
    next: { revalidate: 300 },
  });
  
  if (response.status === 404) return null;
  if (!response.ok) throw new Error(`API error: ${response.status}`);
  
  const data: CTGStudy = await response.json();
  return transformStudy(data);
}
```

## Internal API Routes

### Purpose
- Proxy external API calls from client components
- Add additional processing/filtering
- Handle CORS issues
- Rate limit protection

### Pattern
```typescript
// app/api/trials/route.ts
import { NextRequest, NextResponse } from "next/server";
import { searchTrials, TrialFilters } from "@/lib/clinicaltrials-api";

export async function GET(request: NextRequest) {
  try {
    const searchParams = request.nextUrl.searchParams;
    
    // Extract filters from query params
    const filters: TrialFilters = {};
    const query = searchParams.get("query");
    if (query) filters.query = query;
    // ... extract all filter params
    
    const pageSize = searchParams.get("pageSize");
    const pageToken = searchParams.get("pageToken");
    
    const result = await searchTrials({
      filters,
      pageSize: pageSize ? parseInt(pageSize, 10) : 20,
      pageToken: pageToken || undefined,
    });
    
    return NextResponse.json(result);
  } catch (error) {
    console.error("API error:", error);
    return NextResponse.json(
      { error: "Failed to fetch trials" },
      { status: 500 }
    );
  }
}
```

## Filter Building
```typescript
function buildQueryParams(options: TrialSearchOptions): URLSearchParams {
  const params = new URLSearchParams();
  const filters = options.filters || {};
  
  // Always include
  params.set("pageSize", String(options.pageSize || 20));
  params.set("countTotal", "true");
  
  // Conditional filters
  if (filters.query) params.set("query.term", filters.query);
  if (filters.condition) params.set("query.cond", filters.condition);
  
  // Map display values to API values
  if (filters.status) {
    const apiStatus = STATUS_REVERSE_MAP[filters.status];
    if (apiStatus) params.set("filter.overallStatus", apiStatus);
  }
  
  if (options.pageToken) params.set("pageToken", options.pageToken);
  
  return params;
}
```

## Caching Strategy

### Server-Side (Next.js)
```typescript
fetch(url, {
  next: { revalidate: 300 }  // Cache for 5 minutes
});
```

### Client-Side (In-Memory)
For frequently accessed data, consider React Query or SWR. For this project, we use simple state management with manual refetching.

## Error Handling Patterns

### API Client Level
```typescript
if (!response.ok) {
  const errorText = await response.text();
  console.error("API error response:", errorText);
  throw new Error(`ClinicalTrials.gov API error: ${response.status}`);
}
```

### Component Level
```typescript
try {
  const result = await searchTrials(options);
  setTrials(result.trials);
} catch (error) {
  setError(error instanceof Error ? error.message : "Something went wrong");
  setTrials([]);
}
```

### UI Level
```typescript
{error && (
  <Card className="border-accent-red/30 bg-accent-red/5">
    <AlertCircle className="h-12 w-12 text-accent-red" />
    <h3>Error loading trials</h3>
    <p>{error}</p>
    <button onClick={() => fetchTrials(filters)}>Try Again</button>
  </Card>
)}
```

## Constants & Reference Data
```typescript
// Expose for UI dropdowns
export const CONDITION_AREAS = [
  "Cancer",
  "Heart Disease",
  "Diabetes",
  // ...
];

export const PHASES = [
  "Early Phase 1",
  "Phase 1",
  "Phase 2",
  "Phase 3",
  "Phase 4",
  "N/A",
];

export const STATUSES = [
  "Recruiting",
  "Active, not recruiting",
  // ...
];
```

## Consequences

### Positive
- Clean separation between API and application concerns
- Type safety throughout the data pipeline
- Consistent data shape regardless of API quirks
- Easy to swap APIs or add new sources
- Caching improves performance

### Negative
- Transformation adds processing overhead
- Need to maintain mapping tables
- Changes in API require updates to types and transforms
