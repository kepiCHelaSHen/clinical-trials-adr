# Type Definitions Reference

This document contains all the core TypeScript interfaces and types used in the Clinical Trials Explorer. These serve as a contract for implementation.

---

## API Types (lib/clinicaltrials-api.ts)

### Raw API Response Types

```typescript
interface CTGStudy {
  protocolSection: {
    identificationModule: {
      nctId: string;
      briefTitle: string;
      officialTitle?: string;
      organization: {
        fullName: string;
        class: string;
      };
    };
    statusModule: {
      overallStatus: string;
      startDateStruct?: { date: string };
      completionDateStruct?: { date: string };
    };
    descriptionModule?: {
      briefSummary?: string;
      detailedDescription?: string;
    };
    conditionsModule?: {
      conditions?: string[];
      keywords?: string[];
    };
    designModule?: {
      studyType: string;
      phases?: string[];
      designInfo?: {
        allocation?: string;
        interventionModel?: string;
        primaryPurpose?: string;
      };
    };
    eligibilityModule?: {
      eligibilityCriteria?: string;
      healthyVolunteers?: boolean;
      sex?: string;
      minimumAge?: string;
      maximumAge?: string;
      stdAges?: string[];
    };
    contactsLocationsModule?: {
      locations?: CTGLocation[];
      centralContacts?: CTGContact[];
    };
    sponsorCollaboratorsModule?: {
      responsibleParty?: {
        type?: string;
        investigatorFullName?: string;
        investigatorTitle?: string;
        investigatorAffiliation?: string;
      };
      leadSponsor?: {
        name: string;
        class: string;
      };
    };
  };
}

interface CTGLocation {
  facility?: string;
  city?: string;
  state?: string;
  zip?: string;
  country?: string;
  contacts?: CTGContact[];
  geoPoint?: {
    lat: number;
    lon: number;
  };
}

interface CTGContact {
  name?: string;
  role?: string;
  phone?: string;
  email?: string;
}

interface CTGSearchResponse {
  studies?: CTGStudy[];
  totalCount?: number;
  nextPageToken?: string;
}
```

### Normalized Application Types

```typescript
interface Trial {
  id: string;
  nctId: string;
  title: string;
  officialTitle?: string;
  condition: string;
  conditions: string[];
  phase: string;
  status: string;
  sponsor: string;
  sponsorType: string;
  studyType: string;
  summary: string;
  minAge: number;
  maxAge: number;
  eligibilityCriteria?: string;
  healthyVolunteers: boolean;
  startDate?: string;
  completionDate?: string;
  sites: TrialSite[];
}

interface TrialSite {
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

interface TrialFilters {
  query?: string;
  condition?: string;
  phase?: string;
  status?: string;
  sponsorType?: string;
  studyType?: string;
  location?: string;
  healthyVolunteers?: boolean;
}

interface TrialSearchOptions {
  filters?: TrialFilters;
  pageSize?: number;
  pageToken?: string;
  sort?: string;
}
```

---

## Intelligence Types (lib/trials/)

### Summarizer (summarizer.ts)

```typescript
interface TrialSummary {
  headline: string;
  description: string;
  keyPoints: string[];
  readingTime: string;
}
```

### Eligibility (eligibility.ts)

```typescript
interface UserProfile {
  age?: number;
  location?: string;
  condition?: string;
  healthyVolunteer?: boolean;
  sex?: "male" | "female" | "other";
}

type MatchCategory = "exact" | "likely" | "partial" | "no-match";

interface MatchResult {
  category: MatchCategory;
  score: number;
  factors: MatchFactor[];
  summary: string;
}

interface MatchFactor {
  name: string;
  status: "match" | "partial" | "mismatch" | "unknown";
  detail: string;
  weight: number;
}
```

### Scoring (scoring.ts)

```typescript
interface TrialInsightsData {
  enrollmentVelocity: VelocityMetric;
  sponsorReliability: ReliabilityScore;
  closingSoonEstimate: ClosingEstimate | null;
  healthIndicators: HealthIndicator[];
  overallHealth: "excellent" | "good" | "moderate" | "concern";
}

interface VelocityMetric {
  status: "fast" | "steady" | "slow" | "unknown";
  description: string;
  confidence: number;
}

interface ReliabilityScore {
  score: "high" | "medium" | "low" | "unknown";
  factors: string[];
  description: string;
}

interface ClosingEstimate {
  likelihood: "high" | "medium" | "low";
  timeframe: string;
  reason: string;
}

interface HealthIndicator {
  name: string;
  status: "positive" | "neutral" | "warning";
  detail: string;
}
```

### Geo (geo.ts)

```typescript
interface LocationCoords {
  lat: number;
  lng: number;
}

interface AccessResult {
  nearestSite: TrialSite | null;
  distance: number | null;
  estimatedDriveTime: string | null;
  accessLevel: "local" | "regional" | "distant" | "unknown";
  sitesWithinRange: number;
  alternativeSites: TrialSite[];
}
```

---

## User Profile Types (lib/trials/user-profile.ts)

```typescript
interface EnhancedUserProfile {
  demographics: UserDemographics;
  conditions: UserCondition[];
  symptoms: UserSymptom[];
  medications: UserMedication[];
  biomarkers: UserBiomarker[];
  allergies: string[];
  riskProfile: RiskProfile;
  locationPreferences: LocationPreferences;
  profileCompleteness: number;
  lastUpdated: Date;
  source: ProfileSource;
}

interface UserDemographics {
  age?: number;
  sex?: "male" | "female" | "other" | "prefer-not-to-say";
  race?: string;
  ethnicity?: string;
  weight?: { value: number; unit: "lbs" | "kg" };
  height?: { value: number; unit: "in" | "cm" };
  smokingStatus?: "never" | "former" | "current";
  pregnancyStatus?: "not-applicable" | "pregnant" | "breastfeeding" | "planning";
}

interface UserCondition {
  id: string;
  name: string;
  icdCode?: string;
  diagnosisDate?: Date;
  severity?: "mild" | "moderate" | "severe";
  status: "active" | "resolved" | "managed";
  confidence: number;
  source: ProfileSource;
}

interface UserSymptom {
  id: string;
  name: string;
  description?: string;
  severity: 1 | 2 | 3 | 4 | 5;
  frequency: "constant" | "daily" | "weekly" | "occasional" | "rare";
  duration?: string;
  onsetDate?: Date;
  relatedConditions?: string[];
}

interface UserMedication {
  id: string;
  name: string;
  genericName?: string;
  rxNormId?: string;
  dosage?: string;
  frequency?: string;
  startDate?: Date;
  isActive: boolean;
  purpose?: string;
}

interface UserBiomarker {
  id: string;
  name: string;
  code?: string;
  value?: string | number;
  unit?: string;
  date?: Date;
  status: BiomarkerStatus;
  category: BiomarkerCategory;
}

type BiomarkerStatus = 
  | "positive" | "negative" 
  | "elevated" | "low" | "normal" 
  | "unknown" | "mutated" | "wild-type" 
  | "amplified" | "overexpressed";

type BiomarkerCategory = 
  | "genetic" | "protein" | "metabolic" 
  | "inflammatory" | "cardiac" | "tumor" 
  | "hormonal" | "hematologic" | "other";

interface RiskProfile {
  overallScore: number;
  preferences: RiskPreferences;
  calculatedAt: Date;
}

interface RiskPreferences {
  earlyPhaseTrials: RiskTolerance;
  placeboControlled: RiskTolerance;
  experimentalTreatments: RiskTolerance;
  frequentVisits: RiskTolerance;
  invasiveProcedures: RiskTolerance;
  longDuration: RiskTolerance;
}

type RiskTolerance = "avoid" | "cautious" | "neutral" | "open" | "prefer";

interface LocationPreferences {
  homeLocation?: string;
  maxTravelDistance?: number;
  willingToRelocate: boolean;
  preferVirtual: boolean;
  hasTransportation: boolean;
}

type ProfileSource = 
  | "manual" 
  | "eligibility-check" 
  | "medical-upload" 
  | "symptom-analysis" 
  | "combined";
```

---

## Component Types

### Filter State

```typescript
interface FilterState {
  query: string;
  condition: string;
  phase: string;
  status: string;
  studyType: string;
  location: string;
}
```

### Eligibility Data

```typescript
interface EligibilityData {
  condition: string;
  age: number | undefined;
  location: string;
  phase: string;
  studyType: string;
  healthyVolunteers: boolean;
}
```

### Saved Trial

```typescript
type SavedTrialStatus = "watching" | "considering" | "applied" | "enrolled" | "archived";

interface SavedTrial {
  nctId: string;
  title: string;
  conditions: string[];
  phase: string;
  status: string;
  sponsor: string;
  savedAt: Date;
  userStatus: SavedTrialStatus;
  notes?: string;
  reminderDate?: Date;
}
```

---

## Component Props Patterns

### Variant Pattern

```typescript
interface ComponentProps {
  variant?: "card" | "compact" | "inline" | "detailed";
}
```

### Display Props Return Type

```typescript
interface DisplayProps {
  label: string;
  color: string;      // Tailwind text color class
  bgColor: string;    // Tailwind background class
  icon?: string;      // Icon name
  description?: string;
}
```

---

## Constant Values

### Status Mappings

```typescript
const STATUS_MAP = {
  RECRUITING: "Recruiting",
  ACTIVE_NOT_RECRUITING: "Active, not recruiting",
  ENROLLING_BY_INVITATION: "Enrolling by invitation",
  COMPLETED: "Completed",
  SUSPENDED: "Suspended",
  TERMINATED: "Terminated",
  WITHDRAWN: "Withdrawn",
  NOT_YET_RECRUITING: "Not yet recruiting",
  UNKNOWN: "Unknown",
};
```

### Phase Mappings

```typescript
const PHASE_MAP = {
  EARLY_PHASE1: "Early Phase 1",
  PHASE1: "Phase 1",
  PHASE2: "Phase 2",
  PHASE3: "Phase 3",
  PHASE4: "Phase 4",
  NA: "N/A",
};
```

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
