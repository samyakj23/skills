# Severity classification guide

Use this when you're unsure whether a finding is Critical, Warning, or Suggestion.

---

## Critical

Flag as Critical when the absence of something would:
- Block the document from being approved or used
- Cause a build, test, or integration to fail with certainty
- Create a security or compliance risk
- Make the document untrustworthy or unactionable

**Examples:**
- A test case with no expected result (you can't determine pass/fail)
- A PRD with no acceptance criteria (QA can't validate anything)
- An API spec missing authentication details (integration is insecure)
- An SRS with requirements that are not uniquely identified (no traceability)
- A user story with no acceptance criteria (nothing to build to)

**Rule of thumb:** If someone tried to act on this document right now, would this gap
cause immediate failure or harm? If yes → Critical.

---

## Warning

Flag as Warning when the absence of something:
- Won't block immediate use but will likely cause problems later
- Creates ambiguity that different people will interpret differently
- Is a known best practice that experienced teams consistently apply
- Increases risk of rework, miscommunication, or missed edge cases

**Examples:**
- A PRD that uses vague language like "the system should respond quickly"
- Test cases with no test data specified (works in dev, breaks in staging)
- An API spec that documents 200 responses but not 4xx/5xx
- A user story that bundles two unrelated features into one
- An SRS with no version history (no way to track what changed)

**Rule of thumb:** If someone built or tested based on this as-is, would there likely
be a misunderstanding or a missed case within the next sprint? If yes → Warning.

---

## Suggestion

Flag as Suggestion when:
- The document is functional without it but would be meaningfully better with it
- It's a nice-to-have that improves readability, onboarding, or long-term maintenance
- It's a convention or style improvement, not a correctness issue

**Examples:**
- Adding a glossary to a long SRS (helpful but not required)
- Including example payloads in an API spec (speeds up integration but not mandatory)
- Adding a "background / motivation" section to a PRD
- Splitting a long test case into two shorter focused ones
- Adding inline comments to complex acceptance criteria

**Rule of thumb:** Would a senior reviewer mention this in a code/doc review as
"consider adding..." rather than "you must add..."? If yes → Suggestion.

---

## Escalation rules

- If a document has **3 or more Criticals**, set overall status to **Fail**
- If a document has **no Criticals but 5+ Warnings**, set overall status to **Pass with warnings**
- If a document has only Suggestions, set overall status to **Pass**
- Always list Criticals before Warnings before Suggestions in the report
