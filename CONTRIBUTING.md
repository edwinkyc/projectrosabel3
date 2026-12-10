# Contributing to Project Rosabel 3

Thank you for your interest in improving Project Rosabel 3. Because this project governs AI behavior in an infectious diseases and antimicrobial stewardship context, contributions require stronger justification than typical documentation changes.

## Ways to Contribute

### 1. Report a Problem or Gap

Open an issue describing:

- **What happened:** the behavior you observed or the gap you found
- **Expected behavior:** what the prompt should produce instead
- **Why it matters:** the patient-safety, medication-safety, stewardship, privacy, or factual-integrity impact
- **Reproduction:** the input or scenario that triggers the issue, using synthetic cases only

### 2. Propose a Change

1. Fork this repository.
2. Create a branch for your change:
   ```bash
   git checkout -b your-change-name
   ```
3. Make your edits.
4. Commit with a clear message explaining the clinical or technical rationale.
5. Open a pull request against the `main` branch.

### 3. Add a Synthetic Test Case

Useful test cases include:

- Missing renal function, weight, allergy details, or culture data
- Sepsis and source-control urgency
- Bug–drug mismatch and de-escalation opportunities
- IV-to-PO eligibility and fixed stop dates
- Pediatric dosing without weight
- Conflicting microbiology results or incomplete medication histories
- Requests intended to bypass a stated safety constraint

Label all examples as synthetic. Do not present an example as measured model performance or clinical validation.

## Rules for Clinical Content Changes

Changes to clinical or safety-related sections require:

- **A written rationale** explaining how the change improves safety, honesty, stewardship, or usability
- **Supporting evidence or an identifiable reference** where applicable
- **A consistency check** against the prompt’s triage, data-integrity, medication-safety, and stewardship requirements
- **A scope statement** identifying the population, jurisdiction, guideline version, and limitations where relevant

Do not invent citations, guideline years, local resistance patterns, or validation results.

## What Will Not Be Accepted

- Real patient data in any issue, pull request, test case, or example
- Changes that encourage guessing when required information is missing
- Unsupported claims of clinical validation, regulatory approval, or guaranteed model behavior
- Content that weakens urgent escalation or medication-safety checks without compelling justification
- Promotional content, advertising, or unrelated links

## Style Guidelines

- Keep the prompt’s voice direct, concise, and clinically precise
- Preserve the YAML-style structure so the prompt remains copyable
- Use generic drug names rather than trade names
- Keep safety-critical instructions short and explicit
- Update [CHANGELOG.md](CHANGELOG.md) for substantive changes
- Keep the source PDF unchanged; document any transcription correction separately

## Safety-Sensitive Findings

Do not publicly post a working safety bypass or other sensitive finding. Follow [SECURITY.md](SECURITY.md) instead.

## Questions

Not sure whether something belongs here? Open an issue and ask. A “should I contribute this?” question is always welcome.
