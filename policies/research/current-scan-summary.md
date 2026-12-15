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
