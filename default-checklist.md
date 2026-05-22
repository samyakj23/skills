# Default compliance checklists

Use the section matching the document type. If the document spans multiple types, apply all relevant sections.

---

## PRD (Product Requirements Document)

| # | Requirement | Why it matters |
|---|---|---|
| P1 | Problem statement defined | Without this, the team doesn't know what they're solving |
| P2 | Target users / personas identified | Needed to validate scope and design decisions |
| P3 | Goals and success metrics stated | Defines what "done" looks like |
| P4 | Out-of-scope items explicitly listed | Prevents scope creep |
| P5 | Functional requirements listed | Core of the document |
| P6 | Non-functional requirements listed | Performance, security, scalability |
| P7 | Assumptions and dependencies noted | Unspoken assumptions cause surprises |
| P8 | Open questions / risks section | Flags unresolved decisions |
| P9 | Acceptance criteria per feature | Needed for QA and sign-off |
| P10 | Stakeholder sign-off section | Ensures alignment before build |
| P11 | Timeline / milestones referenced | Connects requirements to delivery |
| P12 | No ambiguous terms (e.g. "fast", "easy", "soon") | Vague language causes misalignment |

---

## SRS (Software Requirements Specification)

| # | Requirement | Why it matters |
|---|---|---|
| S1 | Purpose and scope section present | Context for the entire document |
| S2 | Definitions / glossary included | Shared language across teams |
| S3 | System overview or architecture reference | Places requirements in technical context |
| S4 | Functional requirements numbered and uniquely identified | Enables traceability |
| S5 | Each requirement has a clear, testable acceptance criterion | Untestable requirements are unusable |
| S6 | Non-functional requirements covered (performance, security, reliability) | Often missed, always important |
| S7 | External interface requirements defined (APIs, hardware, users) | Integration risks flagged early |
| S8 | Data requirements and models described | Prevents data architecture surprises |
| S9 | Error handling and edge cases addressed | Happy path only = incomplete spec |
| S10 | Traceability to business requirements | Shows why each requirement exists |
| S11 | Version history and change log present | Critical for living documents |
| S12 | Constraints listed (tech stack, regulatory, budget) | Bounds the solution space |

---

## Test case / QA document

| # | Requirement | Why it matters |
|---|---|---|
| T1 | Test case ID present and unique | Enables tracking and referencing |
| T2 | Test objective clearly stated | Reviewer knows what is being validated |
| T3 | Preconditions listed | Test cannot run reliably without setup |
| T4 | Test steps are numbered and specific | Reproducibility requires exact steps |
| T5 | Expected result defined for each step | Without this, pass/fail is subjective |
| T6 | Actual result field present | Needed for execution recording |
| T7 | Pass/fail criteria unambiguous | Binary outcome, no interpretation needed |
| T8 | Test data specified | Prevents "it worked on my machine" |
| T9 | Edge cases and negative tests included | Happy path only = insufficient coverage |
| T10 | Requirement / user story traced | Shows what the test proves |
| T11 | Priority or severity assigned | Helps triage when time is limited |
| T12 | Environment and dependencies noted | Prevents environment-specific failures |

---

## API spec / design doc

| # | Requirement | Why it matters |
|---|---|---|
| A1 | Base URL and versioning strategy defined | Consumers need to know where to call |
| A2 | Authentication method specified | Security cannot be assumed |
| A3 | All endpoints listed with HTTP method | Completeness check |
| A4 | Request parameters documented (name, type, required/optional) | Prevents integration errors |
| A5 | Request body schema with examples | JSON/XML contracts must be explicit |
| A6 | Response schema documented for all status codes | 200 only is not enough |
| A7 | Error codes and messages listed | Consumers need to handle failures |
| A8 | Rate limiting and quotas documented | Operational reality, often forgotten |
| A9 | Pagination strategy described (if applicable) | Large datasets need a plan |
| A10 | Breaking vs non-breaking change policy stated | Protects existing integrations |
| A11 | Deprecation policy noted | Lifecycle management for consumers |
| A12 | Example request/response pairs included | Fastest way to understand an API |

---

## User story

| # | Requirement | Why it matters |
|---|---|---|
| U1 | Follows "As a [user], I want [goal], so that [reason]" format | Keeps focus on user value |
| U2 | User role is specific (not just "user") | Different roles have different needs |
| U3 | Goal is a single, atomic action | Large stories hide complexity |
| U4 | Business value / reason is stated | "So that" prevents gold-plating |
| U5 | Acceptance criteria listed (Given/When/Then preferred) | Testable definition of done |
| U6 | Story is independent of other stories | Dependency chains are a planning risk |
| U7 | Story is estimable (not too vague or too large) | Unestimable stories need splitting |
| U8 | Edge cases and error flows covered in AC | Happy path AC = incomplete story |
| U9 | UI/UX notes or mockup referenced (if applicable) | Reduces designer-developer gaps |
| U10 | Non-functional requirements noted if relevant | Performance and security don't appear by magic |
