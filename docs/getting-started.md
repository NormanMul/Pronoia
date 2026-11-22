# Getting started with Pronoia

This guide covers the shipped board, CLI, desktop, and export capabilities.
Start with **synthetic data**. Power BI refresh and final production/release
verification remain separate, unfinished work.

Prefer a visual introduction? [Watch the product review and follow the UI walkthrough](https://normanmul.github.io/Pronoia/).
The web page is a static showcase, not a browser version of the workflow application.

## 1. Prepare your workstation

Use Windows for the verified desktop path. Install Node.js 22.17 or later in
the Node 22 line, npm, Git, and GitHub CLI.

```powershell
git clone https://github.com/NormanMul/Pronoia.git
Set-Location .\Pronoia
npm ci
npm run build
gh auth login
```

Use an authorized human account for desktop decisions. Agents must identify
themselves; they never inherit approval rights from a human token.

## 2. Choose your board before writing to GitHub

The default board is `NormanMul/Pronoia`. For your own evaluation, use a
repository you administer or have permission to use. Update `board_repo` in
[`pronoia.config.yml`](../pronoia.config.yml), or replace the placeholder here:

```powershell
$Env:PRONOIA_REPO = 'YOUR_OWNER/YOUR_BOARD'
```

The CLI reads this environment setting; configure the same repository in
Desktop Settings. Verify the target before setup, import, comments, or evidence
publication. Do not accidentally write to the upstream board.

Ensure Pronoia's workflows are enabled and have their documented permissions.
A repository without the command worker cannot provide authoritative transitions.
Initialize labels and available security features:

```powershell
npm run pronoia -- setup
```

This changes repository labels/features where authorized. Optional scanner
features may be unavailable because of permissions or licensing; inspect the
reported result rather than assuming they were enabled.

## 3. Preview, then import a synthetic assessment

Preview without GitHub credentials or writes:

```powershell
npm run demo:seed -- --dry-run
npm run pronoia -- import .\assessments\security-readiness.csv --assessment 'Security Readiness - Contoso' --dry-run --synthetic
```

When the board is configured and you intend to create findings:

```powershell
npm run pronoia -- import .\assessments\security-readiness.csv --assessment 'Security Readiness - Contoso' --synthetic
```

Repeat the same import to check deduplication. Record the created issue numbers;
later examples must target your own synthetic findings.

Other templates cover CVE/code vulnerabilities, firewall policy, and migration
readiness. See [`assessments`](../assessments) and the
[generic CSV template](../assessments/_template.csv).

## 4. Open and connect the desktop

```powershell
npm run desktop
```

In Settings configure:

| Setting                  | Requirement                                                              |
| ------------------------ | ------------------------------------------------------------------------ |
| GitHub repository        | The board selected in step 2                                             |
| GitHub authentication    | `gh auth token`, or an authorized fine-grained PAT in encrypted Settings |
| Export folder            | An approved absolute local/OneDrive path                                 |
| Foundry endpoint         | Approved HTTPS resource/project endpoint; needed for AI/audio            |
| Chat deployment          | A configured vision-capable deployment for screen assistance             |
| Transcription deployment | A supported batch transcription deployment for audio                     |
| Realtime deployment      | Required only when selecting supported realtime transcription            |
| Authentication mode      | Entra ID by default; API-key fallback only when explicitly chosen        |

Publishing needs appropriate Issues write access and Contents write access for
evidence/recaps. Use the minimum required token permissions for the approved
board; branch protection is never bypassed.

For local Entra authentication, run `az login` and confirm access to the chosen
resource. Appropriate Foundry RBAC and deployment availability are required;
being signed in alone does not prove authorization.

Use the names of actual deployments, not guessed model names. Environment
equivalents are in [`.env.example`](../.env.example). Keep keys/tokens out of
source, chat logs, screenshots, and client-side configuration.

With both audio sources disabled, screen-only evidence does not require a model.
Read the [desktop guide](desktop.md) for retention, budgets, shortcuts, and
platform limitations.

## 5. Run a consented synthetic walkthrough

1. Copy the English/Bahasa meeting notice and inform participants.
2. Obtain consent for capture and processing in the approved Foundry region.
3. Select the assessment, findings in scope, and capture source. Confirm the
   public demonstration is synthetic.
4. Start. Listening/Watching indicators are visible; Pause/Private and Stop
   remain reachable.
5. Compare the procedure's expected result with the observed synthetic result.
6. Capture evidence. Redact the image and transcript excerpt, then review before
   uploading. Never publish real customer content to this public repository.
7. Review AI proposals individually: accept, edit, or discard with a reason.
   A checked remediation step or a spoken "OK" does not authorize completion.
8. Stop capture before drafting a recap. Edit and review it before publication.

Raw audio is not stored. Published evidence and reports require their own
approved retention policy; local expiry does not delete public copies.

## 6. Request independent human validation

For a finding you created, post one command on the **first line** of a GitHub
issue comment:

```text
/start
```

After testing and publishing reviewed evidence:

```text
/validate Synthetic test completed. Expected: MFA challenge. Observed: challenge displayed. Reviewed evidence attached.
```

GitHub Actions processes the command and records the audit. Check the result;
posting a comment alone does not prove the transition succeeded.

A different, uninvolved human reviews the procedure, evidence, and trail, then
posts `/approve` or `/reject <reason>`. The approver must differ from the
validation requester, assignees, and linked-PR authors.

- `/block <reason>` records a blocker; `/unblock` restores its previous status.
- A dispute requests review; it is not an automatic dismissal or approval.
- `Validated-by:` may record on-behalf-of attribution, but never replaces the
  actual GitHub actor.
- Do not change status labels, manually close findings, or use PR auto-close
  keywords. Use `Refs #n` in PRs.

[AGENTS.md](../AGENTS.md) is the authoritative governance reference.

## 7. Export and prepare reports

Use Desktop **Export now** after reviewing the destination and local AI
decision log. A OneDrive folder may synchronize automatically.

CLI equivalent, with an approved destination:

```powershell
npm run pronoia -- export --out 'C:\Pronoia\exports'
```

Each managed snapshot contains:

- `findings.csv`, `decisions.csv`, `evidence.csv`, `sessions.csv`,
  `ai-proposals.csv`, and `status-history.csv`.
- Referenced, verified published evidence and session recaps.
- `manifest.json` with generation period, row counts, and SHA-256 hashes.

Use the `latest` folder as the report input; dated snapshots are also written.
Do not edit generated files or separate them from their manifest/assets.
Private audio, draft captures, and unpublished transcript files are not collected.
Local decision logs can contain sensitive reasons: review/redact before sharing.

The [Cowork handoff](cowork/README.md) explains OneDrive, Task Scheduler, and
weekly Word/Excel/email-draft prompts. Every send needs actual human approval;
these files do not automatically install a scheduled task or send email.

## 8. Add optional integrations only when needed

| Capability                    | Configuration guide                   | Important boundary                                            |
| ----------------------------- | ------------------------------------- | ------------------------------------------------------------- |
| Target scanners and AI triage | [Security and AI](security-and-ai.md) | Separate READ credentials; AI replies are proposals           |
| Copilot cloud agent           | [Security and AI](security-and-ai.md) | Separate supported user token; human PR review and validation |
| MCP / Scout                   | [Agent guide](scout.md)               | Build first; mandatory agent marker; no human-only commands   |
| GitHub Projects               | [Integration setup](integrations.md)  | Stage is a mirror; board view and permissions are manual      |
| Teams notifications           | [Teams guide](teams-approvals.md)     | Review cards do not grant approval authority                  |
| SharePoint export upload      | [Integration setup](integrations.md)  | Approved site-scoped identity and storage permissions         |

Verify each in your tenant with synthetic data. Do not treat installed code as
proof of end-to-end integration readiness.

## Troubleshooting

| Symptom                         | What to check                                                                                              |
| ------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| Capture disabled                | Per-session consent, selected source, and active session                                                   |
| GitHub command has no effect    | Correct board, first-line command, collaborator rights, and command workflow result                        |
| Foundry 401/403                 | Sign-in, approved token scope, resource RBAC, and chosen authentication mode                               |
| Deployment not found            | Endpoint and actual deployment names; supported audio protocol                                             |
| Black screen or no system audio | OS/Electron permissions and protected meeting content; test real hardware separately                       |
| Export fails                    | Absolute writable folder, manifest integrity, file conflicts, and available space                          |
| Unsigned Windows warning        | Follow organizational signing/SmartScreen policy; do not disable protection                                |
| Power BI not refreshed          | Native dashboard validation is unfinished; do not claim it passed based on Electron tests or schema checks |

For platform/audio details see [desktop limits](desktop.md#known-limits).
Never execute the [intentionally vulnerable sample](../samples/vuln-app/README.md)
in a shared environment or deploy it.
