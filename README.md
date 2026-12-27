# Compliance Control Testing & Audit Workpaper

**Lauren Atkens | AI-assisted independent simulation | December 2026**

A documented test of adverse-action notice timing and reason evidence for a fictional lender. Demonstrates test design, sample evaluation, exception reporting, and proposed remediation and retest planning. All data is synthetic; no employer records or actual audit engagement are involved.

[Full case study](https://laurenly1.github.io/atkportfolio/work/control-testing/) · [Testing workpaper (PDF)](https://laurenly1.github.io/atkportfolio/control-testing.pdf) · [Synthetic results (CSV)](https://laurenly1.github.io/atkportfolio/synthetic-notice-testing.csv)

## Test design

| Field | Definition |
| --- | --- |
| Objective | Identify late notices and missing or mismatched decision-reason documentation consistently |
| Population represented | 12 fictional completed credit applications that were denied |
| Timing criterion | Notice within 30 calendar days of completed application in this illustrative direct-notice scenario |
| Documentation criterion | Specific documented reasons matching the decision, per the fictional internal standard |
| Procedure | Calculate elapsed calendar days, compare reason evidence, record pass or exception |
| Evidence | Constructed records from the linked synthetic dataset; no actual consumers or systems |

## Results

- 10 of 12 records passed both sample criteria (83.3%).
- 2 of 12 records had exceptions (16.7%): one timing defect and one reason-documentation gap.

| Sample ID | Days elapsed | Reason evidence | Exception |
| --- | ---: | --- | --- |
| SYN-N04 | 34 | Yes | Late notice |
| SYN-N09 | 15 | No | Reason documentation gap |

## Proposed issue tracking and retest

| Exception | Suggested next step | Retest evidence | Status |
| --- | --- | --- | --- |
| SYN-N04 | Investigate the cause of delay; evaluate deadline alerts and escalation | Newly sampled application and notice timestamps; alert configuration | Proposed — not implemented |
| SYN-N09 | Review reason-selection and documentation workflow; evaluate validation checklist | Decision evidence, matching reason documentation and validation records | Proposed — not implemented |

For both exceptions, the fictional control owner and Compliance/Legal would first evaluate potential consumer impact and appropriate action. Retest a new sample after any approved change; document criteria, test dates, evidence and results. No remediation or closure is asserted.

## Work products

- [Exception tracker](exception-tracker.csv) — two synthetic exceptions with proposed corrective actions and retest evidence.
- [Full synthetic test results (CSV)](https://laurenly1.github.io/atkportfolio/synthetic-notice-testing.csv) — canonical 12-record sample.
- [Testing workpaper (PDF)](https://laurenly1.github.io/atkportfolio/control-testing.pdf)

## References and limitations

- [CFPB Regulation B § 1002.9 — Notifications](https://www.consumerfinance.gov/rules-policy/regulations/1002/9/)
- [CFPB Compliance management review examination procedures](https://www.consumerfinance.gov/compliance/supervision-examinations/compliance-management-review-examination-procedures/)

Regulation B permits a compliant right-to-request process in certain circumstances; this sample uses an illustrative direct-reasons internal standard. The two testing criteria are not a comprehensive legal compliance checklist. The 12 fabricated records are nonrepresentative and cannot support a conclusion about a real lender, population or regulatory compliance.
