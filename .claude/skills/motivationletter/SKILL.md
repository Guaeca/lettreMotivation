---
name: motivationletter
description: Generate tailored motivation letters for job applications using Eduardo's knowledge base and structured analysis
argument-hint: "[company-name]"
---

# Motivation Letter Generator

Generate tailored motivation letters for Eduardo using his knowledge base and a structured checklist.

## Usage

```
/motivationletter <company-name>
```

## Workflow

When this skill is invoked:

### Step 1: Gather Job Offer
Ask Eduardo to provide the job offer. Accept:
- Pasted text
- URL to fetch
- File path to read

### Step 2: Load Knowledge Base
Read these files:
- `knowledge-base/eduardo-profile.json` - writing style, positioning, preferences
- `knowledge-base/extracted-data.json` - full experience, skills, achievements

### Step 3: Pre-Generation Checklist
**Create a position-specific checklist** at `companies/{company}/positions/{position}/checklist.md`
Copy structure from `templates/checklist.md` and **fill checkmarks [x] as you complete each item**:

1. **Analyze the job offer**:
   - Extract company name, position, requirements
   - Identify keywords and company values
   - List key responsibilities

2. **Match with Eduardo's profile**:
   - Find relevant skills from extracted-data.json
   - Select best experience highlights
   - Identify gaps and how to address them
   - Choose the right positioning from `positioning_by_role_type`

3. **Present the analysis** to Eduardo before drafting:
   ```
   Company: [name]
   Position: [title]
   Key Requirements: [list]
   Your Matching Skills: [list]
   Relevant Experience: [list]
   Gaps to Address: [list]
   Proposed Angle: [from positioning_by_role_type]
   ```

4. **Ask Eduardo** if the analysis looks correct and if there's anything to add

### Step 4: Generate Draft
Following Eduardo's writing style preferences from eduardo-profile.json:
- Use his preferred structure (5 parts)
- Apply his "dos" and avoid his "donts"
- Avoid phrases in "avoid_phrases"
- Keep to 250-400 words unless specified otherwise
- Include specific achievements with metrics from extracted-data.json
- Match language to job offer (French default, English if offer is in English)

### Step 5: Review Cycle
Present the draft and iterate:
- Ask for specific feedback
- Make revisions as requested
- Track each version

**CRITICAL - Version Control Rules:**
- **NEVER use Edit tool on draft files** - always create NEW version files
- When Eduardo gives feedback → create `drafts/v{N+1}.md` using Write tool
- Mark previous version header as "Status: Superseded by vN+1"
- Original drafts must remain unchanged for learning/comparison
- Example: feedback on v1 → create v2.md, don't edit v1.md

### Step 6: Finalize & Store
When Eduardo approves:
1. Create a new JSON file in `letters/` named `{YYYY-MM-DD}-{company-slug}.json`
2. Store all versions, analysis, and feedback using schema from `templates/letter-schema.json`
3. Ask Eduardo what worked well and what to improve
4. Update the knowledge base with learnings:
   - Add successful phrases to `favorite_phrases` in eduardo-profile.json
   - Update `feedback_patterns`
   - Increment counters in metadata

### Step 7: Track Outcome (Later)
When Eduardo shares outcome (interview/rejection):
- Update the letter file's `outcome` section
- Capture insights for future letters in `learnings`

## File Locations

- Profile & style: `knowledge-base/eduardo-profile.json`
- Full data: `knowledge-base/extracted-data.json`
- Source documents: `knowledge-base/sources/`
- Checklist: `templates/checklist.md`
- Letter schema: `templates/letter-schema.json`
- Stored letters: `letters/{date}-{company-slug}.json`

## Sub-commands

- `/motivationletter <company>` - Start a new letter
- `/motivationletter review <filename>` - Review a past letter with new feedback
- `/motivationletter list` - List all stored letters
- `/motivationletter stats` - Show statistics and patterns
