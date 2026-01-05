# Clinical Trials Explorer - ADR Documentation

This repository contains Architecture Decision Records (ADRs) and supporting documentation for reconstructing the Clinical Trials Explorer module from scratch.

## Purpose

These documents test the hypothesis that:

> Given sufficiently detailed architectural documentation, an AI assistant can produce functionally equivalent code to the original implementation.

This is a **functional determinism test** - exploring whether comprehensive documentation enables reproducible software development outcomes.

---

## Repository Structure

```
ADR/
├── README.md                    # This file - overview
├── ADR-001-ARCHITECTURE.md      # LEGO/Zero-Magic Architecture decisions
├── ADR-002-DESIGN-SYSTEM.md     # Component design system and styling
├── ADR-003-STATE-MANAGEMENT.md  # State management patterns
├── ADR-004-API-INTEGRATION.md   # External API integration patterns
├── ADR-005-INTELLIGENCE-LAYER.md # AI-assisted features (heuristics)
├── ADR-006-USER-PROFILE-SYSTEM.md # User profile system design
├── RECONSTRUCTION-PROMPT.md     # Master prompt for rebuilding from scratch
├── TYPE-DEFINITIONS.md          # Complete TypeScript type reference
├── TEST-SCENARIOS.md            # Acceptance criteria and test cases
├── REFERENCE-DATA.md            # Constants, mappings, and static data
└── KICKOFF.md                   # Instructions for starting reconstruction
```

---

## How to Use These Documents

### For Reconstruction Test

1. **Start a new Next.js project** (fresh, no existing clinical trials code)
2. **Read the ADRs first** - These establish the foundational patterns:
   - ADR-001: File structure and organization
   - ADR-002: Visual design system
   - ADR-003: How to manage state
   - ADR-004: How to integrate external APIs
   - ADR-005: How to build "intelligent" features
   - ADR-006: How to handle user profiles
3. **Follow RECONSTRUCTION-PROMPT.md** - Step-by-step guide with checkpoints
4. **Use TYPE-DEFINITIONS.md** - Copy these types as contracts
5. **Use REFERENCE-DATA.md** - Copy constants and mappings
6. **Verify with TEST-SCENARIOS.md** - Run through acceptance criteria

### For Code Review

Compare existing implementation against ADRs to find:
- Deviations from documented patterns
- Missing features from specifications
- Technical debt to address

### For Onboarding

New developers can read ADRs to understand:
- Why code is organized this way
- What patterns to follow
- How components interact

---

## ADR Summary

| ADR | Title | Key Decisions |
|-----|-------|---------------|
| 001 | Architecture | Single responsibility per file, barrel exports, server/client component split |
| 002 | Design System | Color palette, typography, Card/Badge primitives, variant patterns |
| 003 | State Management | Context for cross-cutting, useState for local, localStorage for persistence |
| 004 | API Integration | Raw types → Normalized types → Transform functions, internal proxy routes |
| 005 | Intelligence Layer | Pure utility functions for summaries, scoring, insights; display props helpers |
| 006 | User Profile | Basic UserProfile + EnhancedUserProfile, completeness calculation |

---

## Technology Stack

- **Framework:** Next.js 15 with App Router
- **Language:** TypeScript (strict mode)
- **Styling:** Tailwind CSS
- **Icons:** Lucide React
- **Charts:** Recharts
- **API:** ClinicalTrials.gov API v2

---

## Success Criteria

A reconstruction is considered successful if:

1. ✅ All pages load without errors
2. ✅ All TEST-SCENARIOS pass
3. ✅ Visual design matches ADR-002 specifications
4. ✅ Code follows ADR-001 architecture patterns
5. ✅ TypeScript compiles with no errors
6. ✅ Feature parity with original implementation

---

## Notes on Determinism

**What IS deterministic:**
- Type structures
- API contracts
- Algorithm logic (scoring weights, thresholds)
- UI component structure
- State management patterns

**What is NOT deterministic:**
- Exact code formatting
- Variable naming (within reason)
- CSS micro-adjustments
- Error message wording
- Comment style

The goal is **functional equivalence**, not byte-for-byte identical code.

---

## License

This documentation is provided for educational and research purposes.

---

## Contributing

If you discover gaps in the documentation that prevented successful reconstruction, please open an issue describing:
1. What step you were on
2. What information was missing
3. What assumption you had to make

This helps improve the documentation's completeness.
