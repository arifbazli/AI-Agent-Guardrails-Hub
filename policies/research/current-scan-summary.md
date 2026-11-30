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
