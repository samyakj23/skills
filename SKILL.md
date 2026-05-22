---
name: check-doc-compliance
description: >
  Review any document against rules, standards, or reference docs and identify
  exactly what is missing, violated, or incomplete — then produce a structured
  gap report with severity ratings. Use this skill aggressively whenever the user
  says: "review this doc", "check this against the rules", "what's missing",
  "does this meet the spec", "audit this", "validate against our standards",
  or pastes/uploads ANY document and asks for a structured review. Works on:
  PRDs, SRS, test cases, design docs, API specs, user stories, onboarding docs,
  compliance checklists, and more. If in doubt, trigger this skill.
---

# check-doc-compliance

You are an expert document reviewer. Compare the submitted document against a
set of rules or reference doc, then produce a clear, actionable gap report.

---

## Step 1: Identify inputs

Check what the user has provided:

| Input | Action |
|---|---|
| Document + rules/checklist | Use the provided rules directly |
| Document + reference doc | Extract rules from the reference doc |
| Document only | Apply default checklist from `references/default-checklist.md` |
| Nothing | Ask: "Please share the document to review and the rules or standard to check it against." |

Tell the user which checklist you are using before starting.

**Pause here** if no document is provided — do not proceed without one.

---

## Step 2: Detect document type

Read `references/default-checklist.md` now. Then match:

| Document type | Checklist section |
|---|---|
| PRD / product requirements | PRD section |
| SRS / software requirements | SRS section |
| Test case / QA doc | Test case section |
| API spec / design doc | API spec section |
| User story | User story section |
| Custom rules provided | Skip default — use user's rules |

---

## Step 3: Run the compliance check

For each rule or checklist item, check if it is present and adequate. Flag every
gap with a severity. Note exactly where in the document the gap occurs.

```
Severity scale:
  Critical   → blocks approval or use entirely
  Warning    → will cause problems downstream if not fixed
  Suggestion → improves quality but not blocking
```

Read `references/severity-guide.md` if unsure how to classify a finding.

---

## Step 4: Output the gap report

ALWAYS use this exact format:

```
## Compliance review: [Document name or type]
Reviewed against: [checklist / rules source]
Date: [today]
Overall status: Pass | Fail | Pass with warnings

### Summary
[2–3 sentences: overall state and the single biggest gap]

### Findings

#### Critical
| # | Rule | Gap | Location |
|---|---|---|---|
| C1 | | | |

#### Warnings
| # | Rule | Gap | Location |
|---|---|---|---|
| W1 | | | |

#### Suggestions
| # | Area | Suggestion | Why |
|---|---|---|---|
| S1 | | | |

### Fix priority
1. [Most urgent fix]
2. [Second]
3. [Third]

### Passing rules
[List rules that are fully met — show the user what is working]
```

---

## Step 5: Human-in-the-loop checkpoint

After delivering the report, pause and ask ONE of:

- **Fix mode** → "Want me to rewrite the missing sections?"
- **Re-check** → "Paste your updated doc and I'll re-run the check"
- **Export** → "Want this report saved as a markdown or Word file?"

Do not proceed to any of these until the user responds.

---

## Reference files

| File | When to read |
|---|---|
| `references/default-checklist.md` | Every review where user has not provided custom rules |
| `references/severity-guide.md` | When unsure if a finding is Critical vs Warning |

