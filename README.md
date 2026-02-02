# Motivation Letter Assistant

Generate tailored motivation letters using AI with continuous learning from feedback.

## Quick Start

### Prerequisites

- [Claude Code CLI](https://docs.anthropic.com/claude-code) installed
- This repository cloned locally 

### Run

```bash
cd lettreMotivation
claude
```

Then invoke the skill:

```
/motivationletter
```

## Commands

| Command | Description |
|---------|-------------|
| `/motivationletter` | Start a new letter (will ask for job offer) |
| `/motivationletter review <file>` | Add feedback to a past letter |
| `/motivationletter list` | List all stored letters |
| `/motivationletter stats` | View patterns and statistics |

## Project Structure

```
lettreMotivation/
├── knowledge-base/
│   ├── eduardo-profile.json   # Writing style, positioning, preferences
│   ├── extracted-data.json    # Full experience, skills, achievements
│   └── sources/               # Original documents (CV, LinkedIn, etc.)
│
├── companies/                 # One folder per company
│   └── {company}/
│       └── positions/
│           └── {position}/
│               ├── job-offer.md      # Original offer
│               ├── analysis.json     # Requirements matching
│               ├── conversation.md   # Full discussion log
│               ├── drafts/           # All versions (v1, v2...)
│               ├── final.md          # Approved version
│               └── outcome.json      # Result + learnings
│
├── templates/
│   ├── checklist.md           # Pre-generation checklist
│   └── letter-schema.json     # Letter storage format
│
└── .claude/
    └── skills/
        └── motivationletter/  # The skill definition
```

## Workflow Summary

1. **Provide job offer** → paste, URL, or file
2. **Review analysis** → skills matched, gaps identified
3. **Generate draft** → 5-part structure, 250-400 words
4. **Iterate** → feedback loop until approved
5. **Store** → final version + conversation log
6. **Track outcome** → interview/rejection → learnings

See [WORKFLOW.md](WORKFLOW.md) for detailed flow diagram.

## Customization

### Your Profile

Edit `knowledge-base/eduardo-profile.json`:

- `writing_style` - Tone, structure, dos/donts
- `positioning_by_role_type` - Angles for different job types
- `favorite_phrases` - Phrases that work well (updated automatically)

### Your Data

Edit `knowledge-base/extracted-data.json`:

- `experience` - Job history with achievements
- `skills` - Technical and soft skills
- `quantified_achievements` - Metrics to reference

## Learning Loop

The system learns from each letter:

- **Successful phrases** → added to `favorite_phrases`
- **Feedback patterns** → tracked in `feedback_patterns`
- **Outcomes** → stored per application for analysis

## License

Personal project - Not for redistribution.
