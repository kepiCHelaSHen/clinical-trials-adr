# Clinical Trials Explorer: Reconstruction Prompt

## Overview
This document provides a step-by-step guide for reconstructing the Clinical Trials Explorer module from scratch. It is designed to test determinism: given the same specifications, can an AI assistant produce equivalent functionality?

**Human-in-the-Loop Checkpoints:** This prompt includes explicit checkpoints where a human should review progress before continuing. These are marked with 🔍 **CHECKPOINT**.

---

## Prerequisites

Before starting, ensure you have:
- [ ] Next.js 15 project initialized with TypeScript
- [ ] Tailwind CSS configured
- [ ] The following dependencies in package.json:
  ```json
  {
    "dependencies": {
      "clsx": "^2.1.1",
      "lucide-react": "^0.460.0",
      "recharts": "^3.5.1"
    }
  }
  ```

---

## Phase 1: Foundation Setup

### Step 1.1: Configure Design Tokens

Read `ADR-002-DESIGN-SYSTEM.md` for the complete color palette and typography.

**Task:** Update `tailwind.config.ts` with:
- Primary colors: #1C6DD0 (DEFAULT), #0D1B2A (dark), #E4F0FB (light)
- Neutral scale: 0, 50, 200, 700, 900
- Accent colors: teal, green, amber, orange, red, purple
- Font: Inter with system fallbacks
- Max container width: 1280px

### Step 1.2: Configure Global Styles

**Task:** Update `styles/globals.css` with:
- Base styles for html/body
- Component classes: `.container-app`, `.btn-primary`, `.btn-secondary`, `.card`, `.input`, `.label`
- See ADR-002 for exact Tailwind class compositions

### Step 1.3: Create Common Components

**Location:** `components/common/`

**Files to create:**
1. `Card.tsx` - Reusable card wrapper with hover and padding variants
2. `Badge.tsx` - Status badges with variant colors
3. `index.ts` - Barrel exports

See ADR-002 for component interfaces and styling.

🔍 **CHECKPOINT 1:** Review the foundation setup
- [ ] Tailwind config has all custom colors
- [ ] Global CSS has all component classes
- [ ] Card and Badge components render correctly
- [ ] Run the dev server to verify no errors

---

## Phase 2: API Integration Layer

### Step 2.1: ClinicalTrials.gov API Client

Read `ADR-004-API-INTEGRATION.md` for the complete pattern.

**Location:** `lib/clinicaltrials-api.ts`

**Task:** Implement the API client with:
1. Raw API types (`CTGStudy`, `CTGSearchResponse`, etc.)
2. Normalized types (`Trial`, `TrialSite`)
3. Status/Phase mapping constants (bidirectional)
4. Transform function (`transformStudy`)
5. Public functions: `searchTrials`, `getTrialByNctId`, `getTrialCount`
6. Reference data exports: `CONDITION_AREAS`, `PHASES`, `STATUSES`, `STUDY_TYPES`

**API Endpoint:** `https://clinicaltrials.gov/api/v2`

### Step 2.2: Internal API Route

**Location:** `app/api/trials/route.ts`

**Task:** Create a GET handler that:
1. Extracts filter params from URL
2. Calls `searchTrials` with options
3. Returns JSON response
4. Handles errors with 500 status

🔍 **CHECKPOINT 2:** Verify API integration
- [ ] Can fetch trials from ClinicalTrials.gov
- [ ] Data transforms correctly to normalized types
- [ ] Internal API route returns proper JSON
- [ ] Test with: `GET /api/trials?status=Recruiting&condition=Cancer`

---

## Phase 3: Intelligence Layer

### Step 3.1: Trial Summarizer

Read `ADR-005-INTELLIGENCE-LAYER.md` for the complete specification.

**Location:** `lib/trials/summarizer.ts`

**Task:** Implement:
- `generateTrialSummary(trial)` → `TrialSummary`
- `generateHeadline(trial)` - Status and phase-aware
- `generateDescription(trial)` - 2-4 sentences
- `generateKeyPoints(trial)` - Bullet points
- `estimateReadingTime(text)` - Word count based

### Step 3.2: Eligibility Matcher

**Location:** `lib/trials/eligibility.ts`

**Task:** Implement:
- `calculateMatch(user, trial)` → `MatchResult`
- Weighted scoring: Age (30), Condition (35), Location (20), Health Status (15)
- Factor matching functions with match/partial/mismatch/unknown status
- `getMatchDisplayProps(category)` - Colors and labels

### Step 3.3: Trial Insights

**Location:** `lib/trials/scoring.ts`

**Task:** Implement:
- `generateTrialInsights(trial)` → `TrialInsightsData`
- Enrollment velocity heuristics (site count, time active)
- Sponsor reliability scoring (known sponsor lists)
- Closing soon detection (completion date proximity)
- Overall health calculation

### Step 3.4: Geographic Access

**Location:** `lib/trials/geo.ts`

**Task:** Implement:
- City and state coordinate lookup tables (major US cities)
- `parseLocation(location)` → coordinates
- `calculateDistance(from, to)` - Haversine formula
- `estimateDriveTime(miles)` - 45 mph average
- `calculateAccess(userLocation, trial)` → `AccessResult`
- `getAccessDisplayProps(level)` - Colors and labels

### Step 3.5: Module Index

**Location:** `lib/trials/index.ts`

**Task:** Create barrel exports for all functions and types.

🔍 **CHECKPOINT 3:** Verify intelligence layer
- [ ] Summary generation produces readable text
- [ ] Match scoring returns sensible scores (test with sample data)
- [ ] Insights correctly identify sponsor reliability
- [ ] Distance calculations are accurate
- [ ] All functions handle missing data gracefully

---

## Phase 4: Core Trial Components

### Step 4.1: Trial Card Components

**Location:** `components/trials/`

**Files to create:**
1. `TrialCard.tsx` - Original simple card
2. `TrialCardV2.tsx` - Enhanced card with variants:
   - `default` - Full info with AI summary
   - `compact` - Grid-friendly minimal
   - `featured` - Hero style with image
   - `minimal` - Single line

**Requirements:**
- Phase/Status badges with appropriate colors
- Condition tags
- Sponsor with reliability indicator
- Location info
- Action links (View details, Interest button)
- Save and Compare buttons

### Step 4.2: Intelligence Display Components

**Files to create:**
1. `AISummary.tsx` - Variants: card, inline, compact
2. `MatchScore.tsx` - Variants: card, badge, detailed
3. `TrialInsights.tsx` - Variants: card, compact, detailed
4. `AccessInfo.tsx` - Variants: card, compact, inline

Each component should:
- Use `useMemo` to memoize calculations
- Support multiple display variants
- Use the intelligence layer utilities
- Handle missing data gracefully

### Step 4.3: Filter Components

**Files to create:**
1. `TrialFilters.tsx` - Search input, condition/phase/status dropdowns
2. `TrialSort.tsx` - Sort by dropdown with order toggle

**Export type:** `FilterState` interface

### Step 4.4: Module Index

**Location:** `components/trials/index.ts`

**Task:** Barrel exports for all components and types.

🔍 **CHECKPOINT 4:** Verify trial components
- [ ] TrialCard renders correctly with sample data
- [ ] All TrialCardV2 variants display properly
- [ ] Intelligence components show correct info
- [ ] Filters work and emit filter state changes
- [ ] No TypeScript errors

---

## Phase 5: User Profile System

Read `ADR-006-USER-PROFILE-SYSTEM.md` for the complete specification.

### Step 5.1: Profile Types and Utilities

**Location:** `lib/trials/user-profile.ts`

**Task:** Implement:
- `EnhancedUserProfile` type and sub-types
- `createEmptyProfile()` factory
- `calculateProfileCompleteness(profile)`
- `getProfileSummary(profile)`
- `toLegacyProfile(enhanced)` converter

### Step 5.2: Eligibility Checker Component

**Location:** `components/trials/EligibilityChecker.tsx`

**Task:** Create form with:
- Condition dropdown (from `CONDITION_AREAS`)
- Age input
- ZIP code input (5 digits, numeric only)
- Phase dropdown
- Study type dropdown
- Healthy volunteer checkbox
- Submit button

**Export type:** `EligibilityData`

### Step 5.3: Smart Profile Component (Optional Advanced Feature)

**Location:** `components/trials/SmartProfileCard.tsx`

**Task:** Accordion-style profile input with sections:
- Demographics (age, sex, ZIP)
- Symptoms (placeholder for now)
- Medications (placeholder)
- Biomarkers (placeholder)
- Risk preferences (placeholder)

Show completeness indicator.

🔍 **CHECKPOINT 5:** Verify profile system
- [ ] Eligibility checker form works
- [ ] Form submission emits correct data
- [ ] Profile completeness calculates correctly
- [ ] Legacy profile conversion works

---

## Phase 6: State Management (Context Providers)

Read `ADR-003-STATE-MANAGEMENT.md` for patterns.

### Step 6.1: Saved Trials Context

**Location:** `components/trials/saved/`

**Files:**
1. `SavedTrialsContext.tsx` - Provider with localStorage persistence
2. `SaveTrialButton.tsx` - Toggle button component
3. `SavedTrialsIndicator.tsx` - Badge showing count
4. `index.ts` - Barrel exports

**Context value:**
- `savedTrials: SavedTrial[]`
- `saveTrial(trial, status)`
- `removeTrial(nctId)`
- `isSaved(nctId)`
- `count`

### Step 6.2: Compare Context

**Location:** `components/trials/compare/`

**Files:**
1. `CompareContext.tsx` - Provider (max 3 trials)
2. `CompareButton.tsx` - Add/remove from compare
3. `CompareBar.tsx` - Floating bar at bottom
4. `index.ts` - Barrel exports

### Step 6.3: Providers Wrapper

**Location:** `app/clinical-trials/TrialsProviders.tsx`

Wrap children with `SavedTrialsProvider` and `CompareProvider`.

### Step 6.4: Layout Integration

**Location:** `app/clinical-trials/layout.tsx`

Wrap children with `TrialsProviders`.

🔍 **CHECKPOINT 6:** Verify state management
- [ ] Saving a trial persists to localStorage
- [ ] Saved state survives page refresh
- [ ] Compare limit (3) is enforced
- [ ] Compare bar appears when trials selected

---

## Phase 7: Main Page Implementation

### Step 7.1: Server Component (Data Fetching)

**Location:** `app/clinical-trials/page.tsx`

**Task:**
1. Fetch initial data with `searchTrials({ filters: { status: "Recruiting" } })`
2. Fetch recruiting count
3. Render hero section with stats
4. Pass data to client component
5. Handle errors with fallback UI

**Hero section elements:**
- Gradient background
- Badge: "Trials by AI Deterministic Systems"
- Heading with accent color
- Subheading
- Stats badges (trial count, condition areas)
- Action links (Insights, ClinicalTrials.gov)
- Hero image area
- Decorative wave at bottom

### Step 7.2: Client Component (Interactivity)

**Location:** `app/clinical-trials/TrialsExplorer.tsx`

**State to manage:**
- `trials: Trial[]`
- `isLoading`, `error`
- `totalCount`, `currentPage`, `nextPageToken`, `pageTokenHistory`
- `filters: FilterState`
- `sortBy`, `sortOrder`
- `viewMode`
- `sidebarMode` (eligibility vs smart)
- `userProfile`, `enhancedProfile`

**Features:**
1. Two-column layout (sidebar + content)
2. Sidebar: Toggle between quick check and smart match
3. Filter bar at top of content
4. View mode toggle (5 modes)
5. Trial cards grid/list
6. Pagination controls
7. Interest modal
8. Compare bar

🔍 **CHECKPOINT 7:** Verify main page
- [ ] Hero section renders correctly
- [ ] Initial trials load on page load
- [ ] Filters trigger new searches
- [ ] Pagination works (next/prev/first)
- [ ] View modes switch correctly
- [ ] Eligibility check updates search
- [ ] No console errors

---

## Phase 8: Detail Page Implementation

### Step 8.1: Dynamic Route

**Location:** `app/clinical-trials/[id]/page.tsx`

**Task:**
1. Validate NCT ID format (regex: `/^NCT\d{8}$/i`)
2. Fetch trial by ID with `getTrialByNctId`
3. Show 404 if not found
4. Render header with badges, title, conditions, sponsor
5. Pass to client content component

### Step 8.2: Detail Content (Client)

**Location:** `app/clinical-trials/[id]/TrialDetailV2Content.tsx`

**Layout:** Two-column (content + sidebar)

**Content column:**
1. AI Summary card (prominent)
2. About This Study section
3. Drug interaction warning (if medications)
4. Eligibility Criteria
5. Study Locations grid
6. Similar Trials
7. Next Steps guide

**Sidebar:**
1. Quick profile input
2. Match Score
3. Access Info
4. Trial Insights
5. Quick Facts card (dark)
6. Disclaimer
7. Decorative image

### Step 8.3: Not Found Page

**Location:** `app/clinical-trials/[id]/not-found.tsx`

Simple centered card with icon, message, and back link.

🔍 **CHECKPOINT 8:** Verify detail page
- [ ] Valid NCT IDs load trial data
- [ ] Invalid IDs show 404
- [ ] All sections render correctly
- [ ] Profile input updates match score
- [ ] Access info shows correct distance
- [ ] Links work (sites, ClinicalTrials.gov)

---

## Phase 9: Final Verification

### Functional Requirements Checklist
- [ ] Search trials by keyword
- [ ] Filter by condition, phase, status, study type, location
- [ ] Sort results by relevance, date, title
- [ ] View trial details
- [ ] Check eligibility and see matching trials
- [ ] Save trials to watchlist
- [ ] Compare up to 3 trials
- [ ] See AI summaries
- [ ] See match scores with profile
- [ ] See location/access information
- [ ] See trial health insights
- [ ] Pagination through results

### Non-Functional Requirements Checklist
- [ ] Responsive design (mobile-friendly)
- [ ] Accessible (keyboard navigation, aria labels)
- [ ] Fast initial load (server-side rendering)
- [ ] Graceful error handling
- [ ] TypeScript strict mode passes
- [ ] No ESLint errors

### Visual Requirements Checklist
- [ ] Blue/teal medical aesthetic
- [ ] Consistent badge colors for statuses
- [ ] Card shadows and rounded corners
- [ ] Proper spacing and typography
- [ ] Loading skeletons
- [ ] Empty states

---

## Appendix: File Manifest

```
app/
  clinical-trials/
    page.tsx                    # Main page (server)
    TrialsExplorer.tsx          # Main page (client)
    TrialsProviders.tsx         # Context wrapper
    layout.tsx                  # Layout with providers
    compare/
      page.tsx                  # Compare page
      ComparePageClient.tsx
    saved/
      page.tsx                  # Saved trials page
      SavedTrialsPageClient.tsx
    [id]/
      page.tsx                  # Detail page (server)
      TrialDetailV2Content.tsx  # Detail page (client)
      TrialDetailInterestButton.tsx
      not-found.tsx
  api/
    trials/
      route.ts                  # API proxy route

components/
  common/
    Card.tsx
    Badge.tsx
    index.ts
  trials/
    TrialCard.tsx
    TrialCardV2.tsx
    TrialFilters.tsx
    TrialSort.tsx
    AISummary.tsx
    MatchScore.tsx
    AccessInfo.tsx
    TrialInsights.tsx
    EligibilityChecker.tsx
    SmartProfileCard.tsx
    TrialInterestModal.tsx
    HowItWorksCard.tsx
    SaveProfileCard.tsx
    saved/
      SavedTrialsContext.tsx
      SaveTrialButton.tsx
      SavedTrialsIndicator.tsx
      index.ts
    compare/
      CompareContext.tsx
      CompareButton.tsx
      CompareBar.tsx
      index.ts
    index.ts

lib/
  clinicaltrials-api.ts         # External API client
  trials/
    summarizer.ts               # AI summary generation
    eligibility.ts              # Match scoring
    scoring.ts                  # Trial insights
    geo.ts                      # Distance calculations
    user-profile.ts             # Profile types & utilities
    index.ts                    # Barrel exports
```

---

## Success Criteria

The reconstruction is successful if:

1. **Functional Parity:** All features from the original work identically
2. **Visual Similarity:** UI matches the design system (colors, spacing, components)
3. **Type Safety:** No TypeScript errors, strict mode enabled
4. **Code Quality:** Follows ADR patterns (LEGO architecture, state management, etc.)
5. **Performance:** Comparable load times, no unnecessary re-renders

**Determinism Test:** If this prompt produces functionally equivalent code to the original implementation, it demonstrates that the architectural decisions are sufficiently well-documented to enable reproducible results.
