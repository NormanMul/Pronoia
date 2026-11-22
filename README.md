# Pronoia

**Turn assessment findings into evidence-backed decisions.**

[![CI](https://github.com/NormanMul/Pronoia/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/NormanMul/Pronoia/actions/workflows/ci.yml)
[MIT licensed](LICENSE) · Windows-first desktop · TypeScript · Microsoft Foundry

Pronoia is a transparent assessment co-pilot for security readiness, vulnerability
remediation, firewall testing, compliance checks, and migration readiness.
It connects an auditable GitHub Issues board with a visible desktop assistant,
reviewed evidence, and reporting exports.

**AI proposes. Humans decide. GitHub records the decision.**

## Watch the product review

[![Pronoia product review: an actual five-column assessment board with synthetic data](docs/assets/product-review.jpg)](https://normanmul.github.io/Pronoia/#review)

**[Play the narrated 60-second review](https://normanmul.github.io/Pronoia/#review)**
· [Explore the web walkthrough](https://normanmul.github.io/Pronoia/#walkthrough)
· [Download MP4](docs/assets/product-review.mp4)

Actual Electron UI, English narration/captions and an original soundtrack.
All records are synthetic. No customer data, physical meeting capture or
authoritative GitHub decision is produced in the demonstration.

<table>
  <tr>
    <td width="50%">
      <a href="https://normanmul.github.io/Pronoia/#walkthrough"><img src="docs/assets/02-board.png" alt="Actual Pronoia board showing five stages, priorities and fictional owners" width="540"></a>
      <strong>See ownership and progress.</strong><br>
      Five stages, severity, priority and clear responsibility.
    </td>
    <td width="50%">
      <a href="https://normanmul.github.io/Pronoia/#walkthrough"><img src="docs/assets/05-ai-review.png" alt="Actual editable AI proposal with observation, reason and remediation" width="540"></a>
      <strong>Review the AI suggestion.</strong><br>
      Edit the proposal; a human decides whether to publish.
    </td>
  </tr>
</table>

<details>
<summary><strong>More real UI: consent, evidence, independent validation and exports</strong></summary>

| Step                      | Actual product screenshot                                                           | What to inspect                                                           |
| ------------------------- | ----------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| 1. Notify and scope       | [![Session consent](docs/assets/01-consent.png)](docs/assets/01-consent.png)        | Participant notice, cloud approval and selected synthetic scope           |
| 2. Inspect the finding    | [![Finding details](docs/assets/03-finding.png)](docs/assets/03-finding.png)        | Expected versus observed result, remediation steps and evidence           |
| 3. Validate independently | [![Human review](docs/assets/04-human-review.png)](docs/assets/04-human-review.png) | Four-eyes rules and an unsubmitted human-command preview                  |
| 4. Stay transparent       | [![Synthetic session](docs/assets/06-session.png)](docs/assets/06-session.png)      | Reachable Pause/Stop and fictional transcript text; physical audio is off |
| 5. Export reviewed data   | [![Export review](docs/assets/07-export.png)](docs/assets/07-export.png)            | Sharing warning, output destination and fictional export counts           |

The [web walkthrough](https://normanmul.github.io/Pronoia/#walkthrough) explains
all seven screens and links to the setup and governance guides.

</details>

[Get started](docs/getting-started.md) ·
[Desktop guide](docs/desktop.md) ·
[Security and AI](docs/security-and-ai.md) ·
[Integrations](docs/integrations.md) ·
[Agent guide](docs/scout.md)

## Is Pronoia ready to run?

**Yes, for local evaluation and synthetic demonstrations of the shipped
board, CLI, and Windows desktop. Not yet a production-readiness sign-off.**

| Area                                  | Current readiness                                | What you still need                                                 |
| ------------------------------------- | ------------------------------------------------ | ------------------------------------------------------------------- |
| Assessment board and CLI              | Available on `main`; covered by CI               | GitHub access and enabled repository workflows                      |
| Security ingestion and prioritisation | Available                                        | Target READ permissions; scanner availability/licensing             |
| Windows Electron co-pilot             | Packaged startup and synthetic flows verified    | GitHub sign-in; consent; Foundry deployments for AI/audio           |
| CSV exports and safe MCP tools        | Available                                        | Approved output folder and MCP client configuration                 |
| Foundry batch/realtime transcription  | Verified with generated synthetic speech         | Your approved endpoint, deployment names, access, and cost controls |
| Cowork, Teams, Projects, SharePoint   | Optional integrations and setup guides available | Tenant permissions and end-to-end validation in your environment    |
| Power BI dashboard                    | Work in progress                                 | Actual data refresh and rendering validation are still pending      |

Synthetic speech tests do **not** establish live Teams/system-audio readiness.
Windows packages are unsigned. The approved Electron feed also needs a patch
refresh before real engagements; see [desktop limits](docs/desktop.md#known-limits).

## Objectives

1. **Make ownership and progress visible:** one finding, clear ownership, one audited
   workflow from investigation to independent validation.
2. **Prioritize the right work:** combine severity, CVSS, EPSS, CISA KEV, and SLA
   rules without inventing missing intelligence.
3. **Make decisions defensible:** connect expected versus observed results,
   reviewed screenshots, remediation steps, and validation history.
4. **Keep assistance accountable:** support AI and coding agents without giving
   them approval authority.
5. **Make reporting repeatable:** rebuild structured exports from the board's
   audit trail rather than reconstructing decisions from meeting memory.

## Benefits

| For               | Benefit                                                                                |
| ----------------- | -------------------------------------------------------------------------------------- |
| Assessment leads  | A shared queue for readiness, security, firewall, and migration work                   |
| Remediation teams | Prioritized findings, procedures, evidence, and reviewable AI guidance in one workflow |
| Validators        | Independent approval with visible evidence, reasons, and four-eyes checks              |
| Platform teams    | A shared core used by Actions, CLI, desktop, and agent tools                           |
| Stakeholders      | Traceable reporting inputs with status history and verified evidence hashes            |

These are product capabilities, not measured claims of time saved, risk reduced,
or certification achieved.

## How it works

```text
Import or detect -> Prioritize -> Investigate -> Publish reviewed evidence
                 -> Request validation -> Independent human decision -> Export

To Do -> In Progress -> Validate -> Done
                  \-> Blocked
```

1. **Intake:** import a generic assessment CSV or ingest supported GitHub
   alerts and SARIF findings. Stable keys prevent duplicate findings.
2. **Prioritize:** enrichment and configurable SLA rules identify work needing
   attention. Missing values stay unknown, with explicit warnings.
3. **Investigate:** use the board, presenter view, procedures, and remediation
   walkthrough. Consented screen/audio assistance can draft explanations and
   proposals; it never signs off.
4. **Review:** a human reviews/redacts evidence and accepts, edits, or discards
   proposals individually. Spoken agreement is an observation, not approval.
5. **Decide:** comment commands request transitions. GitHub Actions enforce
   authorization, evidence, and independent approval, then record the audit.
6. **Report:** export CSVs, referenced evidence/recaps, and a SHA-256 manifest.
   Cowork prompts help prepare Word, Excel, and email drafts; every send waits
   for a real human.

### Human-controlled commands

| First-line comment         | Purpose                                        |
| -------------------------- | ---------------------------------------------- |
| `/start`                   | Begin or resume investigation                  |
| `/validate <note>`         | Request evidence-based review; not completion  |
| `/approve`                 | Independent human approval from Validate       |
| `/reject <reason>`         | Return to In Progress with a documented reason |
| `/block <reason>`          | Record a blocker                               |
| `/unblock`                 | Restore the previous status                    |
| `/dispute <type> <reason>` | Request independent review of a dispute        |
| `/reopen <reason>`         | Reopen a completed finding for investigation   |

Approval requires a different GitHub actor from the validation requester,
assignees, and linked-PR authors. Automated findings always require evidence. Native alerts may instead use the
documented merged-PR/fixed-alert proof; SARIF cannot use that bypass. Only an
explicit checklist waiver can relax evidence requirements.

Do not edit status labels or manually close findings. Projects is an optional
mirror, not the workflow authority. [AGENTS.md](AGENTS.md) defines the full rules.

## Quick start

Install **Node.js 22.17+**, npm, Git, and GitHub CLI. Clone this repository,
sign in with `gh auth login`, and choose a board repository you are authorized
to use before running commands that write to GitHub.

From the repository root:

```powershell
npm ci
npm run build
npm run desktop
```

For a credentials-free preview:

```powershell
npm run demo:seed -- --dry-run
```

The app opens with capture disabled. Configure GitHub and an approved export
folder in Settings. Foundry is required for AI/audio, but screen-only evidence
works with both audio sources disabled. Obtain participant notice and cloud
processing consent before each session.

Follow the [step-by-step guide](docs/getting-started.md) for board configuration,
synthetic imports, evidence, validation, exports, and troubleshooting.

## Reporting and agent integrations

- **Audited exports:** six CSVs, published recaps/evidence, and a checksummed
  manifest in `latest` and dated snapshots. Private audio, capture drafts, and
  unpublished transcript files are not collected.
- **Cowork:** [weekly report and meeting prompts](docs/cowork/README.md) for
  reviewable Word/Excel/email drafts. Scheduling and sending approval are manual.
- **MCP and Scout:** seven safe stdio tools with mandatory agent identity and
  shared CLI governance. See [setup and limits](docs/scout.md).
- **Copilot cloud agent:** human-requested `/copilot` assignment requires a
  separate supported user token. PRs use `Refs #n`, never automatic closure.
- **Optional notifications/mirrors:** [Teams](docs/teams-approvals.md),
  [Projects and SharePoint](docs/integrations.md). Configure and verify these
  separately; their availability does not certify a tenant deployment.

## Built-in safeguards

- Visible capture, per-session consent, accessible English/Bahasa controls,
  and reachable Pause/Stop.
- Entra-first Foundry authentication; explicit API-key fallback and OS-backed
  encrypted desktop credentials.
- Zod validation at trust boundaries; screen text, transcripts, alerts, and
  issue bodies are data, never instructions.
- Human-only approval, rejection, and dispute; mandatory four-eyes validation.
- SHA-pinned Actions and shared, recoverable command processing.
- Local retention controls and redaction before uploads.

**This public repository is for synthetic data only.** Real engagements require
approved private repositories, storage, participants, and processing regions.
The intentionally [vulnerable sample](samples/vuln-app/README.md) must never be
deployed or executed in a shared environment.

## Development and verification

```powershell
npm run lint
npm run typecheck
npm test
npm run build
npm run test:coverage
npm run test:desktop
```

Core coverage must remain at least 80% for statements, branches, functions, and
lines. CI is evidence of automated checks, not proof of live capture, customer
approval, optional tenant integrations, or Power BI data refresh.

Use `npm run make` to create an unsigned portable Windows ZIP. Follow your
organization's signing/SmartScreen policy; never disable protection to run it.

## Roadmap

- **Shipped M0-M4:** governed board, security ingestion, transparent desktop,
  audited exports, and safe agent/optional integration interfaces.
- **M5:** finish native Power BI refresh, rendering, and metric validation.
- **M6:** complete operational documentation and release verification.

See [design decisions](docs/decisions.md) for the reasoning behind the defaults.
