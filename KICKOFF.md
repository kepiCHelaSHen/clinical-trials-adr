# KICKOFF PROMPT

Copy and paste everything below the line into a new Claude project conversation after attaching all the test artifacts.

---

## Your First Message to Claude:

```
I'm running a determinism test. I want you to rebuild a Clinical Trials Explorer module from scratch using only the documentation I've provided.

**Project Context:**
- Next.js 15 with App Router
- TypeScript strict mode
- Tailwind CSS
- Target: A healthcare application that helps users find and evaluate clinical trials from ClinicalTrials.gov

**Your attached knowledge base contains:**
1. ADR-001 through ADR-006 - Architectural decisions and patterns
2. RECONSTRUCTION-PROMPT.md - Step-by-step build guide with checkpoints
3. TYPE-DEFINITIONS.md - All TypeScript interfaces
4. REFERENCE-DATA.md - Constants, mappings, lookup tables
5. TEST-SCENARIOS.md - Acceptance criteria

**Instructions:**
1. First, read RECONSTRUCTION-PROMPT.md completely
2. Acknowledge the 9 phases and checkpoint structure
3. Begin with Phase 1: Foundation Setup
4. At each 🔍 CHECKPOINT, pause and ask me to verify before continuing
5. Show me the code for each step, explaining your decisions

**Ground Rules:**
- Only use information from the attached documents
- If something is ambiguous, ask me rather than guessing
- Follow the ADR patterns exactly
- Do NOT skip checkpoints - I need to verify each phase

Ready? Start by reading RECONSTRUCTION-PROMPT.md and give me a summary of what you're about to build.
```

---

## What to Expect

Claude should respond with something like:

> "I've read the RECONSTRUCTION-PROMPT.md. I'm about to build a Clinical Trials Explorer module with these major components:
> - Phase 1: Tailwind config, global styles, Card/Badge components
> - Phase 2: ClinicalTrials.gov API client with type transformations
> - Phase 3: Intelligence layer (summarizer, eligibility, scoring, geo)
> - ... [summary of all 9 phases]
> 
> Let's begin with Phase 1: Foundation Setup. First, I'll update your tailwind.config.ts..."

---

## How to Proceed Through Phases

After each checkpoint, respond with one of:

**If everything looks good:**
```
✅ Checkpoint passed. Continue to Phase [N+1].
```

**If something needs fixing:**
```
❌ Issue found: [describe the problem]
Please fix before we continue.
```

**If you want to see it running:**
```
⏸️ Pause here. I'm going to test this locally before continuing.
[... test it ...]
✅ Works. Continue to Phase [N+1].
```

---

## Project Setup (Do This First)

Before starting the conversation, make sure you have:

```bash
# Create new Next.js project
npx create-next-app@latest clinical-trials-test --typescript --tailwind --app --src-dir=false

# Navigate to project
cd clinical-trials-test

# Install required dependencies
npm install clsx lucide-react recharts

# Optional: Install if you want the full stack later
npm install @prisma/client
npm install -D prisma
```

Then attach these files to your Claude project:
- ADR-001-ARCHITECTURE.md
- ADR-002-DESIGN-SYSTEM.md
- ADR-003-STATE-MANAGEMENT.md
- ADR-004-API-INTEGRATION.md
- ADR-005-INTELLIGENCE-LAYER.md
- ADR-006-USER-PROFILE-SYSTEM.md
- RECONSTRUCTION-PROMPT.md
- TYPE-DEFINITIONS.md
- REFERENCE-DATA.md
- TEST-SCENARIOS.md
- README.md

---

## Alternative: Faster Kickoff

If you want Claude to move faster with fewer pauses:

```
I'm running a determinism test to rebuild a Clinical Trials Explorer.

Read all attached documents. Then execute the RECONSTRUCTION-PROMPT.md phases sequentially, only pausing at checkpoints marked 🔍.

For each phase:
1. Show complete code files (not snippets)
2. Use exact patterns from the ADRs
3. Copy types from TYPE-DEFINITIONS.md
4. Copy constants from REFERENCE-DATA.md

Begin now with Phase 1.
```

---

## Alternative: One Phase at a Time

If you want maximum control:

```
I'm running a determinism test. 

Read RECONSTRUCTION-PROMPT.md and tell me what Phase 1 requires. 
Don't write any code yet - just confirm you understand the requirements.
```

Then after confirmation:

```
Proceed with Phase 1. Show me all files that need to be created or modified.
```

---

## Tracking Progress

Keep a checklist as you go:

- [ ] Phase 1: Foundation Setup (Tailwind, globals.css, Card, Badge)
- [ ] Phase 2: API Integration (clinicaltrials-api.ts, route.ts)
- [ ] Phase 3: Intelligence Layer (summarizer, eligibility, scoring, geo)
- [ ] Phase 4: Core Trial Components (TrialCard, TrialCardV2, filters, etc.)
- [ ] Phase 5: User Profile System (user-profile.ts, EligibilityChecker)
- [ ] Phase 6: State Management (SavedTrialsContext, CompareContext)
- [ ] Phase 7: Main Page (page.tsx, TrialsExplorer.tsx)
- [ ] Phase 8: Detail Page ([id]/page.tsx, TrialDetailV2Content.tsx)
- [ ] Phase 9: Final Verification (run TEST-SCENARIOS.md)

---

## After Completion

Once all phases are done, compare with the original by asking:

```
We've completed the reconstruction. Now I want to compare against the original implementation.

Based on the architectural decisions we followed, what aspects do you think might differ from an original implementation? What alternative approaches could have been valid?
```

This will give insights into where the ADRs allowed flexibility vs. where they were prescriptive.
