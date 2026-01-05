# Reference Data & Constants

This document contains all static reference data, mapping tables, and constants used in the Clinical Trials Explorer.

---

## API Mappings

### Status Mapping (API → Display)

```typescript
const STATUS_MAP: Record<string, string> = {
  "RECRUITING": "Recruiting",
  "ACTIVE_NOT_RECRUITING": "Active, not recruiting",
  "ENROLLING_BY_INVITATION": "Enrolling by invitation",
  "COMPLETED": "Completed",
  "SUSPENDED": "Suspended",
  "TERMINATED": "Terminated",
  "WITHDRAWN": "Withdrawn",
  "NOT_YET_RECRUITING": "Not yet recruiting",
  "UNKNOWN": "Unknown",
};

const STATUS_REVERSE_MAP: Record<string, string> = {
  "Recruiting": "RECRUITING",
  "Active, not recruiting": "ACTIVE_NOT_RECRUITING",
  "Enrolling by invitation": "ENROLLING_BY_INVITATION",
  "Completed": "COMPLETED",
  "Suspended": "SUSPENDED",
  "Terminated": "TERMINATED",
  "Withdrawn": "WITHDRAWN",
  "Not yet recruiting": "NOT_YET_RECRUITING",
};
```

### Phase Mapping (API → Display)

```typescript
const PHASE_MAP: Record<string, string> = {
  "EARLY_PHASE1": "Early Phase 1",
  "PHASE1": "Phase 1",
  "PHASE2": "Phase 2",
  "PHASE3": "Phase 3",
  "PHASE4": "Phase 4",
  "NA": "N/A",
};

const PHASE_REVERSE_MAP: Record<string, string> = {
  "Early Phase 1": "EARLY_PHASE1",
  "Phase 1": "PHASE1",
  "Phase 2": "PHASE2",
  "Phase 3": "PHASE3",
  "Phase 4": "PHASE4",
  "N/A": "NA",
};
```

### Sponsor Type Mapping

```typescript
const SPONSOR_TYPE_MAP: Record<string, string> = {
  "INDUSTRY": "Industry",
  "NIH": "Government (NIH)",
  "OTHER_GOV": "Government",
  "NETWORK": "Network",
  "OTHER": "Other",
  "AMBIG": "Other",
};
```

---

## UI Constants

### Badge Variants

```typescript
// Phase → Badge Variant
const PHASE_BADGE_VARIANTS: Record<string, BadgeVariant> = {
  "Early Phase 1": "info",
  "Phase 1": "info",
  "Phase 2": "primary",
  "Phase 3": "success",
  "Phase 4": "warning",
  "N/A": "default",
};

// Status → Badge Variant
const STATUS_BADGE_VARIANTS: Record<string, BadgeVariant> = {
  "Recruiting": "success",
  "Enrolling by invitation": "success",
  "Active, not recruiting": "warning",
  "Not yet recruiting": "warning",
  "Completed": "default",
  "Suspended": "danger",
  "Terminated": "danger",
  "Withdrawn": "danger",
};
```

### Badge Colors

```typescript
const BADGE_COLORS: Record<string, { bg: string; text: string }> = {
  "default": { bg: "bg-neutral-100", text: "text-neutral-700" },
  "primary": { bg: "bg-primary-light", text: "text-primary" },
  "success": { bg: "bg-accent-green/10", text: "text-accent-green" },
  "warning": { bg: "bg-accent-amber/10", text: "text-accent-amber" },
  "danger": { bg: "bg-accent-red/10", text: "text-accent-red" },
  "info": { bg: "bg-accent-teal/10", text: "text-accent-teal" },
};
```

---

## Filter Options

### Condition Areas

```typescript
const CONDITION_AREAS = [
  "Cancer",
  "Heart Disease",
  "Diabetes",
  "Alzheimer's Disease",
  "Parkinson's Disease",
  "Multiple Sclerosis",
  "Rheumatoid Arthritis",
  "Asthma",
  "COPD",
  "Depression",
  "Anxiety",
  "COVID-19",
  "HIV/AIDS",
  "Hepatitis",
  "Obesity",
  "Hypertension",
  "Stroke",
  "Epilepsy",
  "Lupus",
  "Crohn's Disease",
];
```

### Phases

```typescript
const PHASES = [
  "Early Phase 1",
  "Phase 1",
  "Phase 2",
  "Phase 3",
  "Phase 4",
  "N/A",
];
```

### Statuses

```typescript
const STATUSES = [
  "Recruiting",
  "Active, not recruiting",
  "Enrolling by invitation",
  "Not yet recruiting",
  "Completed",
  "Suspended",
  "Terminated",
  "Withdrawn",
];
```

### Study Types

```typescript
const STUDY_TYPES = [
  "Interventional",
  "Observational",
];
```

---

## Intelligence Layer Data

### Reliable Sponsors (for scoring)

```typescript
const RELIABLE_SPONSORS = [
  // Major Pharma
  "pfizer",
  "novartis",
  "roche",
  "merck",
  "johnson",
  "abbvie",
  "bristol-myers",
  "astrazeneca",
  "sanofi",
  "glaxosmithkline",
  "gsk",
  "eli lilly",
  "amgen",
  "gilead",
  "regeneron",
  "moderna",
  "biontech",
  
  // Government
  "national cancer institute",
  "national institutes of health",
  "nih",
  
  // Academic Medical Centers
  "mayo clinic",
  "cleveland clinic",
  "johns hopkins",
  "harvard",
  "stanford",
  "ucla",
  "ucsf",
  "duke",
  "memorial sloan",
  "md anderson",
];

const MEDIUM_RELIABILITY_SPONSORS = [
  "university",
  "medical center",
  "hospital",
  "institute",
  "foundation",
  "research",
  "health system",
  "academic",
];
```

### Related Condition Terms

```typescript
const RELATED_CONDITION_TERMS: Record<string, string[]> = {
  "cancer": ["tumor", "carcinoma", "oncology", "neoplasm", "malignant"],
  "diabetes": ["diabetic", "glucose", "insulin", "glycemic", "blood sugar"],
  "heart": ["cardiac", "cardiovascular", "coronary", "arterial"],
  "alzheimer": ["dementia", "cognitive", "memory", "neurodegeneration"],
  "parkinson": ["movement disorder", "tremor", "dopamine"],
  "depression": ["mood", "anxiety", "mental health", "psychiatric"],
  "asthma": ["respiratory", "bronchial", "breathing", "pulmonary"],
  "arthritis": ["joint", "rheumatic", "inflammatory"],
  "obesity": ["weight", "metabolic", "bmi", "overweight"],
  "hypertension": ["blood pressure", "cardiovascular", "heart"],
};
```

### Phase Descriptions (for summaries)

```typescript
const PHASE_DESCRIPTIONS: Record<string, string> = {
  "Early Phase 1": "Very early safety testing with a small group",
  "Phase 1": "Evaluating safety and dosage in a small group",
  "Phase 2": "Testing effectiveness and side effects",
  "Phase 3": "Comparing treatment to standard options at scale",
  "Phase 4": "Post-approval monitoring of approved treatment",
  "N/A": "Phase not applicable or not specified",
};
```

---

## Geographic Data

### Major US City Coordinates

```typescript
const CITY_COORDINATES: Record<string, { lat: number; lng: number }> = {
  "new york": { lat: 40.7128, lng: -74.0060 },
  "los angeles": { lat: 34.0522, lng: -118.2437 },
  "chicago": { lat: 41.8781, lng: -87.6298 },
  "houston": { lat: 29.7604, lng: -95.3698 },
  "phoenix": { lat: 33.4484, lng: -112.0740 },
  "philadelphia": { lat: 39.9526, lng: -75.1652 },
  "san antonio": { lat: 29.4241, lng: -98.4936 },
  "san diego": { lat: 32.7157, lng: -117.1611 },
  "dallas": { lat: 32.7767, lng: -96.7970 },
  "san jose": { lat: 37.3382, lng: -121.8863 },
  "austin": { lat: 30.2672, lng: -97.7431 },
  "san francisco": { lat: 37.7749, lng: -122.4194 },
  "seattle": { lat: 47.6062, lng: -122.3321 },
  "denver": { lat: 39.7392, lng: -104.9903 },
  "boston": { lat: 42.3601, lng: -71.0589 },
  "miami": { lat: 25.7617, lng: -80.1918 },
  "atlanta": { lat: 33.7490, lng: -84.3880 },
  // ... add more as needed
};
```

### US State Center Coordinates

```typescript
const STATE_COORDINATES: Record<string, { lat: number; lng: number }> = {
  "al": { lat: 32.806671, lng: -86.791130 },
  "ak": { lat: 61.370716, lng: -152.404419 },
  "az": { lat: 33.729759, lng: -111.431221 },
  // ... all 50 states + DC
  "alabama": { lat: 32.806671, lng: -86.791130 },
  // ... full state names as well
};
```

### Distance Thresholds

```typescript
const DISTANCE_THRESHOLDS = {
  LOCAL_MILES: 25,
  REGIONAL_MILES: 100,
  AVERAGE_DRIVING_SPEED_MPH: 45,
  EARTH_RADIUS_MILES: 3959,
};
```

---

## Eligibility Scoring

### Factor Weights

```typescript
const ELIGIBILITY_WEIGHTS = {
  AGE: 30,
  CONDITION: 35,
  LOCATION: 20,
  HEALTH_STATUS: 15,
  TOTAL: 100,
};
```

### Match Category Thresholds

```typescript
const MATCH_THRESHOLDS = {
  EXACT: 85,      // 85-100 = Excellent Match
  LIKELY: 60,     // 60-84 = Good Match
  PARTIAL: 35,    // 35-59 = Partial Match
  NO_MATCH: 0,    // 0-34 = Low Match
};
```

### Match Display Properties

```typescript
const MATCH_DISPLAY: Record<string, DisplayProps> = {
  "exact": {
    label: "Excellent Match",
    color: "text-emerald-700",
    bgColor: "bg-emerald-50 border-emerald-200",
  },
  "likely": {
    label: "Good Match",
    color: "text-blue-700",
    bgColor: "bg-blue-50 border-blue-200",
  },
  "partial": {
    label: "Partial Match",
    color: "text-amber-700",
    bgColor: "bg-amber-50 border-amber-200",
  },
  "no-match": {
    label: "Low Match",
    color: "text-neutral-600",
    bgColor: "bg-neutral-50 border-neutral-200",
  },
};
```

---

## Insights Scoring

### Trial Health Display

```typescript
const HEALTH_DISPLAY: Record<string, DisplayProps> = {
  "excellent": {
    label: "Excellent",
    color: "text-emerald-700",
    bgColor: "bg-emerald-50 border-emerald-200",
  },
  "good": {
    label: "Good",
    color: "text-blue-700",
    bgColor: "bg-blue-50 border-blue-200",
  },
  "moderate": {
    label: "Moderate",
    color: "text-amber-700",
    bgColor: "bg-amber-50 border-amber-200",
  },
  "concern": {
    label: "Review Needed",
    color: "text-red-700",
    bgColor: "bg-red-50 border-red-200",
  },
};
```

### Access Level Display

```typescript
const ACCESS_DISPLAY: Record<string, DisplayProps> = {
  "local": {
    label: "Local Access",
    color: "text-emerald-700",
    bgColor: "bg-emerald-50",
    description: "Site within 25 miles",
  },
  "regional": {
    label: "Regional Access",
    color: "text-blue-700",
    bgColor: "bg-blue-50",
    description: "Site within 100 miles",
  },
  "distant": {
    label: "Travel Required",
    color: "text-amber-700",
    bgColor: "bg-amber-50",
    description: "Site over 100 miles away",
  },
  "unknown": {
    label: "Location Unknown",
    color: "text-neutral-600",
    bgColor: "bg-neutral-50",
    description: "Distance cannot be calculated",
  },
};
```

---

## Pagination

```typescript
const PAGINATION_DEFAULTS = {
  PAGE_SIZE: 20,
  MAX_PAGE_HISTORY: 100,
};
```

---

## LocalStorage Keys

```typescript
const STORAGE_KEYS = {
  SAVED_TRIALS: "norstella-saved-trials",
  SEARCH_HISTORY: "norstella-search-history",
  USER_PROFILE: "norstella-user-profile",
};
```
