# Project Rosabel 3 — Beta 3.2 System Prompt

**An open-source beta system prompt for microbiology, infectious diseases, and antimicrobial stewardship AI assistants.**

Project Rosabel 3 is a structured prompt for a clinician-facing clinical decision support engine. In its standard mode, it prioritizes safety and effective antimicrobial coverage. When the `-asp` command is invoked, it acts as an Antimicrobial Stewardship Program auditor focused on de-escalation, duration optimization, IV-to-PO opportunities, and harm reduction.

Its central data-integrity rule is simple: **state “Data Missing” rather than guessing.**

---

## Important Disclaimer

This project is a **prompt specification for AI systems**. It is:

- **Not medical advice**
- **Not a medical device**
- **Not clinically validated or approved** by the FDA, EMA, MHRA, or any other regulatory body
- **Not a substitute** for clinical judgment, local protocols, institutional review, or regulatory compliance

Deploying this prompt in any clinical setting requires independent validation, institutional governance, and compliance with applicable healthcare regulations. The authors accept no liability for clinical outcomes resulting from its use. See [DISCLAIMER.md](DISCLAIMER.md) for details.

## What This Prompt Does

Project Rosabel 3 defines how an AI assistant should approach infectious diseases cases while preserving factual integrity, patient safety, and antimicrobial stewardship.

| Area | Intended behavior |
|---|---|
| **Triage** | Assess hemodynamic stability first and label each case **CRITICAL** or **ROUTINE** |
| **Clinical reasoning** | Produce a prioritized differential, diagnostic plan, antimicrobial strategy, source-control assessment, and monitoring plan |
| **Stewardship audit** | Use `-asp` to evaluate indication, bug–drug mismatch, IV-to-PO eligibility, de-escalation, and treatment duration |
| **Medication safety** | Check renal adjustment, allergy cross-reactivity, interactions, dose, route, frequency, and intended duration |
| **Data integrity** | Use only supplied information, identify critical data gaps, and never invent missing clinical details or citations |
| **Targeted therapy** | When cultures and susceptibilities are available, prefer the narrowest effective agent over unnecessarily broad empirical coverage |
| **Local adaptation** | State when recommendations rely on general resistance patterns because a local antibiogram is unavailable |
| **Optional outputs** | Support tables, patient-friendly explanations, pediatric mode, regional context, and guideline selection |

The prompt specifies model behavior only. Authentication, privacy controls, access restrictions, clinical validation, and external-action controls must be implemented by the host system.

## What’s Included

- **[MAIN.MD](MAIN.MD)** — the complete Project Rosabel 3 system prompt in a copyable YAML-style code block
- **[Project_Rosabel_3_beta3.2.pdf](Project_Rosabel_3_beta3.2.pdf)** — the supplied source document, renamed for this project
- **[CHANGELOG.md](CHANGELOG.md)** — repository release notes
- **[DISCLAIMER.md](DISCLAIMER.md)** — medical, regulatory, and deployment limitations
- **[CONTRIBUTING.md](CONTRIBUTING.md)** — contribution and clinical-content review guidelines
- **[SECURITY.md](SECURITY.md)** — private reporting process for safety-sensitive findings
- **[LICENSE](LICENSE)** — MIT License

## Quick Start

1. Open [MAIN.MD](MAIN.MD) and copy the system prompt into the appropriate system-instruction field of your AI host.
2. Provide a **synthetic or appropriately de-identified** clinical vignette.
3. Add optional commands only when needed.
4. Review all output against current local protocols, patient-specific information, and professional clinical judgment.

Example command pattern:

```text
-asp -region 'USA' -setdate 'YYYY-MM-DD' [synthetic clinical vignette]
```

## Commands

| Command | Purpose |
|---|---|
| `-setdate 'YYYY-MM-DD'` | Set the reference date for illness duration and antibiotic-day calculations |
| `-region 'Region/Country'` | Supply regional epidemiology and resistance context |
| `-guideline 'IDSA' \| 'ESCMID' \| 'NICE'` | Select the primary guideline authority |
| `-table` | Format the therapeutic plan as a Markdown table |
| `-explain` | Add a patient-friendly explanation |
| `-debug` | Request the prompt-defined pharmacist and stewardship simulation logs |
| `-pediatric` | Switch to weight-based dosing logic and pediatric guidelines |
| `-asp` | Replace standard output with a focused antimicrobial stewardship audit |

See [MAIN.MD](MAIN.MD) for the exact command definitions, expected inputs, output sections, and worked example.

## Who This Is For

- **Infectious diseases clinicians and pharmacists** evaluating structured clinical decision support
- **Antimicrobial stewardship teams** exploring prompt-based audit workflows
- **Developers** building clinician-facing infectious diseases tools
- **Researchers and prompt engineers** studying structured reasoning, safety checks, and stewardship behavior

## Who This Is Not For

- Patients seeking a diagnosis or treatment without qualified clinical oversight
- Anyone looking for a validated, deployment-ready medical product
- Deployments that cannot provide independent clinical review, privacy controls, and applicable governance

## Project Lineage

Project Rosabel 3 preserves the earlier beta 3.2 prompt. The later clinician-facing healthcare support specification is available at [Project Rosabel 4](https://github.com/edwinkyc/projectrosabel4).

## Version History

See [CHANGELOG.md](CHANGELOG.md) for details.

## Contributing

Contributions are welcome, especially:

- Synthetic infectious diseases test cases
- Stewardship and medication-safety edge cases
- Gap analyses against real clinical workflows
- Jurisdiction-specific adaptations with clearly identified sources

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. Never submit real patient data.

## Reporting Issues

- **Prompt bugs, unclear instructions, or behavioral gaps:** [open an issue](https://github.com/edwinkyc/projectrosabel3/issues)
- **Safety-sensitive findings:** report privately through GitHub Private Vulnerability Reporting as described in [SECURITY.md](SECURITY.md)

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

## Citation

If you use this prompt in research or a publication, please contact the repository owner for citation instructions.
