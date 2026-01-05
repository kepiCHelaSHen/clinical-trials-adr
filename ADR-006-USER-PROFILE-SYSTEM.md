# ADR-006: User Profile System

## Status
ACCEPTED

## Context
Clinical trial matching requires understanding user health profiles. Users may provide minimal information (age, location) or comprehensive data (conditions, symptoms, medications, biomarkers). The system must work with varying completeness levels and provide progressively better matching as profiles become more complete.

## Decision
Implement a hierarchical profile system with a simple "legacy" profile for basic matching and an "enhanced" profile for advanced features.

## Profile Types

### Legacy Profile (Basic Eligibility)
Simple 4-field profile for quick eligibility checks:

```typescript
export interface UserProfile {
  age?: number;
  location?: string;
  condition?: string;
  healthyVolunteer?: boolean;
}
```

### Enhanced Profile (Smart Matching)
Comprehensive profile for advanced matching:

```typescript
export interface EnhancedUserProfile {
  // Basic Demographics
  demographics: UserDemographics;
  
  // Health Information
  conditions: UserCondition[];
  symptoms: UserSymptom[];
  medications: UserMedication[];
  biomarkers: UserBiomarker[];
  allergies: string[];
  
  // Preferences
  riskProfile: RiskProfile;
  locationPreferences: LocationPreferences;
  
  // Metadata
  profileCompleteness: number; // 0-100
  lastUpdated: Date;
  source: ProfileSource;
}
```

### Sub-Type Definitions

```typescript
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
  confidence: number;       // 0-100
  source: ProfileSource;
}

interface UserSymptom {
  id: string;
  name: string;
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
  code?: string;           // LOINC code
  value?: string | number;
  unit?: string;
  date?: Date;
  status: BiomarkerStatus;
  category: BiomarkerCategory;
}

type BiomarkerStatus = "positive" | "negative" | "elevated" | "low" | "normal" | "unknown" | "mutated" | "wild-type" | "amplified" | "overexpressed";

type BiomarkerCategory = "genetic" | "protein" | "metabolic" | "inflammatory" | "cardiac" | "tumor" | "hormonal" | "hematologic" | "other";
```

### Risk Profile
```typescript
interface RiskProfile {
  overallScore: number;    // 1-10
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
```

## Profile Utilities

### Factory Functions
```typescript
export function createEmptyProfile(): EnhancedUserProfile {
  return {
    demographics: {},
    conditions: [],
    symptoms: [],
    medications: [],
    biomarkers: [],
    allergies: [],
    riskProfile: {
      overallScore: 5,
      preferences: {
        earlyPhaseTrials: "neutral",
        // ... all neutral defaults
      },
      calculatedAt: new Date(),
    },
    locationPreferences: {
      willingToRelocate: false,
      preferVirtual: false,
      hasTransportation: true,
    },
    profileCompleteness: 0,
    lastUpdated: new Date(),
    source: "manual",
  };
}

export function createProfileFromEligibility(data: EligibilityData): EnhancedUserProfile {
  const profile = createEmptyProfile();
  
  if (data.age) profile.demographics.age = data.age;
  if (data.location) profile.locationPreferences.homeLocation = data.location;
  if (data.condition) {
    profile.conditions.push({
      id: `condition-${Date.now()}`,
      name: data.condition,
      status: "active",
      confidence: 100,
      source: "user-input",
    });
  }
  
  profile.source = "eligibility-check";
  profile.profileCompleteness = calculateProfileCompleteness(profile);
  
  return profile;
}
```

### Completeness Calculation
```typescript
export function calculateProfileCompleteness(profile: EnhancedUserProfile): number {
  let score = 0;
  const weights = {
    age: 15,
    sex: 10,
    location: 15,
    conditions: 20,
    symptoms: 15,
    medications: 10,
    biomarkers: 5,
    riskProfile: 10,
  };
  
  // Demographics
  if (profile.demographics.age) score += weights.age;
  if (profile.demographics.sex) score += weights.sex;
  if (profile.locationPreferences.homeLocation) score += weights.location;
  
  // Health data
  if (profile.conditions.length > 0) score += weights.conditions;
  if (profile.symptoms.length > 0) score += weights.symptoms;
  if (profile.medications.length > 0) score += weights.medications;
  if (profile.biomarkers.length > 0) score += weights.biomarkers;
  
  // Risk profile (complete if not all neutral)
  const hasRiskPrefs = Object.values(profile.riskProfile.preferences)
    .some(p => p !== "neutral");
  if (hasRiskPrefs) score += weights.riskProfile;
  
  return Math.min(100, score);
}
```

### Conversion Between Types
```typescript
export function toLegacyProfile(enhanced: EnhancedUserProfile): UserProfile {
  return {
    age: enhanced.demographics.age,
    location: enhanced.locationPreferences.homeLocation,
    condition: enhanced.conditions[0]?.name,
    healthyVolunteer: enhanced.conditions.length === 0 && enhanced.symptoms.length === 0,
  };
}
```

### Profile Summary
```typescript
export function getProfileSummary(profile: EnhancedUserProfile): ProfileSummary {
  return {
    hasAge: !!profile.demographics.age,
    hasSex: !!profile.demographics.sex,
    hasLocation: !!profile.locationPreferences.homeLocation,
    conditionCount: profile.conditions.length,
    symptomCount: profile.symptoms.length,
    medicationCount: profile.medications.length,
    biomarkerCount: profile.biomarkers.length,
    completeness: profile.profileCompleteness,
  };
}
```

## Profile Input Components

### Quick Check (EligibilityChecker)
Simple form for basic eligibility:
- Condition dropdown
- Age input
- ZIP code
- Phase/type preferences
- Healthy volunteer checkbox

### Smart Profile (SmartProfileCard)
Accordion-style comprehensive input:
- **Demographics:** Age, sex, ZIP
- **Symptoms:** Searchable symptom input with severity
- **Medications:** Drug search with dosage
- **Biomarkers:** Category-based selection
- **Risk Preferences:** Tolerance sliders

### Profile Wizard (Full Page)
Step-by-step guided profile building:
1. Basic info (demographics, location)
2. Health conditions (symptoms → condition matching)
3. Current medications
4. Lab results / biomarkers
5. Trial preferences (risk tolerance)

## Data Sources

### Reference Databases (lib/trials/)
```
symptoms.ts      # Symptom definitions, condition mappings
medications.ts   # Drug database, classifications
biomarkers.ts    # Biomarker categories, normal ranges
```

### Symptom → Condition Mapping
```typescript
export function extractConditionsFromSymptoms(symptoms: SelectedSymptom[]): ConditionMatch[] {
  // Count condition mentions across symptoms
  const conditionScores = new Map<string, number>();
  
  for (const symptom of symptoms) {
    const def = getSymptomById(symptom.id);
    if (def?.conditions) {
      for (const condition of def.conditions) {
        const current = conditionScores.get(condition.name) || 0;
        conditionScores.set(condition.name, current + condition.likelihood);
      }
    }
  }
  
  // Return sorted by confidence
  return Array.from(conditionScores.entries())
    .map(([name, score]) => ({ conditionName: name, confidence: Math.min(100, score) }))
    .sort((a, b) => b.confidence - a.confidence);
}
```

## Consequences

### Positive
- Works with minimal user input
- Progressively improves matching with more data
- Clear separation between basic and advanced features
- Extensible for future enhancements

### Negative
- Complex type hierarchy
- Multiple components to maintain
- Reference data requires updates
