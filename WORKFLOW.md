# Motivation Letter Generator - Workflow

## Flow Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           /motivationletter <company>                        │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  STEP 1: GATHER JOB OFFER                                                   │
│  ─────────────────────────                                                  │
│  • Paste text / URL / file path                                             │
│  → Save to: companies/{company}/positions/{position}/job-offer.md           │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  STEP 2: LOAD KNOWLEDGE BASE                                                │
│  ───────────────────────────                                                │
│  • knowledge-base/eduardo-profile.json  (style, positioning)                │
│  • knowledge-base/extracted-data.json   (experience, skills)                │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  STEP 3: ANALYZE & MATCH                                                    │
│  ───────────────────────                                                    │
│  • Extract requirements from offer                                          │
│  • Match with Eduardo's skills/experience                                   │
│  • Identify gaps + mitigations                                              │
│  • Select positioning angle                                                 │
│  → Save to: analysis.json                                                   │
│  → Present to Eduardo for validation                                        │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  STEP 4: GENERATE DRAFT                                                     │
│  ──────────────────────                                                     │
│  • Follow 5-part structure                                                  │
│  • Apply writing style (dos/donts)                                          │
│  • Include metrics & achievements                                           │
│  • 250-400 words                                                            │
│  → Save to: drafts/v1.md                                                    │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  STEP 5: REVIEW CYCLE                                                       │
│  ───────────────────                                                        │
│                    ┌──────────────────┐                                     │
│                    │  Eduardo review  │◄─────────────┐                      │
│                    └────────┬─────────┘              │                      │
│                             │                        │                      │
│              ┌──────────────┴──────────────┐        │                      │
│              ▼                             ▼        │                      │
│        [Approved]                    [Feedback]     │                      │
│              │                             │        │                      │
│              │                             ▼        │                      │
│              │                      Apply changes   │                      │
│              │                             │        │                      │
│              │                             ▼        │                      │
│              │                    Save drafts/vN.md─┘                      │
│              ▼                                                              │
│  → Log all feedback in conversation.md                                      │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  STEP 6: FINALIZE                                                           │
│  ───────────────                                                            │
│  • Copy approved version → final.md                                         │
│  • Ask: "What worked well? What to improve?"                                │
│  • Update eduardo-profile.json:                                             │
│    - Add successful phrases to favorite_phrases                             │
│    - Update feedback_patterns                                               │
│    - Increment letters_generated                                            │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  STEP 7: TRACK OUTCOME (later)                                              │
│  ─────────────────────────────                                              │
│  When Eduardo shares result:                                                │
│  • Interview? Rejection? Ghosted?                                           │
│  → Save to: outcome.json                                                    │
│  → Capture learnings for future letters                                     │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Files Per Application

Each job application creates a complete folder:

```
companies/{company}/positions/{position}/
├── job-offer.md        ← Step 1: Original offer
├── analysis.json       ← Step 3: Requirements matching
├── conversation.md     ← Steps 3-6: Full discussion log
├── drafts/
│   ├── v1.md           ← Step 4: First draft
│   ├── v2.md           ← Step 5: Revisions
│   └── ...
├── final.md            ← Step 6: Approved version
└── outcome.json        ← Step 7: Result + learnings
```

---

## Step Details

### Step 1: Gather Job Offer

Accept input as:
- **Pasted text** - Copy/paste from job site
- **URL** - Fetch and parse automatically
- **File path** - Read from local file

### Step 3: Analysis Output

The analysis includes:
- **Requirements extracted** - Skills, experience, education
- **Strong matches** - Your qualifications that fit
- **Gaps identified** - Missing requirements + mitigations
- **Positioning** - Which angle to use (from `positioning_by_role_type`)
- **Keywords** - Terms to include from the offer

### Step 4: Draft Structure

Follow the 5-part structure:
1. **Hook** - Show you know the company (not generic)
2. **Why this role** - Genuine enthusiasm, specific reasons
3. **What I bring** - 2-3 key achievements with metrics
4. **Cultural fit** - Values alignment, team contribution
5. **Closing** - Clear call to action

### Step 6: Learning Loop

After each letter:
1. Ask what worked well
2. Ask what to improve
3. Update profile:
   - `favorite_phrases` - Phrases that landed well
   - `feedback_patterns` - Recurring feedback themes
   - `changelog` - Version history of style evolution

### Step 7: Outcome Tracking

Track results to improve future letters:
```json
{
  "outcome": "interview" | "rejection" | "ghosted" | "offer",
  "date": "2025-02-15",
  "notes": "Got interview, they liked the middleware experience",
  "learnings": ["Emphasize leadership numbers early", "Keep Rust gap honest"]
}
```

---

## Positioning Angles

Available in `eduardo-profile.json`:

| Role Type | Angle | Key Highlights |
|-----------|-------|----------------|
| `technical_lead` | "Je code ET je coordonne" | Continental SWTPL, Guaeca CTO |
| `engineering_manager` | "Leadership international + background technique" | 90 collab/4 pays, 8 PO |
| `embedded_engineer` | "17 ans C/C++ embarqué" | Continental cyber, Delphi AUTOSAR |
| `product_owner` | "PO avec background technique profond" | Continental PO, SAFe |
| `startup_cto` | "Fondateur + background corporate" | Guaeca, Fectoriz |
| `ai_ml_role` | "Pont embedded → IA moderne" | Guaeca RAG/agents |

---

## Quality Checklist

Before generating any draft:

- [ ] No generic phrases ("Je me permets...")
- [ ] Specific achievements with numbers
- [ ] Tailored to THIS company
- [ ] 250-400 words
- [ ] Professional but personable tone
- [ ] Gaps addressed honestly
