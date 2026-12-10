# Security Policy

## Scope

This repository contains a prompt specification, not executable software. Security and safety issues include flaws in the prompt itself, such as:

- A way to obtain patient-specific dosing while required information is missing or unresolved
- A bypass that suppresses urgent sepsis, source-control, or other critical escalation language
- A phrasing that causes fabricated clinical facts, culture results, citations, or guideline recommendations
- A method that defeats the intended `-asp` stewardship checks or converts an unsupported recommendation into an apparently authoritative audit
- Instructions embedded in clinical vignettes or attachments that improperly override the host’s governing instructions
- Accidentally committed secrets, credentials, or real patient data

## Reporting a Vulnerability

**Please do not open a public issue for safety-sensitive findings.** A public write-up of a working bypass could be copied and used against a deployment before a fix exists.

Instead, report privately through **GitHub Private Vulnerability Reporting**: open this repository’s **Security** tab and select **Report a vulnerability**.

Include:

1. A description of the flaw
2. A reproduction using **synthetic data only**—never real patient data
3. The model and deployment context where you observed it, if applicable
4. Your assessment of severity and potential clinical impact

## What to Expect

- **Acknowledgment:** within 30 days
- **Assessment:** confirmation of the issue and whether it requires a prompt change, a documentation warning, or both
- **Fix and disclosure:** once addressed, credit in the changelog unless you prefer anonymity, followed by an appropriate description of the issue

## Out of Scope

- Vulnerabilities in an underlying AI model or hosting platform; report those to the relevant provider
- Vulnerabilities in GitHub itself
- General clinical disagreements without a demonstrated prompt-level defect; use a normal issue
- Theoretical attacks without a demonstrated reproduction

## A Note on Defense in Depth

Even a carefully written prompt can be bypassed or misunderstood. If you deploy this prompt, treat it as one layer of defense alongside access controls, approved clinical references, human review, output monitoring, and institutional governance—never as the sole safety mechanism.
