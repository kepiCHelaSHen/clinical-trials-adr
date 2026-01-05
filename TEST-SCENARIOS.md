# Test Scenarios & Acceptance Criteria

This document defines specific test scenarios to verify the Clinical Trials Explorer implementation. Each scenario includes expected behavior and pass/fail criteria.

---

## 1. Initial Page Load

### Scenario 1.1: Hero Section Rendering
**Given:** User navigates to `/clinical-trials`
**When:** Page loads
**Then:**
- [ ] Gradient background (blue/teal) is visible
- [ ] "Trials by Norstella Cares" badge appears
- [ ] Main heading includes "right for you" with accent color
- [ ] Stats badges show trial count and condition count
- [ ] "View Insights & Analytics" button is clickable
- [ ] "Powered by ClinicalTrials.gov" link opens in new tab
- [ ] Bottom wave SVG creates smooth transition

### Scenario 1.2: Initial Data Fetch
**Given:** User loads the page
**When:** Server component fetches data
**Then:**
- [ ] Loading skeleton appears briefly
- [ ] Trial cards load within 3 seconds
- [ ] Recruiting trials are shown by default
- [ ] Total count is displayed in header
- [ ] No console errors

### Scenario 1.3: API Error Handling
**Given:** ClinicalTrials.gov API is unavailable
**When:** Page attempts to load
**Then:**
- [ ] Error card with amber border appears
- [ ] Error message mentions "Unable to load trials"
- [ ] Link to ClinicalTrials.gov direct is provided
- [ ] Page does not crash

---

## 2. Filtering & Search

### Scenario 2.1: Condition Filter
**Given:** Trials are loaded
**When:** User selects "Cancer" from condition dropdown
**Then:**
- [ ] Loading state shows
- [ ] Results update to cancer-related trials
- [ ] Total count updates
- [ ] Filter value persists in dropdown
- [ ] Page resets to 1

### Scenario 2.2: Multiple Filters
**Given:** Condition filter is set to "Cancer"
**When:** User also sets Phase to "Phase 3" and Status to "Recruiting"
**Then:**
- [ ] All three filters are applied
- [ ] Results show only Phase 3 recruiting cancer trials
- [ ] Filters can be cleared individually
- [ ] "Clear All Filters" button appears when filters active

### Scenario 2.3: Empty Results
**Given:** Filters are set to very restrictive combination
**When:** No trials match
**Then:**
- [ ] Empty state card appears
- [ ] Message suggests adjusting filters
- [ ] "Clear All Filters" button is prominent

### Scenario 2.4: Text Search
**Given:** User types "breast cancer" in search input
**When:** User submits search (or debounce triggers)
**Then:**
- [ ] Results filter to breast cancer related trials
- [ ] Condition tags show "Breast Cancer" or similar
- [ ] Search term is preserved in input

---

## 3. Pagination

### Scenario 3.1: Next Page Navigation
**Given:** Results have multiple pages (totalCount > 20)
**When:** User clicks "Next" button
**Then:**
- [ ] Next page of results loads
- [ ] Page number updates (Page 2 of X)
- [ ] "Previous" button becomes enabled
- [ ] Page scrolls to top smoothly

### Scenario 3.2: Previous Page Navigation
**Given:** User is on page 2+
**When:** User clicks "Previous"
**Then:**
- [ ] Previous page loads correctly
- [ ] Page number decrements
- [ ] Same trials from before appear
- [ ] Token history is managed correctly

### Scenario 3.3: First Page Navigation
**Given:** User is on page 5
**When:** User clicks "First Page" (double chevron)
**Then:**
- [ ] Returns to page 1
- [ ] Original first-page results appear
- [ ] Pagination history is cleared

---

## 4. Trial Cards

### Scenario 4.1: Default Card Display
**Given:** Trials are loaded in Enhanced view mode
**When:** User views trial cards
**Then:**
- [ ] Phase badge shows correct color (Phase 1=blue, Phase 2=primary, Phase 3=green)
- [ ] Status badge shows correct color (Recruiting=green, Completed=gray)
- [ ] Title is limited to 2 lines
- [ ] Conditions are shown as tags (max 3)
- [ ] Sponsor name and type are visible
- [ ] Age range is displayed
- [ ] "View details" link works
- [ ] "I might be interested" appears for recruiting trials

### Scenario 4.2: View Mode Toggle
**Given:** Trials are displayed
**When:** User clicks different view mode icons
**Then:**
- Enhanced: Shows AI summary, insights, full layout
- Standard: Original simple card format
- Compact Grid: 2-column, minimal info
- Featured Grid: Large cards with images
- Minimal: Single-line items

### Scenario 4.3: AI Summary Display
**Given:** Enhanced view mode is active
**When:** User views a trial card
**Then:**
- [ ] Sparkles icon indicates AI feature
- [ ] Headline is contextual (mentions phase, status)
- [ ] Key points are bulleted
- [ ] Reading time is shown

### Scenario 4.4: Match Score (with profile)
**Given:** User has entered profile data (age: 45, location: "Boston, MA")
**When:** Viewing trial cards
**Then:**
- [ ] Match score badge appears on cards
- [ ] Score shows percentage (e.g., "72%")
- [ ] Color indicates match level (green=excellent, blue=good, amber=partial)
- [ ] Expanding shows factor breakdown

---

## 5. Eligibility Checker

### Scenario 5.1: Basic Eligibility Check
**Given:** User is on sidebar "Quick Check" mode
**When:** User fills form:
  - Condition: "Diabetes"
  - Age: 55
  - ZIP: 02115
  - Healthy volunteer: unchecked
And clicks "Find Matching Trials"
**Then:**
- [ ] Results filter to diabetes, recruiting trials
- [ ] Banner shows "Found X potential matching trials"
- [ ] Trials near Boston appear first (if location filtering works)
- [ ] Match scores appear on cards

### Scenario 5.2: Clear Eligibility
**Given:** Eligibility filter is active
**When:** User clicks "Clear & Show All"
**Then:**
- [ ] Banner disappears
- [ ] All recruiting trials show again
- [ ] Filters reset to defaults
- [ ] User profile clears

### Scenario 5.3: ZIP Code Validation
**Given:** User is entering ZIP code
**When:** User types "abc12345"
**Then:**
- [ ] Only digits are accepted
- [ ] Maximum 5 characters
- [ ] Invalid characters are stripped

---

## 6. Trial Detail Page

### Scenario 6.1: Valid Trial Navigation
**Given:** User clicks "View details" on a trial
**When:** Detail page loads for NCT12345678
**Then:**
- [ ] Header shows phase, status, study type badges
- [ ] NCT ID links to ClinicalTrials.gov
- [ ] Title is prominent
- [ ] Conditions are shown as tags
- [ ] Sponsor info is visible
- [ ] AI Summary card is prominent
- [ ] All sections load (About, Eligibility, Locations, etc.)

### Scenario 6.2: Invalid NCT ID
**Given:** User navigates to `/clinical-trials/INVALID123`
**When:** Page loads
**Then:**
- [ ] 404 page is shown
- [ ] "Trial Not Found" message appears
- [ ] Link back to all trials works

### Scenario 6.3: Profile Input on Detail Page
**Given:** User is on trial detail page
**When:** User enters age (50) and ZIP (10001)
**Then:**
- [ ] Match score updates in sidebar
- [ ] Access info shows distance to nearest site
- [ ] Insights remain visible

### Scenario 6.4: Site Information
**Given:** Trial has multiple sites
**When:** User views Locations section
**Then:**
- [ ] Sites are displayed in grid
- [ ] Contact info (phone, email) is clickable
- [ ] "Get Directions" button opens Google Maps
- [ ] "View all locations" link appears if >10 sites

---

## 7. Save & Compare Features

### Scenario 7.1: Save Trial
**Given:** User views a trial card
**When:** User clicks save (bookmark) button
**Then:**
- [ ] Icon toggles to filled/active state
- [ ] Toast or visual feedback confirms save
- [ ] Saved count updates in header (if visible)
- [ ] Trial persists after page refresh

### Scenario 7.2: Remove Saved Trial
**Given:** Trial is already saved
**When:** User clicks save button again
**Then:**
- [ ] Icon toggles to unfilled/inactive
- [ ] Trial is removed from saved list
- [ ] Count decrements

### Scenario 7.3: Add to Compare
**Given:** User views trial cards
**When:** User clicks compare button on 2 trials
**Then:**
- [ ] Compare bar appears at bottom
- [ ] Bar shows 2 trial thumbnails
- [ ] "Compare" button is enabled
- [ ] Counter shows "2/3"

### Scenario 7.4: Compare Limit
**Given:** 3 trials are in compare list
**When:** User tries to add 4th trial
**Then:**
- [ ] Addition is blocked
- [ ] Message indicates max reached
- [ ] Existing trials remain in compare

---

## 8. Performance & Accessibility

### Scenario 8.1: Loading Performance
**Given:** Clean browser cache
**When:** User loads main page
**Then:**
- [ ] First contentful paint < 2s
- [ ] Interactive < 3s
- [ ] No layout shifts after load

### Scenario 8.2: Keyboard Navigation
**Given:** User navigates with keyboard only
**When:** User tabs through page
**Then:**
- [ ] All interactive elements are focusable
- [ ] Focus order is logical
- [ ] Focus indicators are visible
- [ ] Dropdowns are operable with keyboard

### Scenario 8.3: Screen Reader
**Given:** Screen reader is active
**When:** User navigates trial cards
**Then:**
- [ ] Trial title is announced
- [ ] Status badges have accessible text
- [ ] Buttons have descriptive labels

---

## 9. Edge Cases

### Scenario 9.1: Minimal Trial Data
**Given:** Trial has minimal data (missing optional fields)
**When:** Page renders
**Then:**
- [ ] No errors or crashes
- [ ] Missing sections gracefully hidden or show placeholder
- [ ] AI summary provides fallback text

### Scenario 9.2: Very Long Text
**Given:** Trial has very long title or description
**When:** Page renders
**Then:**
- [ ] Text is truncated with ellipsis
- [ ] Hover/expansion shows full text
- [ ] Layout doesn't break

### Scenario 9.3: Rapid Filter Changes
**Given:** User changes filters quickly
**When:** Multiple API requests are in flight
**Then:**
- [ ] Only final result is displayed
- [ ] No race condition showing stale data
- [ ] Loading state is consistent

### Scenario 9.4: Offline/Network Error
**Given:** Network connection drops
**When:** User performs action requiring API
**Then:**
- [ ] Error message is shown
- [ ] Retry option is available
- [ ] App doesn't crash

---

## Verification Checklist

| Category | Scenarios | Pass | Fail |
|----------|-----------|------|------|
| Initial Load | 1.1-1.3 | | |
| Filtering | 2.1-2.4 | | |
| Pagination | 3.1-3.3 | | |
| Trial Cards | 4.1-4.4 | | |
| Eligibility | 5.1-5.3 | | |
| Detail Page | 6.1-6.4 | | |
| Save/Compare | 7.1-7.4 | | |
| Performance | 8.1-8.3 | | |
| Edge Cases | 9.1-9.4 | | |

**Overall Pass Criteria:** All critical scenarios (Initial Load, Filtering, Trial Cards, Detail Page) must pass. Other categories allow 1 failure each.
