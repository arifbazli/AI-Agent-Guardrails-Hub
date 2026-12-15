# Research Agent — Policy Update Log

> Automated log maintained by the Research Agent. Each entry records a full 
> scan run: sources checked, gaps found, rules drafted, and PR actions taken.  
> Do **not** edit manually — append only via the Research Agent workflow.

---

## Run: 2026-06-18 — Trigger: initial_setup

### Sources scanned
- NVD: 0 items reviewed (initial setup — no prior run baseline)
- OWASP: 0 items reviewed (initial setup — no prior run baseline)
- CISA KEV: 0 items reviewed (initial setup — no prior run baseline)
- Harness release notes: 0 items reviewed (initial setup — no prior run baseline)

### Gaps found: 0
No scan performed on initial setup. Baseline established.

### Rules updated: 0
No changes required at initialisation.

### Current rule coverage baseline
| Policy File | Rules Covered | Rule IDs |
|---|---|---|
| `policies/opa/pipeline-guardrails.rego` | 9 | PG-001 – PG-009 |
| `policies/opa/code-security.rego` | 9 | CS-001 – CS-009 |
| `policies/opa/connector-compliance.rego` | 8 | CC-001 – CC-008 |
| `policies/opa/delegate-validation.rego` | 8 | DV-001 – DV-008 |
| `policies/pi/bash-security.rego` | 3 | PI-001 – PI-003 |
| `policies/pi/workflow-gates.rego` | 3 | PI-004, PI-005, PI-010 |
| `policies/pi/code-standards.rego` | 4 | PI-006 – PI-009 |

**Total rules in baseline: 44**

### Next scheduled run
Monday 02:00 UTC — full scan of all sources with 90-day lookback on first live run.

---

## Run: 2026-06-16 — Trigger: on_demand

### Sources scanned
- NVD: 38 items reviewed
- OWASP: manual monitoring (automated fetch not yet implemented)
- CISA KEV: 2 items reviewed
- Harness release notes: manual monitoring (automated fetch not yet implemented)

### Gaps found: 40
| Gap ID | Source | Severity | Assigned Rule | Status |
|---|---|---|---|---|
| GAP-001 | CVE-2026-46062 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-002 | CVE-2026-46072 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-003 | CVE-2026-46116 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-004 | CVE-2026-49325 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-005 | CVE-2026-5066 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-006 | CVE-2026-48208 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-007 | CVE-2026-53808 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-008 | CVE-2026-53811 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-009 | CVE-2026-53823 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-010 | CVE-2026-44590 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW |
| GAP-011 | CVE-2026-45131 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW |
| GAP-012 | CVE-2026-45132 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW |
| GAP-013 | CVE-2026-41249 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-014 | CVE-2026-48546 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-015 | CVE-2026-6406 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-016 | CVE-2026-5817 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-017 | CVE-2026-5843 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-018 | CVE-2026-45082 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-019 | CVE-2026-47672 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-020 | CVE-2026-27173 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-021 | CVE-2026-45760 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-022 | CVE-2026-40564 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-023 | CVE-2026-44247 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-024 | CVE-2026-41184 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-025 | CVE-2026-25244 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW |
| GAP-026 | CVE-2026-5241 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW |
| GAP-027 | CVE-2026-10733 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-028 | CVE-2026-11816 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-029 | CVE-2018-25323 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-030 | CVE-2026-25244 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW |
| GAP-031 | CVE-2026-34216 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-032 | CVE-2026-2651 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW |
| GAP-033 | CVE-2026-45247 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW |
| GAP-034 | CVE-2026-7860 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-035 | CVE-2026-42526 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-036 | CVE-2026-9129 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-037 | CVE-2026-46473 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-038 | CVE-2026-40610 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-039 | CVE-2026-20262 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-040 | CVE-2026-20245 | HIGH | TBD | NEEDS_MANUAL_REVIEW |

### Rules updated: 0
No automated rule drafting performed in this run — gaps flagged for manual review.

### No-action items: 0
0 threats fully covered by existing rules. No changes required.

---

## Run: 2026-06-12 — Trigger: initial_setup

### Sources scanned
- NVD: 0 items reviewed (initial setup — no prior run baseline)
- OWASP: 0 items reviewed (initial setup — no prior run baseline)
- CISA KEV: 0 items reviewed (initial setup — no prior run baseline)
- Harness release notes: 0 items reviewed (initial setup — no prior run baseline)

### Gaps found: 0
No scan performed on initial setup. Baseline established.

### Rules updated: 0
No changes required at initialisation.

### Current rule coverage baseline
| Policy File | Rules Covered | Rule IDs |
|---|---|---|
| `policies/opa/pipeline-guardrails.rego` | 9 | PG-001 – PG-009 |
| `policies/opa/code-security.rego` | 9 | CS-001 – CS-009 |
| `policies/opa/connector-compliance.rego` | 8 | CC-001 – CC-008 |
| `policies/opa/delegate-validation.rego` | 8 | DV-001 – DV-008 |
| `policies/pi/bash-security.rego` | 3 | PI-001 – PI-003 |
| `policies/pi/workflow-gates.rego` | 3 | PI-004, PI-005, PI-010 |
| `policies/pi/code-standards.rego` | 4 | PI-006 – PI-009 |

**Total rules in baseline: 44**

### Next scheduled run
Monday 02:00 UTC — full scan of all sources with 90-day lookback on first live run.

---

## Run: 2026-06-22 — Trigger: on_demand

### Sources scanned
- NVD: 33 items reviewed
- OWASP: manual monitoring (automated fetch not yet implemented)
- CISA KEV: 2 items reviewed
- Harness release notes: manual monitoring (automated fetch not yet implemented)

### Gaps found: 29
| Gap ID | Source | Severity | Assigned Rule | Status |
|---|---|---|---|---|
| GAP-001 | CVE-2026-46062 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-002 | CVE-2026-46072 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-003 | CVE-2026-46116 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-004 | CVE-2026-49325 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-005 | CVE-2026-48208 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-006 | CVE-2026-53808 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-007 | CVE-2026-53811 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-008 | CVE-2026-53823 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-009 | CVE-2026-53849 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-010 | CVE-2026-44590 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW |
| GAP-011 | CVE-2026-45131 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW |
| GAP-012 | CVE-2026-45132 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW |
| GAP-013 | CVE-2026-41249 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-014 | CVE-2026-48546 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-015 | CVE-2026-45082 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-016 | CVE-2026-47672 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-017 | CVE-2026-44985 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW |
| GAP-018 | CVE-2026-45298 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-019 | CVE-2026-44830 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-020 | CVE-2026-40564 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-021 | CVE-2026-44247 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-022 | CVE-2026-41184 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-023 | CVE-2026-41185 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-024 | CVE-2026-44477 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW |
| GAP-025 | CVE-2026-8606 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-026 | CVE-2026-42878 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-027 | CVE-2026-9618 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-028 | CVE-2026-32847 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-029 | CVE-2026-45582 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |

### Rules updated: 0
No automated rule drafting performed in this run — gaps flagged for manual review.

### No-action items: 6
6 threats fully covered by existing rules. No changes required.

---

## Run: 2026-06-22 — Trigger: scheduled

### Sources scanned
- NVD: 20 items reviewed
- OWASP: manual monitoring (automated fetch not yet implemented)
- CISA KEV: 2 items reviewed
- Harness release notes: manual monitoring (automated fetch not yet implemented)

### Gaps found: 0
| Gap ID | Source | Severity | Assigned Rule | Status |
|---|---|---|---|---|
_No gaps found in this run._

### Rules updated: 0
No automated rule drafting performed in this run — gaps flagged for manual review.

### No-action items: 22
22 threats fully covered by existing rules. No changes required.

---

## Run: 2026-07-20 — Trigger: scheduled

### Sources scanned
- NVD: 39 items reviewed
- OWASP: manual monitoring (automated fetch not yet implemented)
- CISA KEV: 3 items reviewed
- Harness release notes: manual monitoring (automated fetch not yet implemented)

### Gaps found: 22
| Gap ID | Source | Severity | Assigned Rule | Status |
|---|---|---|---|---|
| GAP-001 | CVE-2026-54325 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-002 | CVE-2026-54326 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-003 | CVE-2026-54327 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-004 | CVE-2026-54328 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-005 | CVE-2026-7838 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-006 | CVE-2026-62209 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-007 | CVE-2026-62219 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-008 | CVE-2026-45793 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-009 | CVE-2026-47751 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-010 | CVE-2026-15343 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-011 | CVE-2026-46420 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-012 | CVE-2026-56280 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-013 | CVE-2026-0934 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-014 | CVE-2026-8330 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-015 | CVE-2025-71348 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-016 | CVE-2025-71382 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-017 | CVE-2026-44017 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-018 | CVE-2026-54069 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-019 | CVE-2021-47986 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-020 | CVE-2023-4346 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-021 | CVE-2008-4128 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-022 | CVE-2026-20230 | HIGH | TBD | NEEDS_MANUAL_REVIEW |

### Rules updated: 0
No automated rule drafting performed in this run — gaps flagged for manual review.

### No-action items: 20
20 threats fully covered by existing rules. No changes required.

---
## Run: 2026-07-27 — Trigger: scheduled

### Sources scanned
- NVD: 38 items reviewed
- OWASP: manual monitoring (automated fetch not yet implemented)
- CISA KEV: 2 items reviewed
- Harness release notes: manual monitoring (automated fetch not yet implemented)

### Gaps found: 20
| Gap ID | Source | Severity | Assigned Rule | Status |
|---|---|---|---|---|
| GAP-001 | CVE-2026-7838 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-002 | CVE-2026-15036 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-003 | CVE-2026-63808 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW |
| GAP-004 | CVE-2026-63905 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-005 | CVE-2026-64102 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW |
| GAP-006 | CVE-2026-62209 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-007 | CVE-2026-62219 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-008 | CVE-2026-65604 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-009 | CVE-2026-45793 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-010 | CVE-2026-47751 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-011 | CVE-2026-15343 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-012 | CVE-2026-46420 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-013 | CVE-2026-46412 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW |
| GAP-014 | CVE-2026-13323 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-015 | CVE-2025-71342 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-016 | CVE-2026-61446 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-017 | CVE-2026-15008 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-018 | CVE-2026-63306 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-019 | CVE-2023-4346 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-020 | CVE-2008-4128 | HIGH | TBD | NEEDS_MANUAL_REVIEW |

### Rules updated: 0
No automated rule drafting performed in this run — gaps flagged for manual review.

### No-action items: 20
20 threats fully covered by existing rules. No changes required.

---
## Run: 2026-07-31 — Trigger: on_demand

### Sources scanned
- NVD: 18 items reviewed
- OWASP: manual monitoring (automated fetch not yet implemented)
- CISA KEV: 3 items reviewed
- Harness release notes: manual monitoring (automated fetch not yet implemented)

### Gaps found: 16
| Gap ID | Source | Severity | Assigned Rule | Status |
|---|---|---|---|---|
| GAP-001 | CVE-2026-7838 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-002 | CVE-2026-15036 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-003 | CVE-2026-63808 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW |
| GAP-004 | CVE-2026-63905 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-005 | CVE-2026-64102 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW |
| GAP-006 | CVE-2026-62209 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-007 | CVE-2026-62219 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-008 | CVE-2026-65604 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-009 | CVE-2026-13323 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-010 | CVE-2025-71342 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-011 | CVE-2026-61446 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-012 | CVE-2026-15008 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-013 | CVE-2026-63306 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-014 | CVE-2026-20316 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-015 | CVE-2023-4346 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-016 | CVE-2008-4128 | HIGH | TBD | NEEDS_MANUAL_REVIEW |

### Rules updated: 0
No automated rule drafting performed in this run — gaps flagged for manual review.

### No-action items: 5
5 threats fully covered by existing rules. No changes required.

---
## Run: 2026-07-31 — Trigger: on_demand

### Sources scanned
- NVD: 13 items reviewed
- OWASP: manual monitoring (automated fetch not yet implemented)
- CISA KEV: 3 items reviewed
- Harness release notes: manual monitoring (automated fetch not yet implemented)

### Gaps found: 11
| Gap ID | Source | Severity | Assigned Rule | Status |
|---|---|---|---|---|
| GAP-001 | CVE-2026-7838 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-002 | CVE-2026-15036 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-003 | CVE-2026-63808 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW |
| GAP-004 | CVE-2026-63905 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-005 | CVE-2026-64102 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW |
| GAP-006 | CVE-2026-62209 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-007 | CVE-2026-62219 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-008 | CVE-2026-65604 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-009 | CVE-2026-20316 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-010 | CVE-2023-4346 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-011 | CVE-2008-4128 | HIGH | TBD | NEEDS_MANUAL_REVIEW |

### Rules updated: 0
No automated rule drafting performed in this run — gaps flagged for manual review.

### No-action items: 5
5 threats fully covered by existing rules. No changes required.

---
## Run: 2026-08-03 — Trigger: scheduled

### Sources scanned
- NVD: 41 items reviewed
- OWASP: manual monitoring (automated fetch not yet implemented)
- CISA KEV: 3 items reviewed
- Harness release notes: manual monitoring (automated fetch not yet implemented)

### Gaps found: 24
| Gap ID | Source | Severity | Assigned Rule | Status |
|---|---|---|---|---|
| GAP-001 | CVE-2026-15036 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-002 | CVE-2026-63808 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW |
| GAP-003 | CVE-2026-63905 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-004 | CVE-2026-64102 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW |
| GAP-005 | CVE-2026-64650 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-006 | CVE-2026-62209 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-007 | CVE-2026-62219 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-008 | CVE-2026-65604 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-009 | CVE-2026-45793 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-010 | CVE-2026-47751 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-011 | CVE-2026-15343 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-012 | CVE-2026-46420 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-013 | CVE-2026-46412 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW |
| GAP-014 | CVE-2026-18220 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-015 | CVE-2026-12436 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-016 | CVE-2026-18245 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW |
| GAP-017 | CVE-2026-61446 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-018 | CVE-2026-15008 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-019 | CVE-2026-63306 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-020 | CVE-2026-63086 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-021 | CVE-2026-33731 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-022 | CVE-2026-20316 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-023 | CVE-2023-4346 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-024 | CVE-2008-4128 | HIGH | TBD | NEEDS_MANUAL_REVIEW |

### Rules updated: 0
No automated rule drafting performed in this run — gaps flagged for manual review.

### No-action items: 20
20 threats fully covered by existing rules. No changes required.

---
## Run: 2026-08-10 — Trigger: scheduled

### Sources scanned
- NVD: 44 items reviewed
- OWASP: manual monitoring (automated fetch not yet implemented)
- CISA KEV: 4 items reviewed
- Harness release notes: manual monitoring (automated fetch not yet implemented)

### Gaps found: 28
| Gap ID | Source | Severity | Assigned Rule | Status |
|---|---|---|---|---|
| GAP-001 | CVE-2026-63808 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW |
| GAP-002 | CVE-2026-63905 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-003 | CVE-2026-64102 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW |
| GAP-004 | CVE-2026-64650 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-005 | CVE-2026-64651 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-006 | CVE-2026-62209 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-007 | CVE-2026-62219 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-008 | CVE-2026-65604 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-009 | CVE-2026-64676 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-010 | CVE-2026-46409 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW |
| GAP-011 | CVE-2026-45793 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-012 | CVE-2026-47751 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-013 | CVE-2026-15343 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-014 | CVE-2026-46420 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-015 | CVE-2026-46412 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW |
| GAP-016 | CVE-2026-18220 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-017 | CVE-2026-12436 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-018 | CVE-2026-18245 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW |
| GAP-019 | CVE-2026-64655 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-020 | CVE-2026-61446 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-021 | CVE-2026-15008 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-022 | CVE-2026-63306 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-023 | CVE-2026-63086 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-024 | CVE-2026-33731 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-025 | CVE-2026-63077 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-026 | CVE-2026-20316 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-027 | CVE-2023-4346 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-028 | CVE-2008-4128 | HIGH | TBD | NEEDS_MANUAL_REVIEW |

### Rules updated: 0
No automated rule drafting performed in this run — gaps flagged for manual review.

### No-action items: 20
20 threats fully covered by existing rules. No changes required.

---
## Run: 2026-08-17 — Trigger: scheduled

### Sources scanned
- NVD: 43 items reviewed
- OWASP: manual monitoring (automated fetch not yet implemented)
- CISA KEV: 4 items reviewed
- Harness release notes: manual monitoring (automated fetch not yet implemented)

### Gaps found: 27
| Gap ID | Source | Severity | Assigned Rule | Status |
|---|---|---|---|---|
| GAP-001 | CVE-2026-63808 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW |
| GAP-002 | CVE-2026-63905 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-003 | CVE-2026-64102 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW |
| GAP-004 | CVE-2026-64650 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-005 | CVE-2026-64651 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-006 | CVE-2026-65604 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-007 | CVE-2026-64676 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-008 | CVE-2026-46409 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW |
| GAP-009 | CVE-2026-46412 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW |
| GAP-010 | CVE-2024-58354 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW |
| GAP-011 | CVE-2026-67308 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-012 | CVE-2026-48168 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW |
| GAP-013 | CVE-2026-64652 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-014 | CVE-2026-18220 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-015 | CVE-2026-12436 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-016 | CVE-2026-18245 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW |
| GAP-017 | CVE-2026-64655 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-018 | CVE-2026-19548 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-019 | CVE-2026-44359 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW |
| GAP-020 | CVE-2026-28220 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-021 | CVE-2026-63729 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-022 | CVE-2026-16266 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-023 | CVE-2026-47009 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-024 | CVE-2026-20349 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-025 | CVE-2026-68820 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-026 | CVE-2026-63077 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-027 | CVE-2026-20316 | HIGH | TBD | NEEDS_MANUAL_REVIEW |

### Rules updated: 0
No automated rule drafting performed in this run — gaps flagged for manual review.

### No-action items: 20
20 threats fully covered by existing rules. No changes required.

---
## Run: 2026-08-24 — Trigger: scheduled

### Sources scanned
- NVD: 41 items reviewed
- OWASP: manual monitoring (automated fetch not yet implemented)
- CISA KEV: 4 items reviewed
- Harness release notes: manual monitoring (automated fetch not yet implemented)

### Gaps found: 25
| Gap ID | Source | Severity | Assigned Rule | Status |
|---|---|---|---|---|
| GAP-001 | CVE-2026-64456 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-002 | CVE-2026-18830 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-003 | CVE-2026-72193 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-004 | CVE-2026-64676 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-005 | CVE-2026-46409 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW |
| GAP-006 | CVE-2026-50192 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-007 | CVE-2026-67308 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-008 | CVE-2026-48168 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW |
| GAP-009 | CVE-2026-64652 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-010 | CVE-2026-11325 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-011 | CVE-2026-63187 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-012 | CVE-2026-18220 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-013 | CVE-2026-12436 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-014 | CVE-2026-18245 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW |
| GAP-015 | CVE-2026-64655 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-016 | CVE-2026-19548 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-017 | CVE-2026-64655 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-018 | CVE-2026-50237 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-019 | CVE-2026-57858 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-020 | CVE-2026-19548 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-021 | CVE-2026-48702 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-022 | CVE-2026-20349 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-023 | CVE-2026-68820 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-024 | CVE-2026-63077 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-025 | CVE-2026-20316 | HIGH | TBD | NEEDS_MANUAL_REVIEW |

### Rules updated: 0
No automated rule drafting performed in this run — gaps flagged for manual review.

### No-action items: 20
20 threats fully covered by existing rules. No changes required.

---
## Run: 2026-08-31 — Trigger: scheduled

### Sources scanned
- NVD: 41 items reviewed
- OWASP: manual monitoring (automated fetch not yet implemented)
- CISA KEV: 4 items reviewed
- Harness release notes: manual monitoring (automated fetch not yet implemented)

### Gaps found: 25
| Gap ID | Source | Severity | Assigned Rule | Status |
|---|---|---|---|---|
| GAP-001 | CVE-2026-18830 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-002 | CVE-2026-72193 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-003 | CVE-2026-64676 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-004 | CVE-2026-46409 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW |
| GAP-005 | CVE-2026-50192 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-006 | CVE-2026-46370 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-007 | CVE-2026-48168 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW |
| GAP-008 | CVE-2026-64652 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-009 | CVE-2026-11325 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-010 | CVE-2026-63187 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-011 | CVE-2026-55378 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-012 | CVE-2026-64655 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-013 | CVE-2026-19548 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-014 | CVE-2026-15423 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-015 | CVE-2026-71493 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-016 | CVE-2026-71494 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-017 | CVE-2026-64655 | LOW | TBD | NEEDS_MANUAL_REVIEW |
| GAP-018 | CVE-2026-50237 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-019 | CVE-2026-57858 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-020 | CVE-2026-19548 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW |
| GAP-021 | CVE-2026-48702 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-022 | CVE-2026-8452 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-023 | CVE-2026-20349 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-024 | CVE-2026-68820 | HIGH | TBD | NEEDS_MANUAL_REVIEW |
| GAP-025 | CVE-2026-63077 | HIGH | TBD | NEEDS_MANUAL_REVIEW |

### Rules updated: 0
No automated rule drafting performed in this run — gaps flagged for manual review.

### No-action items: 20
20 threats fully covered by existing rules. No changes required.

---

## Run: 2026-09-14 — Trigger: on_demand

### Sources scanned
- NVD: 41 items reviewed
- OWASP: manual monitoring (automated fetch not yet implemented)
- CISA KEV: 4 items reviewed
- Harness release notes: manual monitoring (automated fetch not yet implemented)

### Gaps found (new this run): 14
| Gap ID | Source | Severity | Assigned Rule | Status | Description |
|---|---|---|---|---|---|
| GAP-001 | CVE-2026-82856 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW | @hulumi/policies versions before 1.3.2 fail to properly validate set-qualified AWS IAM condition operators in GitHub OIDC trust policies. Attackers can use ForAnyValue:StringLike operators to hide wil |
| GAP-002 | CVE-2026-53507 | LOW | TBD | NEEDS_MANUAL_REVIEW | oasdiff-action is a GitHub Action that detects breaking changes in OpenAPI specs and post a review on every pull request. Before version 0.0.51, the oasdiff actions resolved external $refs in the Open |
| GAP-003 | CVE-2026-88884 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Renovate is a dependency update automation tool. In versions before 44.3.1 (and Mend Renovate CE/EE images before 15.4.0, mend-renovate-ce Helm chart before 15.4.0, mend-renovate-enterprise-edition He |
| GAP-004 | CVE-2026-45099 | LOW | TBD | NEEDS_MANUAL_REVIEW | Terragrunt is a flexible orchestration tool that allows Infrastructure as Code written in OpenTofu or Terraform to scale. Prior to 1.0.4, Terragrunt trusts paths decoded from a downloaded module's .te |
| GAP-005 | CVE-2026-55588 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | ORAS (OCI Registry As Storage) is a CLI and library for managing artifacts in OCI registries. In ORAS CLI versions up to and including 1.3.2, the recursive referrer traversal does not track visited de |
| GAP-006 | CVE-2026-86597 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Insertion of sensitive information into log files in the Snowflake Python, Go, JDBC, Node.js, PHP PDO, and ODBC drivers allowed authentication tokens, query-result encryption keys, pre-signed cloud-st |
| GAP-007 | CVE-2026-40506 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | OpenEMR before 8.2.0 contains a path traversal vulnerability in the standard_tables_manage.php interface where the db GET parameter is passed without validation to temp_dir_cleanup(), which joins the |
| GAP-008 | CVE-2026-70691 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Vulnerability in the Oracle Agile Engineering Data Management product of Oracle Supply Chain (component: Engineering Communication Interface).   The supported version that is affected is 6.2.1. Diffic |
| GAP-009 | CVE-2026-70693 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Vulnerability in the Oracle Agile Engineering Data Management product of Oracle Supply Chain (component: Engineering Communication Interface).   The supported version that is affected is 6.2.1. Diffic |
| GAP-010 | CVE-2026-70697 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Vulnerability in the Oracle Agile Engineering Data Management product of Oracle Supply Chain (component: Engineering Communication Interface).   The supported version that is affected is 6.2.1. Diffic |
| GAP-011 | CVE-2026-70698 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Vulnerability in the Oracle Agile Engineering Data Management product of Oracle Supply Chain (component: Install).   The supported version that is affected is 6.2.1. Easily exploitable vulnerability a |
| GAP-012 | CVE-2026-85706 | HIGH | TBD | NEEDS_MANUAL_REVIEW | GitLab Community Edition and Enterprise Edition contains a path traversal vulnerability that allows an unauthenticated user to read arbitrary files due to an improper path confinement and missing auth |
| GAP-013 | CVE-2026-19490 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Citrix NetScaler ADC and NetScaler Gateway contain an authentication-bypass vulnerability involving an alternate path or channel. When the NetScaler appliance is configured as an AAA virtual server or |
| GAP-014 | CVE-2026-20079 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Cisco Secure Firewall Management Center (FMC) Software and Cisco Security Cloud Control (SCC) Firewall Management contain an authentication Bypass using an alternate path or channel vulnerability that |


### Recurring unresolved gaps (first reported in an earlier run): 7
| Gap ID | Source | Severity | Assigned Rule | Status | Description |
|---|---|---|---|---|---|
| REC-001 | CVE-2026-50192 | LOW | TBD | NEEDS_MANUAL_REVIEW | Kerberos Agent is an open source video (surveillance) management agent. Prior to version 3.6.26, the Kerberos Hub upload path sends the agent's Hub credentials in the custom `X-Kerberos-Hub-PrivateKey |
| REC-002 | CVE-2026-46370 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Fleet is an open-source device management platform built on osquery. In versions up to and including 4.84.1, the labels host-listing endpoint (GET /api/v1/fleet/labels/{id}/hosts) allowed an authentic |
| REC-003 | CVE-2026-63187 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Logto is the modern, open-source auth infrastructure for SaaS and AI apps. From 1.40.1 until 1.41.0, Logto's .github/workflows/commitlint.yml directly interpolated github.event.pull_request.title into |
| REC-004 | CVE-2026-55378 | LOW | TBD | NEEDS_MANUAL_REVIEW | JS Recon is a JavaScript enumeration and SAST tool. From 1.2.1-beta.1 until 1.3.1-beta.2, the PR Branch Checker workflow in .github/workflows/pr_checker.yml places github.head_ref and github.event.pul |
| REC-005 | CVE-2026-71493 | LOW | TBD | NEEDS_MANUAL_REVIEW | Infracost provides cloud cost intelligence for engineers, AI coding agents, and CI/CD. Prior to 0.10.45, the readFile, pathExists, isDir, and matchPaths template functions in internal/config/template/ |
| REC-006 | CVE-2026-71494 | LOW | TBD | NEEDS_MANUAL_REVIEW | Infracost provides cloud cost intelligence for engineers, AI coding agents, and CI/CD. Prior to 0.10.45, internal/hcl/remote_variables_loader.go and related Terraform Cloud, remote-plan, and Terragrun |
| REC-007 | CVE-2026-8452 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Citrix NetScaler ADC and NetScaler Gateway contain an improper restriction of operations within the bounds of a memory buffer vulnerability which could lead to denial of service. |

### Rules updated: 0
No automated rule drafting performed in this run — gaps flagged for manual review.

### No-action items: 24
24 threats fully covered by existing rules. No changes required.

---

## Run: 2026-09-14 — Trigger: scheduled

### Sources scanned
- NVD: 40 items reviewed
- OWASP: manual monitoring (automated fetch not yet implemented)
- CISA KEV: 4 items reviewed
- Harness release notes: manual monitoring (automated fetch not yet implemented)

### Gaps found (new this run): 0
| Gap ID | Source | Severity | Assigned Rule | Status | Description |
|---|---|---|---|---|---|
_No new gaps found in this run._


### Recurring unresolved gaps (first reported in an earlier run): 21
| Gap ID | Source | Severity | Assigned Rule | Status | Description |
|---|---|---|---|---|---|
| REC-001 | CVE-2026-50192 | LOW | TBD | NEEDS_MANUAL_REVIEW | Kerberos Agent is an open source video (surveillance) management agent. Prior to version 3.6.26, the Kerberos Hub upload path sends the agent's Hub credentials in the custom `X-Kerberos-Hub-PrivateKey |
| REC-002 | CVE-2026-46370 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Fleet is an open-source device management platform built on osquery. In versions up to and including 4.84.1, the labels host-listing endpoint (GET /api/v1/fleet/labels/{id}/hosts) allowed an authentic |
| REC-003 | CVE-2026-63187 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Logto is the modern, open-source auth infrastructure for SaaS and AI apps. From 1.40.1 until 1.41.0, Logto's .github/workflows/commitlint.yml directly interpolated github.event.pull_request.title into |
| REC-004 | CVE-2026-55378 | LOW | TBD | NEEDS_MANUAL_REVIEW | JS Recon is a JavaScript enumeration and SAST tool. From 1.2.1-beta.1 until 1.3.1-beta.2, the PR Branch Checker workflow in .github/workflows/pr_checker.yml places github.head_ref and github.event.pul |
| REC-005 | CVE-2026-82856 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW | @hulumi/policies versions before 1.3.2 fail to properly validate set-qualified AWS IAM condition operators in GitHub OIDC trust policies. Attackers can use ForAnyValue:StringLike operators to hide wil |
| REC-006 | CVE-2026-53507 | LOW | TBD | NEEDS_MANUAL_REVIEW | oasdiff-action is a GitHub Action that detects breaking changes in OpenAPI specs and post a review on every pull request. Before version 0.0.51, the oasdiff actions resolved external $refs in the Open |
| REC-007 | CVE-2026-88884 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Renovate is a dependency update automation tool. In versions before 44.3.1 (and Mend Renovate CE/EE images before 15.4.0, mend-renovate-ce Helm chart before 15.4.0, mend-renovate-enterprise-edition He |
| REC-008 | CVE-2026-71493 | LOW | TBD | NEEDS_MANUAL_REVIEW | Infracost provides cloud cost intelligence for engineers, AI coding agents, and CI/CD. Prior to 0.10.45, the readFile, pathExists, isDir, and matchPaths template functions in internal/config/template/ |
| REC-009 | CVE-2026-71494 | LOW | TBD | NEEDS_MANUAL_REVIEW | Infracost provides cloud cost intelligence for engineers, AI coding agents, and CI/CD. Prior to 0.10.45, internal/hcl/remote_variables_loader.go and related Terraform Cloud, remote-plan, and Terragrun |
| REC-010 | CVE-2026-45099 | LOW | TBD | NEEDS_MANUAL_REVIEW | Terragrunt is a flexible orchestration tool that allows Infrastructure as Code written in OpenTofu or Terraform to scale. Prior to 1.0.4, Terragrunt trusts paths decoded from a downloaded module's .te |
| REC-011 | CVE-2026-55588 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | ORAS (OCI Registry As Storage) is a CLI and library for managing artifacts in OCI registries. In ORAS CLI versions up to and including 1.3.2, the recursive referrer traversal does not track visited de |
| REC-012 | CVE-2026-86597 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Insertion of sensitive information into log files in the Snowflake Python, Go, JDBC, Node.js, PHP PDO, and ODBC drivers allowed authentication tokens, query-result encryption keys, pre-signed cloud-st |
| REC-013 | CVE-2026-40506 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | OpenEMR before 8.2.0 contains a path traversal vulnerability in the standard_tables_manage.php interface where the db GET parameter is passed without validation to temp_dir_cleanup(), which joins the |
| REC-014 | CVE-2026-70691 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Vulnerability in the Oracle Agile Engineering Data Management product of Oracle Supply Chain (component: Engineering Communication Interface).   The supported version that is affected is 6.2.1. Diffic |
| REC-015 | CVE-2026-70693 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Vulnerability in the Oracle Agile Engineering Data Management product of Oracle Supply Chain (component: Engineering Communication Interface).   The supported version that is affected is 6.2.1. Diffic |
| REC-016 | CVE-2026-70697 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Vulnerability in the Oracle Agile Engineering Data Management product of Oracle Supply Chain (component: Engineering Communication Interface).   The supported version that is affected is 6.2.1. Diffic |
| REC-017 | CVE-2026-70698 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Vulnerability in the Oracle Agile Engineering Data Management product of Oracle Supply Chain (component: Install).   The supported version that is affected is 6.2.1. Easily exploitable vulnerability a |
| REC-018 | CVE-2026-85706 | HIGH | TBD | NEEDS_MANUAL_REVIEW | GitLab Community Edition and Enterprise Edition contains a path traversal vulnerability that allows an unauthenticated user to read arbitrary files due to an improper path confinement and missing auth |
| REC-019 | CVE-2026-19490 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Citrix NetScaler ADC and NetScaler Gateway contain an authentication-bypass vulnerability involving an alternate path or channel. When the NetScaler appliance is configured as an AAA virtual server or |
| REC-020 | CVE-2026-20079 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Cisco Secure Firewall Management Center (FMC) Software and Cisco Security Cloud Control (SCC) Firewall Management contain an authentication Bypass using an alternate path or channel vulnerability that |
| REC-021 | CVE-2026-8452 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Citrix NetScaler ADC and NetScaler Gateway contain an improper restriction of operations within the bounds of a memory buffer vulnerability which could lead to denial of service. |

### Rules updated: 0
No automated rule drafting performed in this run — gaps flagged for manual review.

### No-action items: 23
23 threats fully covered by existing rules. No changes required.

---

## Run: 2026-09-21 — Trigger: scheduled

### Sources scanned
- NVD: 43 items reviewed
- OWASP: manual monitoring (automated fetch not yet implemented)
- CISA KEV: 6 items reviewed
- Harness release notes: manual monitoring (automated fetch not yet implemented)

### Gaps found (new this run): 13
| Gap ID | Source | Severity | Assigned Rule | Status | Description |
|---|---|---|---|---|---|
| GAP-001 | CVE-2026-82438 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Description  Three separate mechanisms allowed a web page on an unrelated origin to read responses that Storm's HTTP components served to an authenticated user.  The Logviewer reflected the request's |
| GAP-002 | CVE-2026-86043 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Skipper is an HTTP router and reverse proxy for service composition. Prior to version 0.27.37, the opaAuthorizeRequestWithBody filter can authorize an oversized request after Skipper truncates the bod |
| GAP-003 | CVE-2026-58502 | LOW | TBD | NEEDS_MANUAL_REVIEW | githubtoplanguages generates a user's top GitHub languages as an SVG. The .github/workflows/discord-issue.yml workflow runs when an issue is opened or closed and interpolates github.event.issue.title |
| GAP-004 | CVE-2026-55846 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Allure 2 is the version 2.x branch of Allure Report, a multi-language test reporting tool. Prior to 2.39.0, the HTTP server started by allure serve and allure open uses URI.getPath() in Commands.setUp |
| GAP-005 | CVE-2026-54167 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Pipelines-as-Code is a CI/CD system that lets users define Tekton pipelines in source code repositories. Prior to 0.37.8, 0.39.6, 0.42.1, and 0.48.0, the GitHub App provider accepts X-GitHub-Enterpris |
| GAP-006 | CVE-2026-54168 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Pipelines-as-Code is a CI/CD system that lets users define Tekton pipelines in source code repositories. Prior to 0.37.8, 0.39.6, 0.42.1, and 0.48.0, a GitHub App installation token created during web |
| GAP-007 | CVE-2026-21753 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | HCL Hive is affected by weak software supply chain governance, which could lead to the inclusion of vulnerable, unmaintained, or malicious third-party dependencies within the application environment. |
| GAP-008 | CVE-2026-82021 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Hermes Agent 0.18.2 prior to 0.19.0 contains a supply chain vulnerability in its bundled MCP catalog that allows a remote attacker to execute arbitrary code by compromising a third-party upstream repo |
| GAP-009 | CVE-2026-82290 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Chainlit through 2.12.0 fails to validate ownership of feedback records in PUT and DELETE endpoints. Authenticated attackers can delete or modify other users' feedback by supplying arbitrary feedback |
| GAP-010 | CVE-2026-55273 | HIGH | TBD | NEEDS_MANUAL_REVIEW | In AppendCommentLine of AnnotationProcessor.cpp, there is a possible supply chain risk due to improper input validation. This could lead to local escalation of privilege with no additional execution p |
| GAP-011 | CVE-2026-86775 | HIGH | TBD | NEEDS_MANUAL_REVIEW | knowns (npm package) versions <= 0.29.1 contain a path traversal vulnerability in the Document API. The HTTP handler in internal/server/routes/docs.go normalizes the user-supplied document path with c |
| GAP-012 | CVE-2026-76460 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Cisco Identity Services Engine (ISE) and Cisco ISE Passive Identity Connector (ISE-PIC) contain an incorrect use of privileged APIs vulnerability that could allow an unauthenticated, remote attacker t |
| GAP-013 | CVE-2026-76461 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Cisco AsyncOS software for Cisco Secure Email Gateway (SEG) contains a SQL injection vulnerability that could allow an unauthenticated, remote attacker to execute arbitrary commands with root privileg |


### Recurring unresolved gaps (first reported in an earlier run): 11
| Gap ID | Source | Severity | Assigned Rule | Status | Description |
|---|---|---|---|---|---|
| REC-001 | CVE-2026-46370 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Fleet is an open-source device management platform built on osquery. In versions up to and including 4.84.1, the labels host-listing endpoint (GET /api/v1/fleet/labels/{id}/hosts) allowed an authentic |
| REC-002 | CVE-2026-55378 | LOW | TBD | NEEDS_MANUAL_REVIEW | JS Recon is a JavaScript enumeration and SAST tool. From 1.2.1-beta.1 until 1.3.1-beta.2, the PR Branch Checker workflow in .github/workflows/pr_checker.yml places github.head_ref and github.event.pul |
| REC-003 | CVE-2026-82856 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW | @hulumi/policies versions before 1.3.2 fail to properly validate set-qualified AWS IAM condition operators in GitHub OIDC trust policies. Attackers can use ForAnyValue:StringLike operators to hide wil |
| REC-004 | CVE-2026-53507 | LOW | TBD | NEEDS_MANUAL_REVIEW | oasdiff-action is a GitHub Action that detects breaking changes in OpenAPI specs and post a review on every pull request. Before version 0.0.51, the oasdiff actions resolved external $refs in the Open |
| REC-005 | CVE-2026-88884 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Renovate is a dependency update automation tool. In versions before 44.3.1 (and Mend Renovate CE/EE images before 15.4.0, mend-renovate-ce Helm chart before 15.4.0, mend-renovate-enterprise-edition He |
| REC-006 | CVE-2026-55588 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | ORAS (OCI Registry As Storage) is a CLI and library for managing artifacts in OCI registries. In ORAS CLI versions up to and including 1.3.2, the recursive referrer traversal does not track visited de |
| REC-007 | CVE-2026-86597 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Insertion of sensitive information into log files in the Snowflake Python, Go, JDBC, Node.js, PHP PDO, and ODBC drivers allowed authentication tokens, query-result encryption keys, pre-signed cloud-st |
| REC-008 | CVE-2026-85706 | HIGH | TBD | NEEDS_MANUAL_REVIEW | GitLab Community Edition and Enterprise Edition contains a path traversal vulnerability that allows an unauthenticated user to read arbitrary files due to an improper path confinement and missing auth |
| REC-009 | CVE-2026-19490 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Citrix NetScaler ADC and NetScaler Gateway contain an authentication-bypass vulnerability involving an alternate path or channel. When the NetScaler appliance is configured as an AAA virtual server or |
| REC-010 | CVE-2026-20079 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Cisco Secure Firewall Management Center (FMC) Software and Cisco Security Cloud Control (SCC) Firewall Management contain an authentication Bypass using an alternate path or channel vulnerability that |
| REC-011 | CVE-2026-8452 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Citrix NetScaler ADC and NetScaler Gateway contain an improper restriction of operations within the bounds of a memory buffer vulnerability which could lead to denial of service. |

### Rules updated: 0
No automated rule drafting performed in this run — gaps flagged for manual review.

### No-action items: 25
25 threats fully covered by existing rules. No changes required.

---

## Run: 2026-09-28 — Trigger: scheduled

### Sources scanned
- NVD: 45 items reviewed
- OWASP: manual monitoring (automated fetch not yet implemented)
- CISA KEV: 7 items reviewed
- Harness release notes: manual monitoring (automated fetch not yet implemented)

### Gaps found (new this run): 10
| Gap ID | Source | Severity | Assigned Rule | Status | Description |
|---|---|---|---|---|---|
| GAP-001 | CVE-2026-100537 | LOW | TBD | NEEDS_MANUAL_REVIEW | OpenClaw (npm package 'openclaw') before 2026.8.1 fails to apply the originating requester's effective tool policy during Active Memory automatic recall. In deployments that use Active Memory together |
| GAP-002 | CVE-2026-100538 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | OpenClaw (npm package 'openclaw') before 2026.8.1 does not apply the originating sender's global or per-agent toolsBySender policy when handling outbound attachments. A sender that has been explicitly |
| GAP-003 | CVE-2026-100544 | HIGH | TBD | NEEDS_MANUAL_REVIEW | openclaw's @openclaw/voice-call package before 2026.8.1 launches the configured agent for classic inbound voice calls without propagating the caller's identity or non-owner status. As a result, owner- |
| GAP-004 | CVE-2026-54752 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW | NetBox Device Type Library is a collection of community-sourced device type definitions for import into NetBox. The validation test harness can deserialize pull-request-controlled tracked pickle cache |
| GAP-005 | CVE-2026-61549 | LOW | TBD | NEEDS_MANUAL_REVIEW | Woodpecker is a CI/CD engine. From 1.0.0 until 3.16.0, pipeline/backend/kubernetes/backend_options.go defines backend_options.kubernetes.serviceAccountName, and the Kubernetes backend in pipeline/back |
| GAP-006 | CVE-2026-83260 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW | Vulnerability in the Oracle Agile PLM product of Oracle Supply Chain (component: Event Java PX).   The supported version that is affected is 9.3.6. Easily exploitable vulnerability allows high privile |
| GAP-007 | CVE-2026-83261 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW | Vulnerability in the Oracle Product Lifecycle Analytics product of Oracle Supply Chain (component: Core).   The supported version that is affected is 3.6.1. Easily exploitable vulnerability allows una |
| GAP-008 | CVE-2026-83262 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Vulnerability in the Oracle Product Lifecycle Analytics product of Oracle Supply Chain (component: Installation Issues).   The supported version that is affected is 3.6.1. Difficult to exploit vulnera |
| GAP-009 | CVE-2026-88772 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Citrix NetScaler ADC and NetScaler Gateway contain an improper restriction of operations within the bounds of a memory buffer vulnerability that could allow for remote code execution or denial of serv |
| GAP-010 | CVE-2026-88771 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Citrix NetScaler ADC and NetScaler Gateway contain an improper input validation vulnerability that could allow an unauthenticated attacker to execute arbitrary commands. |


### Recurring unresolved gaps (first reported in an earlier run): 17
| Gap ID | Source | Severity | Assigned Rule | Status | Description |
|---|---|---|---|---|---|
| REC-001 | CVE-2026-82438 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Description  Three separate mechanisms allowed a web page on an unrelated origin to read responses that Storm's HTTP components served to an authenticated user.  The Logviewer reflected the request's |
| REC-002 | CVE-2026-86043 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Skipper is an HTTP router and reverse proxy for service composition. Prior to version 0.27.37, the opaAuthorizeRequestWithBody filter can authorize an oversized request after Skipper truncates the bod |
| REC-003 | CVE-2026-82856 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW | @hulumi/policies versions before 1.3.2 fail to properly validate set-qualified AWS IAM condition operators in GitHub OIDC trust policies. Attackers can use ForAnyValue:StringLike operators to hide wil |
| REC-004 | CVE-2026-53507 | LOW | TBD | NEEDS_MANUAL_REVIEW | oasdiff-action is a GitHub Action that detects breaking changes in OpenAPI specs and post a review on every pull request. Before version 0.0.51, the oasdiff actions resolved external $refs in the Open |
| REC-005 | CVE-2026-88884 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Renovate is a dependency update automation tool. In versions before 44.3.1 (and Mend Renovate CE/EE images before 15.4.0, mend-renovate-ce Helm chart before 15.4.0, mend-renovate-enterprise-edition He |
| REC-006 | CVE-2026-58502 | LOW | TBD | NEEDS_MANUAL_REVIEW | githubtoplanguages generates a user's top GitHub languages as an SVG. The .github/workflows/discord-issue.yml workflow runs when an issue is opened or closed and interpolates github.event.issue.title |
| REC-007 | CVE-2026-86597 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Insertion of sensitive information into log files in the Snowflake Python, Go, JDBC, Node.js, PHP PDO, and ODBC drivers allowed authentication tokens, query-result encryption keys, pre-signed cloud-st |
| REC-008 | CVE-2026-55846 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Allure 2 is the version 2.x branch of Allure Report, a multi-language test reporting tool. Prior to 2.39.0, the HTTP server started by allure serve and allure open uses URI.getPath() in Commands.setUp |
| REC-009 | CVE-2026-54167 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Pipelines-as-Code is a CI/CD system that lets users define Tekton pipelines in source code repositories. Prior to 0.37.8, 0.39.6, 0.42.1, and 0.48.0, the GitHub App provider accepts X-GitHub-Enterpris |
| REC-010 | CVE-2026-54168 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Pipelines-as-Code is a CI/CD system that lets users define Tekton pipelines in source code repositories. Prior to 0.37.8, 0.39.6, 0.42.1, and 0.48.0, a GitHub App installation token created during web |
| REC-011 | CVE-2026-55273 | HIGH | TBD | NEEDS_MANUAL_REVIEW | In AppendCommentLine of AnnotationProcessor.cpp, there is a possible supply chain risk due to improper input validation. This could lead to local escalation of privilege with no additional execution p |
| REC-012 | CVE-2026-86775 | HIGH | TBD | NEEDS_MANUAL_REVIEW | knowns (npm package) versions <= 0.29.1 contain a path traversal vulnerability in the Document API. The HTTP handler in internal/server/routes/docs.go normalizes the user-supplied document path with c |
| REC-013 | CVE-2026-76460 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Cisco Identity Services Engine (ISE) and Cisco ISE Passive Identity Connector (ISE-PIC) contain an incorrect use of privileged APIs vulnerability that could allow an unauthenticated, remote attacker t |
| REC-014 | CVE-2026-76461 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Cisco AsyncOS software for Cisco Secure Email Gateway (SEG) contains a SQL injection vulnerability that could allow an unauthenticated, remote attacker to execute arbitrary commands with root privileg |
| REC-015 | CVE-2026-85706 | HIGH | TBD | NEEDS_MANUAL_REVIEW | GitLab Community Edition and Enterprise Edition contains a path traversal vulnerability that allows an unauthenticated user to read arbitrary files due to an improper path confinement and missing auth |
| REC-016 | CVE-2026-19490 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Citrix NetScaler ADC and NetScaler Gateway contain an authentication-bypass vulnerability involving an alternate path or channel. When the NetScaler appliance is configured as an AAA virtual server or |
| REC-017 | CVE-2026-20079 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Cisco Secure Firewall Management Center (FMC) Software and Cisco Security Cloud Control (SCC) Firewall Management contain an authentication Bypass using an alternate path or channel vulnerability that |

### Rules updated: 0
No automated rule drafting performed in this run — gaps flagged for manual review.

### No-action items: 24
24 threats fully covered by existing rules. No changes required.

---

## Run: 2026-10-05 — Trigger: scheduled

### Sources scanned
- NVD: 45 items reviewed
- OWASP: manual monitoring (automated fetch not yet implemented)
- CISA KEV: 9 items reviewed
- Harness release notes: manual monitoring (automated fetch not yet implemented)

### Gaps found (new this run): 4
| Gap ID | Source | Severity | Assigned Rule | Status | Description |
|---|---|---|---|---|---|
| GAP-001 | CVE-2026-54916 | HIGH | TBD | NEEDS_MANUAL_REVIEW | NetBox Device Type Library is a collection of community-sourced device type definitions for import into NetBox. The absence of tests/init.py and the lack of --import-mode=importlib cause pytest prepen |
| GAP-002 | CVE-2026-63373 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | draw.io is a configurable diagramming and whiteboarding application. Prior to version 30.2.7, the OAuth callback handler in src/main/java/com/mxgraph/online/AbsAuth.java skips comparison of stateToken |
| GAP-003 | CVE-2026-88779 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Citrix NetScaler ADC (formerly Citrix ADC) and Citrix NetScaler Gateway (formerly Citrix Gateway) contain an improper restriction of operations within the bounds of a memory buffer vulnerability that |
| GAP-004 | CVE-2026-76504 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Cisco Catalyst SD-WAN Manager contains a hex encoding vulnerability that could allow an unauthenticated, remote attacker to access an affected system with privileges of the admin user due to improper |


### Recurring unresolved gaps (first reported in an earlier run): 24
| Gap ID | Source | Severity | Assigned Rule | Status | Description |
|---|---|---|---|---|---|
| REC-001 | CVE-2026-82438 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Description  Three separate mechanisms allowed a web page on an unrelated origin to read responses that Storm's HTTP components served to an authenticated user.  The Logviewer reflected the request's |
| REC-002 | CVE-2026-86043 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Skipper is an HTTP router and reverse proxy for service composition. Prior to version 0.27.37, the opaAuthorizeRequestWithBody filter can authorize an oversized request after Skipper truncates the bod |
| REC-003 | CVE-2026-100537 | LOW | TBD | NEEDS_MANUAL_REVIEW | OpenClaw (npm package 'openclaw') before 2026.8.1 fails to apply the originating requester's effective tool policy during Active Memory automatic recall. In deployments that use Active Memory together |
| REC-004 | CVE-2026-100538 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | OpenClaw (npm package 'openclaw') before 2026.8.1 does not apply the originating sender's global or per-agent toolsBySender policy when handling outbound attachments. A sender that has been explicitly |
| REC-005 | CVE-2026-100544 | HIGH | TBD | NEEDS_MANUAL_REVIEW | openclaw's @openclaw/voice-call package before 2026.8.1 launches the configured agent for classic inbound voice calls without propagating the caller's identity or non-owner status. As a result, owner- |
| REC-006 | CVE-2026-88884 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Renovate is a dependency update automation tool. In versions before 44.3.1 (and Mend Renovate CE/EE images before 15.4.0, mend-renovate-ce Helm chart before 15.4.0, mend-renovate-enterprise-edition He |
| REC-007 | CVE-2026-58502 | LOW | TBD | NEEDS_MANUAL_REVIEW | githubtoplanguages generates a user's top GitHub languages as an SVG. The .github/workflows/discord-issue.yml workflow runs when an issue is opened or closed and interpolates github.event.issue.title |
| REC-008 | CVE-2026-86597 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Insertion of sensitive information into log files in the Snowflake Python, Go, JDBC, Node.js, PHP PDO, and ODBC drivers allowed authentication tokens, query-result encryption keys, pre-signed cloud-st |
| REC-009 | CVE-2026-55846 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Allure 2 is the version 2.x branch of Allure Report, a multi-language test reporting tool. Prior to 2.39.0, the HTTP server started by allure serve and allure open uses URI.getPath() in Commands.setUp |
| REC-010 | CVE-2026-54167 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Pipelines-as-Code is a CI/CD system that lets users define Tekton pipelines in source code repositories. Prior to 0.37.8, 0.39.6, 0.42.1, and 0.48.0, the GitHub App provider accepts X-GitHub-Enterpris |
| REC-011 | CVE-2026-54168 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Pipelines-as-Code is a CI/CD system that lets users define Tekton pipelines in source code repositories. Prior to 0.37.8, 0.39.6, 0.42.1, and 0.48.0, a GitHub App installation token created during web |
| REC-012 | CVE-2026-61549 | LOW | TBD | NEEDS_MANUAL_REVIEW | Woodpecker is a CI/CD engine. From 1.0.0 until 3.16.0, pipeline/backend/kubernetes/backend_options.go defines backend_options.kubernetes.serviceAccountName, and the Kubernetes backend in pipeline/back |
| REC-013 | CVE-2026-55273 | HIGH | TBD | NEEDS_MANUAL_REVIEW | In AppendCommentLine of AnnotationProcessor.cpp, there is a possible supply chain risk due to improper input validation. This could lead to local escalation of privilege with no additional execution p |
| REC-014 | CVE-2026-86775 | HIGH | TBD | NEEDS_MANUAL_REVIEW | knowns (npm package) versions <= 0.29.1 contain a path traversal vulnerability in the Document API. The HTTP handler in internal/server/routes/docs.go normalizes the user-supplied document path with c |
| REC-015 | CVE-2026-83260 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW | Vulnerability in the Oracle Agile PLM product of Oracle Supply Chain (component: Event Java PX).   The supported version that is affected is 9.3.6. Easily exploitable vulnerability allows high privile |
| REC-016 | CVE-2026-83261 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW | Vulnerability in the Oracle Product Lifecycle Analytics product of Oracle Supply Chain (component: Core).   The supported version that is affected is 3.6.1. Easily exploitable vulnerability allows una |
| REC-017 | CVE-2026-83262 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Vulnerability in the Oracle Product Lifecycle Analytics product of Oracle Supply Chain (component: Installation Issues).   The supported version that is affected is 3.6.1. Difficult to exploit vulnera |
| REC-018 | CVE-2026-88772 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Citrix NetScaler ADC and NetScaler Gateway contain an improper restriction of operations within the bounds of a memory buffer vulnerability that could allow for remote code execution or denial of serv |
| REC-019 | CVE-2026-88771 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Citrix NetScaler ADC and NetScaler Gateway contain an improper input validation vulnerability that could allow an unauthenticated attacker to execute arbitrary commands. |
| REC-020 | CVE-2026-76460 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Cisco Identity Services Engine (ISE) and Cisco ISE Passive Identity Connector (ISE-PIC) contain an incorrect use of privileged APIs vulnerability that could allow an unauthenticated, remote attacker t |
| REC-021 | CVE-2026-76461 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Cisco AsyncOS software for Cisco Secure Email Gateway (SEG) contains a SQL injection vulnerability that could allow an unauthenticated, remote attacker to execute arbitrary commands with root privileg |
| REC-022 | CVE-2026-85706 | HIGH | TBD | NEEDS_MANUAL_REVIEW | GitLab Community Edition and Enterprise Edition contains a path traversal vulnerability that allows an unauthenticated user to read arbitrary files due to an improper path confinement and missing auth |
| REC-023 | CVE-2026-19490 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Citrix NetScaler ADC and NetScaler Gateway contain an authentication-bypass vulnerability involving an alternate path or channel. When the NetScaler appliance is configured as an AAA virtual server or |
| REC-024 | CVE-2026-20079 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Cisco Secure Firewall Management Center (FMC) Software and Cisco Security Cloud Control (SCC) Firewall Management contain an authentication Bypass using an alternate path or channel vulnerability that |

### Rules updated: 0
No automated rule drafting performed in this run — gaps flagged for manual review.

### No-action items: 21
21 threats fully covered by existing rules. No changes required.

---

## Run: 2026-10-12 — Trigger: scheduled

### Sources scanned
- NVD: 45 items reviewed
- OWASP: manual monitoring (automated fetch not yet implemented)
- CISA KEV: 6 items reviewed
- Harness release notes: manual monitoring (automated fetch not yet implemented)

### Gaps found (new this run): 4
| Gap ID | Source | Severity | Assigned Rule | Status | Description |
|---|---|---|---|---|---|
| GAP-001 | CVE-2026-77912 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | A stored cross-site scripting (XSS) vulnerability was identified in GitHub Enterprise Server that allowed an authenticated attacker to inject arbitrary HTML attributes into rendered Markdown because t |
| GAP-002 | CVE-2026-55701 | LOW | TBD | NEEDS_MANUAL_REVIEW | The OpenTelemetry Collector Contrib repository contains components for the OpenTelemetry Collector. Prior to 0.151.0, the githubreceiver validates the receiver/githubreceiver/config.go RequiredHeaders |
| GAP-003 | CVE-2026-83263 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Vulnerability in the Oracle Product Lifecycle Analytics product of Oracle Supply Chain (component: Installation Issues).   The supported version that is affected is 3.6.1. Difficult to exploit vulnera |
| GAP-004 | CVE-2026-83264 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Vulnerability in the Oracle Product Lifecycle Analytics product of Oracle Supply Chain (component: Installation Issues).   The supported version that is affected is 3.6.1. Easily exploitable vulnerabi |


### Recurring unresolved gaps (first reported in an earlier run): 20
| Gap ID | Source | Severity | Assigned Rule | Status | Description |
|---|---|---|---|---|---|
| REC-001 | CVE-2026-82438 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Description  Three separate mechanisms allowed a web page on an unrelated origin to read responses that Storm's HTTP components served to an authenticated user.  The Logviewer reflected the request's |
| REC-002 | CVE-2026-100537 | LOW | TBD | NEEDS_MANUAL_REVIEW | OpenClaw (npm package 'openclaw') before 2026.8.1 fails to apply the originating requester's effective tool policy during Active Memory automatic recall. In deployments that use Active Memory together |
| REC-003 | CVE-2026-100538 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | OpenClaw (npm package 'openclaw') before 2026.8.1 does not apply the originating sender's global or per-agent toolsBySender policy when handling outbound attachments. A sender that has been explicitly |
| REC-004 | CVE-2026-100544 | HIGH | TBD | NEEDS_MANUAL_REVIEW | openclaw's @openclaw/voice-call package before 2026.8.1 launches the configured agent for classic inbound voice calls without propagating the caller's identity or non-owner status. As a result, owner- |
| REC-005 | CVE-2026-58502 | LOW | TBD | NEEDS_MANUAL_REVIEW | githubtoplanguages generates a user's top GitHub languages as an SVG. The .github/workflows/discord-issue.yml workflow runs when an issue is opened or closed and interpolates github.event.issue.title |
| REC-006 | CVE-2026-54916 | HIGH | TBD | NEEDS_MANUAL_REVIEW | NetBox Device Type Library is a collection of community-sourced device type definitions for import into NetBox. The absence of tests/init.py and the lack of --import-mode=importlib cause pytest prepen |
| REC-007 | CVE-2026-63373 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | draw.io is a configurable diagramming and whiteboarding application. Prior to version 30.2.7, the OAuth callback handler in src/main/java/com/mxgraph/online/AbsAuth.java skips comparison of stateToken |
| REC-008 | CVE-2026-55846 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Allure 2 is the version 2.x branch of Allure Report, a multi-language test reporting tool. Prior to 2.39.0, the HTTP server started by allure serve and allure open uses URI.getPath() in Commands.setUp |
| REC-009 | CVE-2026-54167 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Pipelines-as-Code is a CI/CD system that lets users define Tekton pipelines in source code repositories. Prior to 0.37.8, 0.39.6, 0.42.1, and 0.48.0, the GitHub App provider accepts X-GitHub-Enterpris |
| REC-010 | CVE-2026-54168 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Pipelines-as-Code is a CI/CD system that lets users define Tekton pipelines in source code repositories. Prior to 0.37.8, 0.39.6, 0.42.1, and 0.48.0, a GitHub App installation token created during web |
| REC-011 | CVE-2026-61549 | LOW | TBD | NEEDS_MANUAL_REVIEW | Woodpecker is a CI/CD engine. From 1.0.0 until 3.16.0, pipeline/backend/kubernetes/backend_options.go defines backend_options.kubernetes.serviceAccountName, and the Kubernetes backend in pipeline/back |
| REC-012 | CVE-2026-83260 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW | Vulnerability in the Oracle Agile PLM product of Oracle Supply Chain (component: Event Java PX).   The supported version that is affected is 9.3.6. Easily exploitable vulnerability allows high privile |
| REC-013 | CVE-2026-83261 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW | Vulnerability in the Oracle Product Lifecycle Analytics product of Oracle Supply Chain (component: Core).   The supported version that is affected is 3.6.1. Easily exploitable vulnerability allows una |
| REC-014 | CVE-2026-83262 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Vulnerability in the Oracle Product Lifecycle Analytics product of Oracle Supply Chain (component: Installation Issues).   The supported version that is affected is 3.6.1. Difficult to exploit vulnera |
| REC-015 | CVE-2026-88779 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Citrix NetScaler ADC (formerly Citrix ADC) and Citrix NetScaler Gateway (formerly Citrix Gateway) contain an improper restriction of operations within the bounds of a memory buffer vulnerability that |
| REC-016 | CVE-2026-76504 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Cisco Catalyst SD-WAN Manager contains a hex encoding vulnerability that could allow an unauthenticated, remote attacker to access an affected system with privileges of the admin user due to improper |
| REC-017 | CVE-2026-88772 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Citrix NetScaler ADC and NetScaler Gateway contain an improper restriction of operations within the bounds of a memory buffer vulnerability that could allow for remote code execution or denial of serv |
| REC-018 | CVE-2026-88771 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Citrix NetScaler ADC and NetScaler Gateway contain an improper input validation vulnerability that could allow an unauthenticated attacker to execute arbitrary commands. |
| REC-019 | CVE-2026-76460 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Cisco Identity Services Engine (ISE) and Cisco ISE Passive Identity Connector (ISE-PIC) contain an incorrect use of privileged APIs vulnerability that could allow an unauthenticated, remote attacker t |
| REC-020 | CVE-2026-76461 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Cisco AsyncOS software for Cisco Secure Email Gateway (SEG) contains a SQL injection vulnerability that could allow an unauthenticated, remote attacker to execute arbitrary commands with root privileg |

### Rules updated: 0
No automated rule drafting performed in this run — gaps flagged for manual review.

### No-action items: 24
24 threats fully covered by existing rules. No changes required.

---

## Run: 2026-10-19 — Trigger: scheduled

### Sources scanned
- NVD: 44 items reviewed
- OWASP: manual monitoring (automated fetch not yet implemented)
- CISA KEV: 5 items reviewed
- Harness release notes: manual monitoring (automated fetch not yet implemented)

### Gaps found (new this run): 15
| Gap ID | Source | Severity | Assigned Rule | Status | Description |
|---|---|---|---|---|---|
| GAP-001 | CVE-2026-100545 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | OpenClaw (npm package `openclaw`) before 2026.8.1 incorrectly enforces sender tool policies during session-memory filename generation. In affected versions, filename generation created an embedded hel |
| GAP-002 | CVE-2026-100561 | HIGH | TBD | NEEDS_MANUAL_REVIEW | OpenClaw (npm package 'openclaw') versions >= 2026.3.22 and < 2026.8.1 contain an approval-bypass flaw in the exec approval policy: the policy could trust a command-running wrapper without inspecting |
| GAP-003 | CVE-2026-54160 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Network UPS Tools is a collection of programs which provide a common interface for monitoring and administering UPS, PDU and SCD hardware. Prior to commits 658b24e and 1aa31d1, the GitHub Actions scri |
| GAP-004 | CVE-2026-105767 | LOW | TBD | NEEDS_MANUAL_REVIEW | Improper Neutralization of Special Elements used in an OS Command in the integrate-platform-docs composite GitHub Action of Chainguard Academy (edu) from commit 7375a80caabcc31c33ec90f29687ed78c13d16f |
| GAP-005 | CVE-2026-89078 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW | GitLab has remediated an issue in GitLab CE/EE affecting all versions from 19.2 before 19.2.7, 19.3 before 19.3.3, and 19.4 before 19.4.1 that under certain conditions could have allowed an authentica |
| GAP-006 | CVE-2026-92470 | HIGH | TBD | NEEDS_MANUAL_REVIEW | GitLab has remediated an issue in GitLab EE affecting all versions from 18.7 before 19.2.7, 19.3 before 19.3.3, and 19.4 before 19.4.1 that under certain conditions could have allowed an authenticated |
| GAP-007 | CVE-2026-93577 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW | GitLab has remediated an issue in GitLab CE/EE affecting all versions from 19.2 before 19.2.7, 19.3 before 19.3.3, and 19.4 before 19.4.1 that under certain conditions could have allowed an authentica |
| GAP-008 | CVE-2026-4523 | LOW | TBD | NEEDS_MANUAL_REVIEW | GitLab has remediated an issue in GitLab CE/EE affecting all versions from 15.11 before 19.2.7, 19.3 before 19.3.3, and 19.4 before 19.4.1 that under certain conditions could have allowed an unauthent |
| GAP-009 | CVE-2026-14814 | HIGH | TBD | NEEDS_MANUAL_REVIEW | GitLab has remediated an issue in GitLab CE/EE affecting all versions before 19.2.8, 19.3 before 19.3.5, and 19.4 before 19.4.2 that, under certain conditions, could have allowed a user to poison cach |
| GAP-010 | CVE-2026-55897 | HIGH | TBD | NEEDS_MANUAL_REVIEW | luci-app-advanced-reboot is a LuCI (web interface) application for OpenWrt that provides a  way to reboot your router into an alternative firmware partition or perform  reboot operations directly from |
| GAP-011 | CVE-2026-43642 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Softaculous Virtualizor before 3.2.9 (Patch 9) and 3.0.0 contains a PHP object injection vulnerability in the billing module handler that allows unauthenticated remote attackers to supply arbitrary se |
| GAP-012 | CVE-2026-101894 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW | The decompress package for Node.js extracts archives. Prior to 10.2.2 and 11.1.4, the default decompress(input, output) API relies on lexical containment checks that do not account for the kernel foll |
| GAP-013 | CVE-2026-12544 | HIGH | TBD | NEEDS_MANUAL_REVIEW | A flaw was found in Foreman. The foreman-rake initialization logic in /usr/share/foreman/config/settings.rb contains a vulnerable code pattern where configuration data is processed through two distinc |
| GAP-014 | CVE-2026-63570 | LOW | TBD | NEEDS_MANUAL_REVIEW | Loop with unreachable exit condition in Pkcs12Store.GetCertificateChain in Legion of the Bouncy Castle Inc. bc-csharp before 2.7.0 allows an attacker who can supply a crafted PKCS#12 file to an applic |
| GAP-015 | CVE-2026-76519 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Cisco Secure Email Gateway contains a relative path traversal vulnerability that could allow an unauthenticated, remote attacker to write arbitrary files on the underlying operating system. |


### Recurring unresolved gaps (first reported in an earlier run): 9
| Gap ID | Source | Severity | Assigned Rule | Status | Description |
|---|---|---|---|---|---|
| REC-001 | CVE-2026-100537 | LOW | TBD | NEEDS_MANUAL_REVIEW | OpenClaw (npm package 'openclaw') before 2026.8.1 fails to apply the originating requester's effective tool policy during Active Memory automatic recall. In deployments that use Active Memory together |
| REC-002 | CVE-2026-100538 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | OpenClaw (npm package 'openclaw') before 2026.8.1 does not apply the originating sender's global or per-agent toolsBySender policy when handling outbound attachments. A sender that has been explicitly |
| REC-003 | CVE-2026-100544 | HIGH | TBD | NEEDS_MANUAL_REVIEW | openclaw's @openclaw/voice-call package before 2026.8.1 launches the configured agent for classic inbound voice calls without propagating the caller's identity or non-owner status. As a result, owner- |
| REC-004 | CVE-2026-63373 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | draw.io is a configurable diagramming and whiteboarding application. Prior to version 30.2.7, the OAuth callback handler in src/main/java/com/mxgraph/online/AbsAuth.java skips comparison of stateToken |
| REC-005 | CVE-2026-77912 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | A stored cross-site scripting (XSS) vulnerability was identified in GitHub Enterprise Server that allowed an authenticated attacker to inject arbitrary HTML attributes into rendered Markdown because t |
| REC-006 | CVE-2026-88779 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Citrix NetScaler ADC (formerly Citrix ADC) and Citrix NetScaler Gateway (formerly Citrix Gateway) contain an improper restriction of operations within the bounds of a memory buffer vulnerability that |
| REC-007 | CVE-2026-76504 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Cisco Catalyst SD-WAN Manager contains a hex encoding vulnerability that could allow an unauthenticated, remote attacker to access an affected system with privileges of the admin user due to improper |
| REC-008 | CVE-2026-88772 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Citrix NetScaler ADC and NetScaler Gateway contain an improper restriction of operations within the bounds of a memory buffer vulnerability that could allow for remote code execution or denial of serv |
| REC-009 | CVE-2026-88771 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Citrix NetScaler ADC and NetScaler Gateway contain an improper input validation vulnerability that could allow an unauthenticated attacker to execute arbitrary commands. |

### Rules updated: 0
No automated rule drafting performed in this run — gaps flagged for manual review.

### No-action items: 24
24 threats fully covered by existing rules. No changes required.

---

## Run: 2026-10-26 — Trigger: scheduled

### Sources scanned
- NVD: 40 items reviewed
- OWASP: manual monitoring (automated fetch not yet implemented)
- CISA KEV: 5 items reviewed
- Harness release notes: manual monitoring (automated fetch not yet implemented)

### Gaps found (new this run): 8
| Gap ID | Source | Severity | Assigned Rule | Status | Description |
|---|---|---|---|---|---|
| GAP-001 | CVE-2026-101880 | HIGH | TBD | NEEDS_MANUAL_REVIEW | OpenClaw Windows Node before 2026.7.1 contains an incorrect authorization vulnerability in the system.run exec-approval policy where ExecShellWrapperParser fails to split commands on pipe operators or |
| GAP-002 | CVE-2026-54532 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | CloudPirates Open Source Helm Charts is a collection of Helm charts. Prior to commit 271d415, pull_request_target workflow is vulnerable to cache poisoning and OIDC token theft. A pull_request_target |
| GAP-003 | CVE-2026-53942 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW | Conda Organization Infrastructure is a centralized location for infrastructure codes. Prior to commit 9c0f238, a GitHub Actions Pwn Request vulnerability appears to remain present in conda/conda. The |
| GAP-004 | CVE-2026-16301 | HIGH | TBD | NEEDS_MANUAL_REVIEW | GitLab has remediated an issue in GitLab CE/EE affecting all versions from 18.7 before 19.2.8, 19.3 before 19.3.5, and 19.4 before 19.4.2 that, under certain conditions, could have allowed an authenti |
| GAP-005 | CVE-2026-81839 | HIGH | TBD | NEEDS_MANUAL_REVIEW | GitLab has remediated an issue in GitLab EE affecting all versions from 18.1 before 19.2.8, 19.3 before 19.3.5, and 19.4 before 19.4.2 that, under certain conditions, could have allowed an authenticat |
| GAP-006 | CVE-2026-97229 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW | GitLab has remediated an issue in GitLab CE/EE affecting all versions from 19.2 before 19.2.8, 19.3 before 19.3.5, and 19.4 before 19.4.2 that, under certain conditions, could have allowed an unauthen |
| GAP-007 | CVE-2026-104464 | HIGH | TBD | NEEDS_MANUAL_REVIEW | YesWiki before 4.6.7 contains a server-side request forgery vulnerability that allows unauthenticated attackers to make server-side GET requests by supplying an unvalidated actor URL to the Bazar abon |
| GAP-008 | CVE-2026-103036 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | oRPC is a tool that helps build APIs that are end-to-end type-safe and adhere to OpenAPI standards. Prior to 1.14.9, the @orpc/json-schema SmartCoercionPlugin uses JsonSchemaCoercer to collect object |


### Recurring unresolved gaps (first reported in an earlier run): 12
| Gap ID | Source | Severity | Assigned Rule | Status | Description |
|---|---|---|---|---|---|
| REC-001 | CVE-2026-54160 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Network UPS Tools is a collection of programs which provide a common interface for monitoring and administering UPS, PDU and SCD hardware. Prior to commits 658b24e and 1aa31d1, the GitHub Actions scri |
| REC-002 | CVE-2026-105767 | LOW | TBD | NEEDS_MANUAL_REVIEW | Improper Neutralization of Special Elements used in an OS Command in the integrate-platform-docs composite GitHub Action of Chainguard Academy (edu) from commit 7375a80caabcc31c33ec90f29687ed78c13d16f |
| REC-003 | CVE-2026-4523 | LOW | TBD | NEEDS_MANUAL_REVIEW | GitLab has remediated an issue in GitLab CE/EE affecting all versions from 15.11 before 19.2.7, 19.3 before 19.3.3, and 19.4 before 19.4.1 that under certain conditions could have allowed an unauthent |
| REC-004 | CVE-2026-14814 | HIGH | TBD | NEEDS_MANUAL_REVIEW | GitLab has remediated an issue in GitLab CE/EE affecting all versions before 19.2.8, 19.3 before 19.3.5, and 19.4 before 19.4.2 that, under certain conditions, could have allowed a user to poison cach |
| REC-005 | CVE-2026-101894 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW | The decompress package for Node.js extracts archives. Prior to 10.2.2 and 11.1.4, the default decompress(input, output) API relies on lexical containment checks that do not account for the kernel foll |
| REC-006 | CVE-2026-12544 | HIGH | TBD | NEEDS_MANUAL_REVIEW | A flaw was found in Foreman. The foreman-rake initialization logic in /usr/share/foreman/config/settings.rb contains a vulnerable code pattern where configuration data is processed through two distinc |
| REC-007 | CVE-2026-63570 | LOW | TBD | NEEDS_MANUAL_REVIEW | Loop with unreachable exit condition in Pkcs12Store.GetCertificateChain in Legion of the Bouncy Castle Inc. bc-csharp before 2.7.0 allows an attacker who can supply a crafted PKCS#12 file to an applic |
| REC-008 | CVE-2026-76519 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Cisco Secure Email Gateway contains a relative path traversal vulnerability that could allow an unauthenticated, remote attacker to write arbitrary files on the underlying operating system. |
| REC-009 | CVE-2026-88779 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Citrix NetScaler ADC (formerly Citrix ADC) and Citrix NetScaler Gateway (formerly Citrix Gateway) contain an improper restriction of operations within the bounds of a memory buffer vulnerability that |
| REC-010 | CVE-2026-76504 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Cisco Catalyst SD-WAN Manager contains a hex encoding vulnerability that could allow an unauthenticated, remote attacker to access an affected system with privileges of the admin user due to improper |
| REC-011 | CVE-2026-88772 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Citrix NetScaler ADC and NetScaler Gateway contain an improper restriction of operations within the bounds of a memory buffer vulnerability that could allow for remote code execution or denial of serv |
| REC-012 | CVE-2026-88771 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Citrix NetScaler ADC and NetScaler Gateway contain an improper input validation vulnerability that could allow an unauthenticated attacker to execute arbitrary commands. |

### Rules updated: 0
No automated rule drafting performed in this run — gaps flagged for manual review.

### No-action items: 21
21 threats fully covered by existing rules. No changes required.

---

## Run: 2026-11-02 — Trigger: scheduled

### Sources scanned
- NVD: 40 items reviewed
- OWASP: manual monitoring (automated fetch not yet implemented)
- CISA KEV: 4 items reviewed
- Harness release notes: manual monitoring (automated fetch not yet implemented)

### Gaps found (new this run): 9
| Gap ID | Source | Severity | Assigned Rule | Status | Description |
|---|---|---|---|---|---|
| GAP-001 | CVE-2026-118762 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW | Monkeytype is a minimalistic and customizable typing test. Prior to 26.43.0, the .github/workflows/fix-formatting.yml workflow runs on pull_request_target with repository write permissions, checks out |
| GAP-002 | CVE-2026-119290 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Zuke is a code-first, strongly typed build automation system for Deno. Prior to 1.51.0, @zuke/core writes rendered reportSummary(...) notes to GITHUB_STEP_SUMMARY through writeJobSummary without apply |
| GAP-003 | CVE-2026-9268 | LOW | TBD | NEEDS_MANUAL_REVIEW | GitLab has remediated an issue in GitLab EE affecting all versions from 13.6 before 19.2.8, 19.3 before 19.3.5, and 19.4 before 19.4.2 that, under certain conditions, could have allowed an authenticat |
| GAP-004 | CVE-2026-85745 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | MariaDB server is a community developed fork of MySQL server. From 10.6.1 until 10.6.28, 10.11.19, 11.4.13, 11.8.9, 12.3.3, and 13.0.2, ST_Area reads beyond the allocated buffer when processing invali |
| GAP-005 | CVE-2026-112058 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | VideoLAN libdvdnav through 7.0.0 contains an out-of-bounds read vulnerability in set_PTT that allows attackers to crash applications by supplying an invalid JumpTT title number checked only by an asse |
| GAP-006 | CVE-2026-112895 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Pillow is a Python imaging library. From 5.1.0 until 13.0.0, Pillow can exhaust resources while parsing an existing PDF during an append operation. PdfParser follows page-tree child references without |
| GAP-007 | CVE-2026-101469 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Vulnerability in the Oracle Product Lifecycle Analytics product of Oracle Supply Chain (component: Installation Issues).   The supported version that is affected is 3.6.1. Difficult to exploit vulnera |
| GAP-008 | CVE-2026-101470 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Vulnerability in the Oracle Product Lifecycle Analytics product of Oracle Supply Chain (component: Installation Issues).   The supported version that is affected is 3.6.1. Easily exploitable vulnerabi |
| GAP-009 | CVE-2026-76418 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Cisco Secure Firewall ASA Software and Cisco Secure FTD Software contains an unchecked return value to NULL pointer dereference vulnerability that could allow an unauthenticated, remote attacker to ca |


### Recurring unresolved gaps (first reported in an earlier run): 9
| Gap ID | Source | Severity | Assigned Rule | Status | Description |
|---|---|---|---|---|---|
| REC-001 | CVE-2026-105767 | LOW | TBD | NEEDS_MANUAL_REVIEW | Improper Neutralization of Special Elements used in an OS Command in the integrate-platform-docs composite GitHub Action of Chainguard Academy (edu) from commit 7375a80caabcc31c33ec90f29687ed78c13d16f |
| REC-002 | CVE-2026-54532 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | CloudPirates Open Source Helm Charts is a collection of Helm charts. Prior to commit 271d415, pull_request_target workflow is vulnerable to cache poisoning and OIDC token theft. A pull_request_target |
| REC-003 | CVE-2026-53942 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW | Conda Organization Infrastructure is a centralized location for infrastructure codes. Prior to commit 9c0f238, a GitHub Actions Pwn Request vulnerability appears to remain present in conda/conda. The |
| REC-004 | CVE-2026-14814 | HIGH | TBD | NEEDS_MANUAL_REVIEW | GitLab has remediated an issue in GitLab CE/EE affecting all versions before 19.2.8, 19.3 before 19.3.5, and 19.4 before 19.4.2 that, under certain conditions, could have allowed a user to poison cach |
| REC-005 | CVE-2026-16301 | HIGH | TBD | NEEDS_MANUAL_REVIEW | GitLab has remediated an issue in GitLab CE/EE affecting all versions from 18.7 before 19.2.8, 19.3 before 19.3.5, and 19.4 before 19.4.2 that, under certain conditions, could have allowed an authenti |
| REC-006 | CVE-2026-81839 | HIGH | TBD | NEEDS_MANUAL_REVIEW | GitLab has remediated an issue in GitLab EE affecting all versions from 18.1 before 19.2.8, 19.3 before 19.3.5, and 19.4 before 19.4.2 that, under certain conditions, could have allowed an authenticat |
| REC-007 | CVE-2026-97229 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW | GitLab has remediated an issue in GitLab CE/EE affecting all versions from 19.2 before 19.2.8, 19.3 before 19.3.5, and 19.4 before 19.4.2 that, under certain conditions, could have allowed an unauthen |
| REC-008 | CVE-2026-76519 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Cisco Secure Email Gateway contains a relative path traversal vulnerability that could allow an unauthenticated, remote attacker to write arbitrary files on the underlying operating system. |
| REC-009 | CVE-2026-88779 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Citrix NetScaler ADC (formerly Citrix ADC) and Citrix NetScaler Gateway (formerly Citrix Gateway) contain an improper restriction of operations within the bounds of a memory buffer vulnerability that |

### Rules updated: 0
No automated rule drafting performed in this run — gaps flagged for manual review.

### No-action items: 24
24 threats fully covered by existing rules. No changes required.

---

## Run: 2026-11-09 — Trigger: scheduled

### Sources scanned
- NVD: 41 items reviewed
- OWASP: manual monitoring (automated fetch not yet implemented)
- CISA KEV: 3 items reviewed
- Harness release notes: manual monitoring (automated fetch not yet implemented)

### Gaps found (new this run): 2
| Gap ID | Source | Severity | Assigned Rule | Status | Description |
|---|---|---|---|---|---|
| GAP-001 | CVE-2026-54141 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW | OpenHuman is an open-source agent harness available as a desktop application and Rust library. Before 0.57.13, a remote direct message received through a configured Yuanbao channel is converted into a |
| GAP-002 | CVE-2026-105770 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Octo STS (github.com/octo-sts/app) before 0.11.2 returns trust policy configuration to callers whose OIDC token does not satisfy that policy. TrustPolicy.CheckToken included the policy's issuer, subje |


### Recurring unresolved gaps (first reported in an earlier run): 16
| Gap ID | Source | Severity | Assigned Rule | Status | Description |
|---|---|---|---|---|---|
| REC-001 | CVE-2026-54532 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | CloudPirates Open Source Helm Charts is a collection of Helm charts. Prior to commit 271d415, pull_request_target workflow is vulnerable to cache poisoning and OIDC token theft. A pull_request_target |
| REC-002 | CVE-2026-53942 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW | Conda Organization Infrastructure is a centralized location for infrastructure codes. Prior to commit 9c0f238, a GitHub Actions Pwn Request vulnerability appears to remain present in conda/conda. The |
| REC-003 | CVE-2026-118762 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW | Monkeytype is a minimalistic and customizable typing test. Prior to 26.43.0, the .github/workflows/fix-formatting.yml workflow runs on pull_request_target with repository write permissions, checks out |
| REC-004 | CVE-2026-119290 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Zuke is a code-first, strongly typed build automation system for Deno. Prior to 1.51.0, @zuke/core writes rendered reportSummary(...) notes to GITHUB_STEP_SUMMARY through writeJobSummary without apply |
| REC-005 | CVE-2026-14814 | HIGH | TBD | NEEDS_MANUAL_REVIEW | GitLab has remediated an issue in GitLab CE/EE affecting all versions before 19.2.8, 19.3 before 19.3.5, and 19.4 before 19.4.2 that, under certain conditions, could have allowed a user to poison cach |
| REC-006 | CVE-2026-16301 | HIGH | TBD | NEEDS_MANUAL_REVIEW | GitLab has remediated an issue in GitLab CE/EE affecting all versions from 18.7 before 19.2.8, 19.3 before 19.3.5, and 19.4 before 19.4.2 that, under certain conditions, could have allowed an authenti |
| REC-007 | CVE-2026-81839 | HIGH | TBD | NEEDS_MANUAL_REVIEW | GitLab has remediated an issue in GitLab EE affecting all versions from 18.1 before 19.2.8, 19.3 before 19.3.5, and 19.4 before 19.4.2 that, under certain conditions, could have allowed an authenticat |
| REC-008 | CVE-2026-97229 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW | GitLab has remediated an issue in GitLab CE/EE affecting all versions from 19.2 before 19.2.8, 19.3 before 19.3.5, and 19.4 before 19.4.2 that, under certain conditions, could have allowed an unauthen |
| REC-009 | CVE-2026-9268 | LOW | TBD | NEEDS_MANUAL_REVIEW | GitLab has remediated an issue in GitLab EE affecting all versions from 13.6 before 19.2.8, 19.3 before 19.3.5, and 19.4 before 19.4.2 that, under certain conditions, could have allowed an authenticat |
| REC-010 | CVE-2026-85745 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | MariaDB server is a community developed fork of MySQL server. From 10.6.1 until 10.6.28, 10.11.19, 11.4.13, 11.8.9, 12.3.3, and 13.0.2, ST_Area reads beyond the allocated buffer when processing invali |
| REC-011 | CVE-2026-112058 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | VideoLAN libdvdnav through 7.0.0 contains an out-of-bounds read vulnerability in set_PTT that allows attackers to crash applications by supplying an invalid JumpTT title number checked only by an asse |
| REC-012 | CVE-2026-112895 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Pillow is a Python imaging library. From 5.1.0 until 13.0.0, Pillow can exhaust resources while parsing an existing PDF during an append operation. PdfParser follows page-tree child references without |
| REC-013 | CVE-2026-101469 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Vulnerability in the Oracle Product Lifecycle Analytics product of Oracle Supply Chain (component: Installation Issues).   The supported version that is affected is 3.6.1. Difficult to exploit vulnera |
| REC-014 | CVE-2026-101470 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Vulnerability in the Oracle Product Lifecycle Analytics product of Oracle Supply Chain (component: Installation Issues).   The supported version that is affected is 3.6.1. Easily exploitable vulnerabi |
| REC-015 | CVE-2026-76418 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Cisco Secure Firewall ASA Software and Cisco Secure FTD Software contains an unchecked return value to NULL pointer dereference vulnerability that could allow an unauthenticated, remote attacker to ca |
| REC-016 | CVE-2026-76519 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Cisco Secure Email Gateway contains a relative path traversal vulnerability that could allow an unauthenticated, remote attacker to write arbitrary files on the underlying operating system. |

### Rules updated: 0
No automated rule drafting performed in this run — gaps flagged for manual review.

### No-action items: 25
25 threats fully covered by existing rules. No changes required.

---

## Run: 2026-11-16 — Trigger: scheduled

### Sources scanned
- NVD: 41 items reviewed
- OWASP: manual monitoring (automated fetch not yet implemented)
- CISA KEV: 3 items reviewed
- Harness release notes: manual monitoring (automated fetch not yet implemented)

### Gaps found (new this run): 7
| Gap ID | Source | Severity | Assigned Rule | Status | Description |
|---|---|---|---|---|---|
| GAP-001 | CVE-2026-116964 | HIGH | TBD | NEEDS_MANUAL_REVIEW | A flaw was found in konflux-ci. An attacker with repository write access can achieve arbitrary code execution within the Continuous Integration and Continuous Delivery (CI/CD) workflow environment. By |
| GAP-002 | CVE-2026-50240 | HIGH | TBD | NEEDS_MANUAL_REVIEW | A flaw was found in OpenShift Pipelines-as-Code (PAC). PAC does not verify whether the creator of a Repository custom resource has permission to create PipelineRuns. A namespace user with only Reposit |
| GAP-003 | CVE-2026-102289 | LOW | TBD | NEEDS_MANUAL_REVIEW | zizmor is a static analysis tool for CI/CD systems. In version 1.27.0, debug logging serializes the parsed application configuration with a derived Debug implementation for GitHubToken, causing creden |
| GAP-004 | CVE-2026-68549 | LOW | TBD | NEEDS_MANUAL_REVIEW | ClickMigrate is a database migration tool for ClickHouse with automatic SQL migration management and version tracking. Prior to version 1.0.3, a path traversal vulnerability in the revision command al |
| GAP-005 | CVE-2026-127208 | HIGH | TBD | NEEDS_MANUAL_REVIEW | datamodel-code-generator before 0.84.0 contains a code injection vulnerability that allows attackers to achieve arbitrary code execution by supplying a malicious JSON Schema with a crafted x-python-ty |
| GAP-006 | CVE-2026-101471 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Vulnerability in the Oracle Product Lifecycle Analytics product of Oracle Supply Chain (component: Installation Issues).   The supported version that is affected is 3.6.1. Easily exploitable vulnerabi |
| GAP-007 | CVE-2026-20320 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Cisco BroadWorks contains an improper restriction of XML external entity reference vulnerability that could allow an unauthenticated, remote attacker to read sensitive configuration information on an |


### Recurring unresolved gaps (first reported in an earlier run): 12
| Gap ID | Source | Severity | Assigned Rule | Status | Description |
|---|---|---|---|---|---|
| REC-001 | CVE-2026-54141 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW | OpenHuman is an open-source agent harness available as a desktop application and Rust library. Before 0.57.13, a remote direct message received through a configured Yuanbao channel is converted into a |
| REC-002 | CVE-2026-54532 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | CloudPirates Open Source Helm Charts is a collection of Helm charts. Prior to commit 271d415, pull_request_target workflow is vulnerable to cache poisoning and OIDC token theft. A pull_request_target |
| REC-003 | CVE-2026-53942 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW | Conda Organization Infrastructure is a centralized location for infrastructure codes. Prior to commit 9c0f238, a GitHub Actions Pwn Request vulnerability appears to remain present in conda/conda. The |
| REC-004 | CVE-2026-118762 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW | Monkeytype is a minimalistic and customizable typing test. Prior to 26.43.0, the .github/workflows/fix-formatting.yml workflow runs on pull_request_target with repository write permissions, checks out |
| REC-005 | CVE-2026-119290 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Zuke is a code-first, strongly typed build automation system for Deno. Prior to 1.51.0, @zuke/core writes rendered reportSummary(...) notes to GITHUB_STEP_SUMMARY through writeJobSummary without apply |
| REC-006 | CVE-2026-105770 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Octo STS (github.com/octo-sts/app) before 0.11.2 returns trust policy configuration to callers whose OIDC token does not satisfy that policy. TrustPolicy.CheckToken included the policy's issuer, subje |
| REC-007 | CVE-2026-112058 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | VideoLAN libdvdnav through 7.0.0 contains an out-of-bounds read vulnerability in set_PTT that allows attackers to crash applications by supplying an invalid JumpTT title number checked only by an asse |
| REC-008 | CVE-2026-112895 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Pillow is a Python imaging library. From 5.1.0 until 13.0.0, Pillow can exhaust resources while parsing an existing PDF during an append operation. PdfParser follows page-tree child references without |
| REC-009 | CVE-2026-101469 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Vulnerability in the Oracle Product Lifecycle Analytics product of Oracle Supply Chain (component: Installation Issues).   The supported version that is affected is 3.6.1. Difficult to exploit vulnera |
| REC-010 | CVE-2026-101470 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Vulnerability in the Oracle Product Lifecycle Analytics product of Oracle Supply Chain (component: Installation Issues).   The supported version that is affected is 3.6.1. Easily exploitable vulnerabi |
| REC-011 | CVE-2026-97229 | HIGH | TBD | NEEDS_MANUAL_REVIEW | GitLab Community Edition and Enterprise Edition contain a integer overflow or wraparound vulnerability that could allow an unauthenticated user to execute arbitrary code on the GitLab server via a spe |
| REC-012 | CVE-2026-76418 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Cisco Secure Firewall ASA Software and Cisco Secure FTD Software contains an unchecked return value to NULL pointer dereference vulnerability that could allow an unauthenticated, remote attacker to ca |

### Rules updated: 0
No automated rule drafting performed in this run — gaps flagged for manual review.

### No-action items: 24
24 threats fully covered by existing rules. No changes required.

---

## Run: 2026-11-23 — Trigger: scheduled

### Sources scanned
- NVD: 41 items reviewed
- OWASP: manual monitoring (automated fetch not yet implemented)
- CISA KEV: 4 items reviewed
- Harness release notes: manual monitoring (automated fetch not yet implemented)

### Gaps found (new this run): 7
| Gap ID | Source | Severity | Assigned Rule | Status | Description |
|---|---|---|---|---|---|
| GAP-001 | CVE-2026-114134 | LOW | TBD | NEEDS_MANUAL_REVIEW | Black is the uncompromising Python code formatter. Prior to 26.10.1, the Black GitHub Action with use_pyproject: true accepts tool.black.required-version from pyproject.toml without validating that it |
| GAP-002 | CVE-2026-123369 | LOW | TBD | NEEDS_MANUAL_REVIEW | compose-lint is a Docker Compose security linter that identifies dangerous misconfigurations before deployment. Prior to 0.31.0, compose-lint prints attacker-controlled service names, environment keys |
| GAP-003 | CVE-2026-119371 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | SQLite before 3.54.0 contains a stack exhaustion vulnerability that allows attackers to bypass the SQLITE_LIMIT_EXPR_DEPTH nesting limit because common table expressions are not counted against it. At |
| GAP-004 | CVE-2026-119376 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | SQLite before 3.54.0 contains a stack exhaustion vulnerability that allows attackers to bypass the SQLITE_LIMIT_EXPR_DEPTH limit by chaining COLLATE postfix operators. Attackers can supply roughly 175 |
| GAP-005 | CVE-2026-123508 | LOW | TBD | NEEDS_MANUAL_REVIEW | Vikunja before 2.7.1 contains a supply chain vulnerability in its mage release targets that fetch the xgo module and Docker image by mutable latest references. Attackers who compromise the upstream xg |
| GAP-006 | CVE-2026-124439 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Scriban and Scriban.Signed before 7.5.3 contain uncontrolled recursion flaws in which postfix member, indexer, and call chains bypass ExpressionDepthLimit, array comparison lacks depth and cycle check |
| GAP-007 | CVE-2026-76466 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Cisco Expressway Series contains a use of hard-coded credentials vulnerability that allows an unauthenticated, remote attacker with persistent cookies and network access to execute commands as root on |


### Recurring unresolved gaps (first reported in an earlier run): 12
| Gap ID | Source | Severity | Assigned Rule | Status | Description |
|---|---|---|---|---|---|
| REC-001 | CVE-2026-54141 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW | OpenHuman is an open-source agent harness available as a desktop application and Rust library. Before 0.57.13, a remote direct message received through a configured Yuanbao channel is converted into a |
| REC-002 | CVE-2026-118762 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW | Monkeytype is a minimalistic and customizable typing test. Prior to 26.43.0, the .github/workflows/fix-formatting.yml workflow runs on pull_request_target with repository write permissions, checks out |
| REC-003 | CVE-2026-119290 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Zuke is a code-first, strongly typed build automation system for Deno. Prior to 1.51.0, @zuke/core writes rendered reportSummary(...) notes to GITHUB_STEP_SUMMARY through writeJobSummary without apply |
| REC-004 | CVE-2026-105770 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Octo STS (github.com/octo-sts/app) before 0.11.2 returns trust policy configuration to callers whose OIDC token does not satisfy that policy. TrustPolicy.CheckToken included the policy's issuer, subje |
| REC-005 | CVE-2026-116964 | HIGH | TBD | NEEDS_MANUAL_REVIEW | A flaw was found in konflux-ci. An attacker with repository write access can achieve arbitrary code execution within the Continuous Integration and Continuous Delivery (CI/CD) workflow environment. By |
| REC-006 | CVE-2026-50240 | HIGH | TBD | NEEDS_MANUAL_REVIEW | A flaw was found in OpenShift Pipelines-as-Code (PAC). PAC does not verify whether the creator of a Repository custom resource has permission to create PipelineRuns. A namespace user with only Reposit |
| REC-007 | CVE-2026-102289 | LOW | TBD | NEEDS_MANUAL_REVIEW | zizmor is a static analysis tool for CI/CD systems. In version 1.27.0, debug logging serializes the parsed application configuration with a derived Debug implementation for GitHubToken, causing creden |
| REC-008 | CVE-2026-68549 | LOW | TBD | NEEDS_MANUAL_REVIEW | ClickMigrate is a database migration tool for ClickHouse with automatic SQL migration management and version tracking. Prior to version 1.0.3, a path traversal vulnerability in the revision command al |
| REC-009 | CVE-2026-127208 | HIGH | TBD | NEEDS_MANUAL_REVIEW | datamodel-code-generator before 0.84.0 contains a code injection vulnerability that allows attackers to achieve arbitrary code execution by supplying a malicious JSON Schema with a crafted x-python-ty |
| REC-010 | CVE-2026-20320 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Cisco BroadWorks contains an improper restriction of XML external entity reference vulnerability that could allow an unauthenticated, remote attacker to read sensitive configuration information on an |
| REC-011 | CVE-2026-97229 | HIGH | TBD | NEEDS_MANUAL_REVIEW | GitLab Community Edition and Enterprise Edition contain a integer overflow or wraparound vulnerability that could allow an unauthenticated user to execute arbitrary code on the GitLab server via a spe |
| REC-012 | CVE-2026-76418 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Cisco Secure Firewall ASA Software and Cisco Secure FTD Software contains an unchecked return value to NULL pointer dereference vulnerability that could allow an unauthenticated, remote attacker to ca |

### Rules updated: 0
No automated rule drafting performed in this run — gaps flagged for manual review.

### No-action items: 24
24 threats fully covered by existing rules. No changes required.

---

## Run: 2026-11-30 — Trigger: scheduled

### Sources scanned
- NVD: 44 items reviewed
- OWASP: manual monitoring (automated fetch not yet implemented)
- CISA KEV: 2 items reviewed
- Harness release notes: manual monitoring (automated fetch not yet implemented)

### Gaps found (new this run): 8
| Gap ID | Source | Severity | Assigned Rule | Status | Description |
|---|---|---|---|---|---|
| GAP-001 | CVE-2026-136641 | LOW | TBD | NEEDS_MANUAL_REVIEW | Pydantic AI Harness's PlaywrightBrowser enforces its egress policy on HTTP requests and page WebSockets, but not on WebRTC or WebTransport connections, WebSockets opened with WebSocketStream, or the r |
| GAP-002 | CVE-2026-136638 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Pydantic AI Harness's PlaywrightBrowser applies an egress policy to the requests a page makes. It treated any URL containing a backslash as having no host, and it allows script and asset requests with |
| GAP-003 | CVE-2026-137570 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Open Policy Agent before 1.20.0 contains an insecure temporary file vulnerability that allows local users to overwrite files by abusing the fixed OCI store path used when persistence_directory is unse |
| GAP-004 | CVE-2026-125121 | LOW | TBD | NEEDS_MANUAL_REVIEW | compose-lint is a Docker Compose security linter that identifies dangerous misconfigurations before deployment. In version 0.31.0, compose-lint escapes GitHub Actions workflow-command openers only aft |
| GAP-005 | CVE-2026-125122 | LOW | TBD | NEEDS_MANUAL_REVIEW | compose-lint is a Docker Compose security linter that identifies dangerous misconfigurations before deployment. In version 0.31.0, compose-lint does not sanitize the ##[ workflow-command opener inside |
| GAP-006 | CVE-2026-101358 | LOW | TBD | NEEDS_MANUAL_REVIEW | GitLab has remediated an issue in GitLab EE affecting all versions from 17.10 before 19.3.9, 19.4 before 19.4.8, and 19.5 before 19.5.6 that under certain conditions could have allowed an authenticate |
| GAP-007 | CVE-2026-126299 | HIGH | TBD | NEEDS_MANUAL_REVIEW | NLTK before 3.10.4 contains a denial of service vulnerability in the CCG lexicon parser fromstring that allows remote attackers to exhaust CPU by supplying wide inputs. Attackers can submit lexicon te |
| GAP-008 | CVE-2026-130635 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | GPAC before 26.07.0 contains an uncontrolled recursion vulnerability in dasher_gather_deps() in src/filters/dasher.c that fails to detect cyclic stream dependency chains. Attackers can supply a crafte |


### Recurring unresolved gaps (first reported in an earlier run): 12
| Gap ID | Source | Severity | Assigned Rule | Status | Description |
|---|---|---|---|---|---|
| REC-001 | CVE-2026-54141 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW | OpenHuman is an open-source agent harness available as a desktop application and Rust library. Before 0.57.13, a remote direct message received through a configured Yuanbao channel is converted into a |
| REC-002 | CVE-2026-105770 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Octo STS (github.com/octo-sts/app) before 0.11.2 returns trust policy configuration to callers whose OIDC token does not satisfy that policy. TrustPolicy.CheckToken included the policy's issuer, subje |
| REC-003 | CVE-2026-114134 | LOW | TBD | NEEDS_MANUAL_REVIEW | Black is the uncompromising Python code formatter. Prior to 26.10.1, the Black GitHub Action with use_pyproject: true accepts tool.black.required-version from pyproject.toml without validating that it |
| REC-004 | CVE-2026-123369 | LOW | TBD | NEEDS_MANUAL_REVIEW | compose-lint is a Docker Compose security linter that identifies dangerous misconfigurations before deployment. Prior to 0.31.0, compose-lint prints attacker-controlled service names, environment keys |
| REC-005 | CVE-2026-50240 | HIGH | TBD | NEEDS_MANUAL_REVIEW | A flaw was found in OpenShift Pipelines-as-Code (PAC). PAC does not verify whether the creator of a Repository custom resource has permission to create PipelineRuns. A namespace user with only Reposit |
| REC-006 | CVE-2026-102289 | LOW | TBD | NEEDS_MANUAL_REVIEW | zizmor is a static analysis tool for CI/CD systems. In version 1.27.0, debug logging serializes the parsed application configuration with a derived Debug implementation for GitHubToken, causing creden |
| REC-007 | CVE-2026-68549 | LOW | TBD | NEEDS_MANUAL_REVIEW | ClickMigrate is a database migration tool for ClickHouse with automatic SQL migration management and version tracking. Prior to version 1.0.3, a path traversal vulnerability in the revision command al |
| REC-008 | CVE-2026-127208 | HIGH | TBD | NEEDS_MANUAL_REVIEW | datamodel-code-generator before 0.84.0 contains a code injection vulnerability that allows attackers to achieve arbitrary code execution by supplying a malicious JSON Schema with a crafted x-python-ty |
| REC-009 | CVE-2026-123508 | LOW | TBD | NEEDS_MANUAL_REVIEW | Vikunja before 2.7.1 contains a supply chain vulnerability in its mage release targets that fetch the xgo module and Docker image by mutable latest references. Attackers who compromise the upstream xg |
| REC-010 | CVE-2026-124439 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Scriban and Scriban.Signed before 7.5.3 contain uncontrolled recursion flaws in which postfix member, indexer, and call chains bypass ExpressionDepthLimit, array comparison lacks depth and cycle check |
| REC-011 | CVE-2026-76466 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Cisco Expressway Series contains a use of hard-coded credentials vulnerability that allows an unauthenticated, remote attacker with persistent cookies and network access to execute commands as root on |
| REC-012 | CVE-2026-20320 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Cisco BroadWorks contains an improper restriction of XML external entity reference vulnerability that could allow an unauthenticated, remote attacker to read sensitive configuration information on an |

### Rules updated: 0
No automated rule drafting performed in this run — gaps flagged for manual review.

### No-action items: 24
24 threats fully covered by existing rules. No changes required.

---

## Run: 2026-12-07 — Trigger: scheduled

### Sources scanned
- NVD: 44 items reviewed
- OWASP: manual monitoring (automated fetch not yet implemented)
- CISA KEV: 2 items reviewed
- Harness release notes: manual monitoring (automated fetch not yet implemented)

### Gaps found (new this run): 5
| Gap ID | Source | Severity | Assigned Rule | Status | Description |
|---|---|---|---|---|---|
| GAP-001 | CVE-2026-145077 | HIGH | TBD | NEEDS_MANUAL_REVIEW | OpenClaw 2026.9.2 before 2026.10.33 and 2026.11.1 before 2026.11.4 contains an authorization bypass in delegation through the openclaw tool that applies persistent configuration changes without approv |
| GAP-002 | CVE-2026-125123 | LOW | TBD | NEEDS_MANUAL_REVIEW | compose-lint is a Docker Compose security linter that identifies dangerous misconfigurations before deployment. In version 0.31.0, compose-lint's argument parser writes rejected repository paths to st |
| GAP-003 | CVE-2026-125124 | LOW | TBD | NEEDS_MANUAL_REVIEW | compose-lint is a Docker Compose security linter that identifies dangerous misconfigurations before deployment. In version 0.31.0, compose-lint does not neutralize the Azure Pipelines ##vso[ logging-c |
| GAP-004 | CVE-2026-108150 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | GitLab has remediated an issue in GitLab CE/EE affecting all versions from 13.12 before 19.3.9, 19.4 before 19.4.8, and 19.5 before 19.5.6 that under certain conditions could have allowed an authentic |
| GAP-005 | CVE-2026-101563 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Vulnerability in the Oracle Agile PLM product of Oracle Supply Chain (component: Security).   The supported version that is affected is 9.3.6. Difficult to exploit vulnerability allows low privileged |


### Recurring unresolved gaps (first reported in an earlier run): 15
| Gap ID | Source | Severity | Assigned Rule | Status | Description |
|---|---|---|---|---|---|
| REC-001 | CVE-2026-136641 | LOW | TBD | NEEDS_MANUAL_REVIEW | Pydantic AI Harness's PlaywrightBrowser enforces its egress policy on HTTP requests and page WebSockets, but not on WebRTC or WebTransport connections, WebSockets opened with WebSocketStream, or the r |
| REC-002 | CVE-2026-136638 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Pydantic AI Harness's PlaywrightBrowser applies an egress policy to the requests a page makes. It treated any URL containing a backslash as having no host, and it allows script and asset requests with |
| REC-003 | CVE-2026-137570 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Open Policy Agent before 1.20.0 contains an insecure temporary file vulnerability that allows local users to overwrite files by abusing the fixed OCI store path used when persistence_directory is unse |
| REC-004 | CVE-2026-123369 | LOW | TBD | NEEDS_MANUAL_REVIEW | compose-lint is a Docker Compose security linter that identifies dangerous misconfigurations before deployment. Prior to 0.31.0, compose-lint prints attacker-controlled service names, environment keys |
| REC-005 | CVE-2026-125121 | LOW | TBD | NEEDS_MANUAL_REVIEW | compose-lint is a Docker Compose security linter that identifies dangerous misconfigurations before deployment. In version 0.31.0, compose-lint escapes GitHub Actions workflow-command openers only aft |
| REC-006 | CVE-2026-125122 | LOW | TBD | NEEDS_MANUAL_REVIEW | compose-lint is a Docker Compose security linter that identifies dangerous misconfigurations before deployment. In version 0.31.0, compose-lint does not sanitize the ##[ workflow-command opener inside |
| REC-007 | CVE-2026-102289 | LOW | TBD | NEEDS_MANUAL_REVIEW | zizmor is a static analysis tool for CI/CD systems. In version 1.27.0, debug logging serializes the parsed application configuration with a derived Debug implementation for GitHubToken, causing creden |
| REC-008 | CVE-2026-68549 | LOW | TBD | NEEDS_MANUAL_REVIEW | ClickMigrate is a database migration tool for ClickHouse with automatic SQL migration management and version tracking. Prior to version 1.0.3, a path traversal vulnerability in the revision command al |
| REC-009 | CVE-2026-127208 | HIGH | TBD | NEEDS_MANUAL_REVIEW | datamodel-code-generator before 0.84.0 contains a code injection vulnerability that allows attackers to achieve arbitrary code execution by supplying a malicious JSON Schema with a crafted x-python-ty |
| REC-010 | CVE-2026-101358 | LOW | TBD | NEEDS_MANUAL_REVIEW | GitLab has remediated an issue in GitLab EE affecting all versions from 17.10 before 19.3.9, 19.4 before 19.4.8, and 19.5 before 19.5.6 that under certain conditions could have allowed an authenticate |
| REC-011 | CVE-2026-124439 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Scriban and Scriban.Signed before 7.5.3 contain uncontrolled recursion flaws in which postfix member, indexer, and call chains bypass ExpressionDepthLimit, array comparison lacks depth and cycle check |
| REC-012 | CVE-2026-126299 | HIGH | TBD | NEEDS_MANUAL_REVIEW | NLTK before 3.10.4 contains a denial of service vulnerability in the CCG lexicon parser fromstring that allows remote attackers to exhaust CPU by supplying wide inputs. Attackers can submit lexicon te |
| REC-013 | CVE-2026-130635 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | GPAC before 26.07.0 contains an uncontrolled recursion vulnerability in dasher_gather_deps() in src/filters/dasher.c that fails to detect cyclic stream dependency chains. Attackers can supply a crafte |
| REC-014 | CVE-2026-76466 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Cisco Expressway Series contains a use of hard-coded credentials vulnerability that allows an unauthenticated, remote attacker with persistent cookies and network access to execute commands as root on |
| REC-015 | CVE-2026-20320 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Cisco BroadWorks contains an improper restriction of XML external entity reference vulnerability that could allow an unauthenticated, remote attacker to read sensitive configuration information on an |

### Rules updated: 0
No automated rule drafting performed in this run — gaps flagged for manual review.

### No-action items: 24
24 threats fully covered by existing rules. No changes required.

---

## Run: 2026-12-15 — Trigger: scheduled

### Sources scanned
- NVD: 45 items reviewed
- OWASP: manual monitoring (automated fetch not yet implemented)
- CISA KEV: 3 items reviewed
- Harness release notes: manual monitoring (automated fetch not yet implemented)

### Gaps found (new this run): 13
| Gap ID | Source | Severity | Assigned Rule | Status | Description |
|---|---|---|---|---|---|
| GAP-001 | CVE-2026-148141 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Pydantic AI Harness's PlaywrightBrowser and CDPBrowser apply an egress policy whose private-address block refuses requests to loopback, private-network and link-local addresses by default. Several kin |
| GAP-002 | CVE-2026-129840 | HIGH | TBD | NEEDS_MANUAL_REVIEW | In the nrfconnect/ncs-zigbee repository, the GitHub Actions workflow .github/workflows/build_documentation.yml used the pull_request_target trigger while checking out and executing untrusted pull requ |
| GAP-003 | CVE-2026-133630 | LOW | TBD | NEEDS_MANUAL_REVIEW | The flowintel Docker build workflow used the GitHub Actions checkout action with default credential persistence, causing the job authentication token to be written into the repository's Git configurat |
| GAP-004 | CVE-2026-136881 | LOW | TBD | NEEDS_MANUAL_REVIEW | In the `setup-osc` GitHub Action of Eclipse Apoapsis, from commit 4e9eaff up to, but not including, commit 03efc4c, the ORT Server version returned by the `/api/v1/versions` endpoint is inserted into |
| GAP-005 | CVE-2026-137964 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW | ToolJet before 3.21.96-LTS contains a command injection vulnerability in its GitHub Actions release workflow, which interpolates the pull request title directly into a shell run block. Attackers can s |
| GAP-006 | CVE-2026-85259 | LOW | TBD | NEEDS_MANUAL_REVIEW | A Code Injection vulnerability in automated triage workflows in Google Gemini CLI and run-gemini-cli GitHub Action versions prior to 2026-05-12 on GitHub Actions allows an unauthenticated remote attac |
| GAP-007 | CVE-2026-11768 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | GitLab has remediated an issue in GitLab CE/EE affecting all versions from 12.4 before 19.3.9, 19.4 before 19.4.8, and 19.5 before 19.5.6 that under certain conditions could have allowed an authentica |
| GAP-008 | CVE-2026-18241 | HIGH | TBD | NEEDS_MANUAL_REVIEW | GitLab has remediated an issue in GitLab CE/EE affecting all versions from 9.3 before 19.3.9, 19.4 before 19.4.8, and 19.5 before 19.5.6 that under certain conditions could have allowed an authenticat |
| GAP-009 | CVE-2026-114980 | CRITICAL | TBD | NEEDS_MANUAL_REVIEW | Vulnerability in the Oracle AutoVue product of Oracle Supply Chain (component: Security Related Issues).   The supported version that is affected is 21.1.0. Easily exploitable vulnerability allows low |
| GAP-010 | CVE-2026-114981 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Vulnerability in the Oracle AutoVue product of Oracle Supply Chain (component: Security Related Issues).   The supported version that is affected is 21.1.0. Difficult to exploit vulnerability allows l |
| GAP-011 | CVE-2026-114982 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Vulnerability in the Oracle AutoVue product of Oracle Supply Chain (component: Security Related Issues).   The supported version that is affected is 21.1.0. Easily exploitable vulnerability allows hig |
| GAP-012 | CVE-2026-136858 | HIGH | TBD | NEEDS_MANUAL_REVIEW | JetBrains TeamCity On-Premises contains an authorization bypass through user-controlled key vulnerability in build-agent registration that allows an unauthenticated remote attacker to impersonate and |
| GAP-013 | CVE-2026-131530 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Cisco AsyncOS Software for Cisco Secure Email Gateway contains an improper neutralization of directives in dynamically evaluated code vulnerability in the Anti-Spam engine's email-header parsing logic |


### Recurring unresolved gaps (first reported in an earlier run): 8
| Gap ID | Source | Severity | Assigned Rule | Status | Description |
|---|---|---|---|---|---|
| REC-001 | CVE-2026-136638 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Pydantic AI Harness's PlaywrightBrowser applies an egress policy to the requests a page makes. It treated any URL containing a backslash as having no host, and it allows script and asset requests with |
| REC-002 | CVE-2026-137570 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Open Policy Agent before 1.20.0 contains an insecure temporary file vulnerability that allows local users to overwrite files by abusing the fixed OCI store path used when persistence_directory is unse |
| REC-003 | CVE-2026-145077 | HIGH | TBD | NEEDS_MANUAL_REVIEW | OpenClaw 2026.9.2 before 2026.10.33 and 2026.11.1 before 2026.11.4 contains an authorization bypass in delegation through the openclaw tool that applies persistent configuration changes without approv |
| REC-004 | CVE-2026-101358 | LOW | TBD | NEEDS_MANUAL_REVIEW | GitLab has remediated an issue in GitLab EE affecting all versions from 17.10 before 19.3.9, 19.4 before 19.4.8, and 19.5 before 19.5.6 that under certain conditions could have allowed an authenticate |
| REC-005 | CVE-2026-108150 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | GitLab has remediated an issue in GitLab CE/EE affecting all versions from 13.12 before 19.3.9, 19.4 before 19.4.8, and 19.5 before 19.5.6 that under certain conditions could have allowed an authentic |
| REC-006 | CVE-2026-130635 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | GPAC before 26.07.0 contains an uncontrolled recursion vulnerability in dasher_gather_deps() in src/filters/dasher.c that fails to detect cyclic stream dependency chains. Attackers can supply a crafte |
| REC-007 | CVE-2026-101563 | MEDIUM | TBD | NEEDS_MANUAL_REVIEW | Vulnerability in the Oracle Agile PLM product of Oracle Supply Chain (component: Security).   The supported version that is affected is 9.3.6. Difficult to exploit vulnerability allows low privileged |
| REC-008 | CVE-2026-76466 | HIGH | TBD | NEEDS_MANUAL_REVIEW | Cisco Expressway Series contains a use of hard-coded credentials vulnerability that allows an unauthenticated, remote attacker with persistent cookies and network access to execute commands as root on |

### Rules updated: 0
No automated rule drafting performed in this run — gaps flagged for manual review.

### No-action items: 25
25 threats fully covered by existing rules. No changes required.

---
