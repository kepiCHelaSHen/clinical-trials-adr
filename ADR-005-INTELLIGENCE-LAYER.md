# ADR-005: Intelligence Layer (AI-Assisted Features)

## Status
ACCEPTED

## Context
A clinical trials application benefits from "intelligent" features that help users understand complex medical information and find relevant trials. These features use heuristics and domain logic (not actual AI/ML) to provide summaries, match scores, and insights.

## Decision
Implement an "intelligence layer" of pure utility functions that analyze trial data and user profiles to generate human-readable insights and scores.

## Intelligence Components

### 1. AI Summary Generator
**Purpose:** Transform raw trial data into readable summaries

**Location:** `lib/trials/summarizer.ts`

```typescript
export interface TrialSummary {
  headline: string;      // Catchy one-liner
  description: string;   // 2-4 sentence summary
  keyPoints: string[];   // Bullet points
  readingTime: string;   // "< 1 min read"
}

export function generateTrialSummary(trial: Trial): TrialSummary {
  const headline = generateHeadline(trial);
  const description = generateDescription(trial);
  const keyPoints = generateKeyPoints(trial);
  const readingTime = estimateReadingTime(trial.summary);
  
  return { headline, description, keyPoints, readingTime };
}
```

**Headline Generation Logic:**
- Status-aware: "Actively recruiting participants for..."
- Phase-aware: "Advanced-stage trial..." vs "Early safety study..."
- Condition-focused: "...for [condition] treatment"

**Description Generation:**
- Opening: Study type and purpose
- Sponsor context: Industry vs academic vs government
- Participant info: Age range, healthy volunteer status
- Timeline: When study started

**Key Points:**
- Enrollment status
- Phase description (what it means)
- Location availability
- Eligibility highlights

### 2. Eligibility Match Scoring
**Purpose:** Calculate how well a user matches trial requirements

**Location:** `lib/trials/eligibility.ts`

```typescript
export type MatchCategory = "exact" | "likely" | "partial" | "no-match";

export interface MatchResult {
  category: MatchCategory;
  score: number;           // 0-100
  factors: MatchFactor[];  // Individual criteria
  summary: string;         // Human-readable summary
}

export interface MatchFactor {
  name: string;
  status: "match" | "partial" | "mismatch" | "unknown";
  detail: string;
  weight: number;
}

export function calculateMatch(user: UserProfile, trial: Trial): MatchResult
```

**Weighted Scoring:**
| Factor | Weight | Logic |
|--------|--------|-------|
| Age | 30 | Exact range match, near-range partial |
| Condition | 35 | Direct match, related terms partial |
| Location | 20 | City match, state match partial |
| Health Status | 15 | Healthy volunteer alignment |

**Category Thresholds:**
- Exact: 85%+
- Likely: 60-84%
- Partial: 35-59%
- No Match: <35%

### 3. Trial Health Insights
**Purpose:** Assess trial "health" to help users prioritize

**Location:** `lib/trials/scoring.ts`

```typescript
export interface TrialInsightsData {
  enrollmentVelocity: VelocityMetric;
  sponsorReliability: ReliabilityScore;
  closingSoonEstimate: ClosingEstimate | null;
  healthIndicators: HealthIndicator[];
  overallHealth: "excellent" | "good" | "moderate" | "concern";
}
```

**Enrollment Velocity Heuristics:**
- Sites >= 5 + active <= 12 months = "fast"
- Sites >= 3 = "steady"
- Few sites = "slow"

**Sponsor Reliability Heuristics:**
- Known pharma/academic names = "high"
- University/hospital/institute = "medium"
- Unknown = "unknown"

**Closing Soon Detection:**
- Completion date <= 3 months = high likelihood
- Completion date <= 6 months = medium
- Phase 3 active > 3 years = medium (enrollment may close)

### 4. Geographic Access Calculator
**Purpose:** Calculate distance and travel estimates to trial sites

**Location:** `lib/trials/geo.ts`

```typescript
export interface AccessResult {
  nearestSite: TrialSite | null;
  distance: number | null;        // miles
  estimatedDriveTime: string | null;
  accessLevel: "local" | "regional" | "distant" | "unknown";
  sitesWithinRange: number;
  alternativeSites: TrialSite[];
}

export function calculateAccess(userLocation: string, trial: Trial): AccessResult
```

**Distance Calculation:**
- Haversine formula for lat/lng
- City coordinate lookup table for US cities
- State centroid fallback

**Access Level Thresholds:**
- Local: <= 25 miles
- Regional: 26-100 miles
- Distant: > 100 miles

**Drive Time Estimation:**
- Assume 45 mph average (traffic, stops)
- Format: "~30 min", "~1 hr 15 min", "~3 hrs"

## Component Integration

### Display Pattern
Each intelligence function has a matching React component:

```
lib/trials/summarizer.ts  →  components/trials/AISummary.tsx
lib/trials/eligibility.ts →  components/trials/MatchScore.tsx
lib/trials/scoring.ts     →  components/trials/TrialInsights.tsx
lib/trials/geo.ts         →  components/trials/AccessInfo.tsx
```

### Component Pattern
```typescript
"use client";

import { useMemo } from "react";
import { generateTrialSummary } from "@/lib/trials";

export function AISummary({ trial, variant = "card" }: AISummaryProps) {
  // Memoize expensive calculation
  const summary = useMemo(
    () => generateTrialSummary(trial),
    [trial]
  );
  
  // Render based on variant
  if (variant === "compact") {
    return <div>...</div>;
  }
  
  return <Card>...</Card>;
}
```

### Display Props Helper
Each module includes a display helper for UI consistency:

```typescript
export function getMatchDisplayProps(category: MatchCategory): {
  label: string;
  color: string;
  bgColor: string;
  icon: string;
} {
  switch (category) {
    case "exact":
      return {
        label: "Excellent Match",
        color: "text-emerald-700",
        bgColor: "bg-emerald-50 border-emerald-200",
        icon: "check-circle",
      };
    // ...
  }
}
```

## Graceful Degradation

### Missing Data Handling
```typescript
function matchAge(userAge: number | undefined, ...): MatchFactor {
  if (userAge === undefined) {
    return {
      name: "Age",
      status: "unknown",
      detail: `Trial accepts ages ${minAge}–${maxAge}`,
      weight,
    };
  }
  // ... normal logic
}
```

### Safe Defaults
```typescript
const summary = useMemo(() => {
  try {
    return generateTrialSummary(trial);
  } catch (e) {
    console.error('Summary generation failed:', e);
    return {
      headline: 'Summary unavailable',
      description: trial.summary || 'No summary available',
      keyPoints: [],
      readingTime: '',
    };
  }
}, [trial]);
```

## Domain Knowledge Encoding

### Related Conditions Map
```typescript
const relatedMap: Record<string, string[]> = {
  cancer: ["tumor", "carcinoma", "oncology", "neoplasm", "malignant"],
  diabetes: ["diabetic", "glucose", "insulin", "glycemic"],
  heart: ["cardiac", "cardiovascular", "coronary", "arterial"],
  // ...
};
```

### Known Sponsors List
```typescript
const RELIABLE_SPONSORS = [
  "pfizer", "novartis", "roche", "merck",
  "national cancer institute", "nih",
  "mayo clinic", "johns hopkins",
  // ...
];
```

### Phase Descriptions
```typescript
const phaseDescriptions = {
  "Early Phase 1": "Very early safety testing with a small group",
  "Phase 1": "Evaluating safety and dosage in a small group",
  "Phase 2": "Testing effectiveness and side effects",
  "Phase 3": "Comparing treatment to standard options at scale",
  "Phase 4": "Post-approval monitoring of approved treatment",
};
```

## Consequences

### Positive
- Provides genuine value to users without ML complexity
- Fully deterministic and testable
- No external AI service dependencies
- Graceful degradation when data is missing

### Negative
- Heuristics may not cover all edge cases
- Domain knowledge must be manually maintained
- "AI" branding may set incorrect expectations
