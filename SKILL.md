---
name: tolmo
description: |
  Use the Tolmo CLI to query infrastructure graphs, run SQL/Cypher queries,
  proxy requests to connected services (AWS, GitHub, Linear, Sentry, Datadog,
  Drata, Wiz),
  manage code repositories, and create/manage security findings.
---

# tolmo — Cloud Security Platform CLI

## Installation

```bash
# Homebrew (macOS / Linux). Homebrew 6.0.0+ requires trusting third-party taps;
# the fully-qualified name trusts just this formula (or run: brew trust tolmohq/tolmo).
brew tap tolmohq/tolmo https://github.com/tolmohq/tolmo
brew install tolmohq/tolmo/tolmo

# Install script
curl -fsSL https://tolmo.com/install.sh | sh

# install.sh uses a writable user install directory by default on macOS/Linux.
# Set TOLMO_INSTALL_DIR to choose a specific target directory.

# Update the current stable or nightly installation.
tolmo update
```

## Authentication

```bash
tolmo auth login                 # Interactive login (opens browser)
tolmo auth status                # Check current session
tolmo auth logout                # Logout
```

### Environment variables (CI / automation)

| Variable | Description |
|----------|-------------|
| `TOLMO_API_URL` | Backend API base URL (defaults to production) |
| `TOLMO_API_TOKEN` | API token (skips interactive login) |
| `TOLMO_ORG_SLUG` | Organization slug (required with `TOLMO_API_TOKEN`) |

### Named profiles

```bash
tolmo auth login --profile staging --api-url https://api.staging.example.com
tolmo --profile staging sql "SELECT 1"
```

## Global flags

| Flag | Description |
|------|-------------|
| `--org <slug>` | Override the active organization for a single command |
| `--profile <name>` | Use a named profile (default: `TOLMO_PROFILE` env or `default`) |
| `--json` | Output raw JSON (available on most commands) |

## Commands

### SQL queries

```bash
tolmo sql "SELECT id, name FROM organization"
tolmo sql --json "SELECT 1"
```

### Cypher (graph) queries

```bash
tolmo cypher "MATCH (n) RETURN labels(n), count(*)"
tolmo cypher --json "MATCH (n) RETURN n LIMIT 5"

# ALWAYS pass --intent: name the specific question this query should answer
# and how the result will guide your next step, in one short sentence.
# For discovery, say what you need to learn to choose the next checks.
# Avoid "explore the graph", repeating the overall task, or assuming findings.
# Recorded for observability; does not affect query results.
# Only a human typing a one-off interactive query may omit it.
tolmo cypher --intent "Find identity-to-datastore paths so I can choose which access relationships to investigate" \
  "MATCH (i:Identity)-[r:GRAPH_EDGE*1..3]->(d:Datastore) RETURN i.resourceKey, d.resourceKey LIMIT 200"
```

#### Time machine (temporal queries)

Every node and edge has `firstSeenAt` and `lastSeenAt` (epoch ms)
tracking when resources were first discovered and last seen by crawlers.

```bash
# Resources added in the last 7 days
tolmo cypher --intent "List resources added this week to decide which new ones to review" \
  "MATCH (n:GraphNode) WHERE n.firstSeenAt >= (timestamp() - 7*24*60*60*1000) RETURN n.resourceType, n.resourceKey ORDER BY n.firstSeenAt DESC"

# Stale resources not seen in 48 hours
tolmo cypher --intent "Find resources crawlers stopped seeing to check whether they were deleted" \
  "MATCH (n:GraphNode) WHERE n.lastSeenAt < (timestamp() - 48*60*60*1000) RETURN n.resourceType, n.resourceKey LIMIT 50"

# New relationships in the last 24 hours
tolmo cypher --intent "Count relationship types added today to spot unexpected new access" \
  "MATCH ()-[r:GRAPH_EDGE]->() WHERE r.firstSeenAt >= (timestamp() - 24*60*60*1000) RETURN r.type, count(r) AS cnt ORDER BY cnt DESC"
```

### Repository operations

```bash
tolmo code list                  # List repositories
tolmo code list --cloneable      # Only repos available for cloning
tolmo code clone org/repo        # Clone a repository
tolmo code clone all             # Clone all cloneable repositories
tolmo code clone all --yes       # Clone all without confirmation prompt
```

`code clone` accepts multiple input forms (GitHub and GitLab):

```bash
tolmo code clone superset-sh/superset
tolmo code clone github.com/superset-sh/superset
tolmo code clone https://github.com/superset-sh/superset/tree/main/apps/relay
tolmo code clone https://github.com/superset-sh/superset ./relay
tolmo code clone https://gitlab.com/group/subgroup/repo
tolmo code clone group/subgroup/repo --provider gitlab
```

### Query connected services

Credentials are resolved server-side — they never leave the backend.
Use `tolmo query list` to discover available providers for an org.

```bash
tolmo query list                           # List available connected services
tolmo query list --org superset            # List for a different org
```

#### REST and GraphQL providers (direct proxy)

```bash
# GitHub REST (proxied through the backend)
tolmo query github /repos/owner/repo/pulls?state=all
tolmo query github /search/issues?q=type:pr+org:myorg

# Linear (GraphQL)
tolmo query linear '{ viewer { id name } }'
tolmo query linear --file query.graphql

# Sentry (REST)
tolmo query sentry /api/0/organizations/acme/issues/

# PostHog (REST; native logs via LogQL GET, product events via HogQL POST)
tolmo query posthog '/api/projects/12345/logs/loki/api/v1/query_range?query={service_name="api"}%20|=%20"error"&start=2026-11-23T00:00:00Z&end=2026-11-24T00:00:00Z&limit=100'
tolmo query posthog /api/projects/12345/query \
  --method POST \
  --body '{"query":{"kind":"HogQLQuery","query":"SELECT event, timestamp FROM events ORDER BY timestamp DESC LIMIT 100"}}'

# Google Workspace (REST; bounded Admin Reports activity reads)
tolmo query google-workspace '/admin/reports/v1/activity/users/all/applications/login?startTime=2026-11-17T00:00:00Z&endTime=2026-11-18T00:00:00Z&maxResults=100'

# Pipedream (REST; bounded Connect current-state reads)
tolmo query pipedream '/v1/connect/projects/proj_abc123'
tolmo query pipedream '/v1/connect/proj_abc123/users?limit=100'

# Neon (REST; bounded database current-state reads)
tolmo query neon '/projects?limit=100'
tolmo query neon '/projects/proj-demo/branches/br-main/roles'

# Datadog (REST)
tolmo query datadog /api/v1/monitors

# GCP (REST; Cloud Logging audit reads use one allowlisted read-only POST)
tolmo query gcp '/cloudresourcemanager.googleapis.com/v1/projects?pageSize=1'
tolmo query gcp /logging.googleapis.com/v2/entries:list \
  --method POST \
  --body '{"resourceNames":["projects/demo"],"filter":"protoPayload.methodName=\"google.cloud.secretmanager.v1.SecretManagerService.AccessSecretVersion\" AND timestamp >= \"2026-11-17T00:00:00Z\" AND timestamp <= \"2026-11-17T00:15:00Z\"","pageSize":5}'

# Drata (REST, read-only; paths are relative to /public/v2)
tolmo query drata /company
tolmo query drata '/workspaces?size=100&includeTotalCount=true'

# HackerOne (REST, read-only; paths are relative to /v1).
# /reports requires filter[program][] or inbox_ids. Closed states the crawl
# does not store: resolved, informative, duplicate, spam, not-applicable.
# Keep page[size] modest — responses over 1MB are truncated.
tolmo query hackerone '/me/programs?page[size]=100'
tolmo query hackerone '/reports?filter[program][]=HANDLE&filter[state][]=resolved&filter[state][]=informative&filter[state][]=duplicate&filter[state][]=spam&filter[state][]=not-applicable&page[size]=25'

# Wiz (GraphQL, read-only)
tolmo query wiz --file query.graphql
```

When an org has multiple integrations for the same provider, pass
`--integration <id>` to disambiguate (IDs are shown by `query list`).

REST calls are GET by default. `--method POST` is available only for backend
allowlisted read-only endpoints. `--body '<json object>'` and
`--body-file <path>` are mutually exclusive and are rejected on GET requests.
For GCP Cloud Logging, keep `resourceNames` to one scope, include RFC3339 lower
and upper timestamp comparisons in `filter`, and set `pageSize` to 100 or less.

#### Ask Annie (Anyshift)

Annie is Anyshift's AI SRE. `tolmo annie` asks her through the org's
Anyshift integration; the access token stays in the backend. Each question
gets an opaque ask id (`an_…`) to wait on or check later.

```bash
tolmo annie ask "why is checkout slow?"          # waits; steps on stderr, answer on stdout
tolmo annie ask --rca "why are DB connections exhausted?"   # root-cause analysis
tolmo annie ask --detach "audit IAM changes"     # prints the ask id and returns
tolmo annie wait <ask-id> [--timeout 10m]        # block until answered
tolmo annie show <ask-id> [--steps] [--json]     # status + answer so far
tolmo annie ask --continue <ask-id> "follow-up"  # same conversation
```

Exit codes: 0 answered, 2 still running, 3 Annie failed, 4 no usable
Anyshift integration (none, several without `--integration`, or token
rejected).

#### GitHub CLI passthrough (`tolmo query -- gh ...`)

Runs the local `gh` CLI with a short-lived token injected by the backend
via a Unix socket proxy. This gives you the full `gh` CLI feature set
(pagination, `--jq`, `--template`, etc.) using the org's GitHub App
credentials. The `--` separator is **required** so that `gh` flags pass
through unchanged.

```bash
# List repos
tolmo query -- gh repo list myorg --limit 50

# Search PRs (full gh api syntax)
tolmo query -- gh api search/issues -f "q=type:pr org:myorg created:2026-01-01..2026-03-01" -f per_page=100

# Issues with pagination
tolmo query -- gh issue list --repo myorg/myrepo --state open --json number,title

# Use a different org's credentials
tolmo query --org superset -- gh api /repos/superset-sh/superset/pulls?state=all&per_page=5

# Disambiguate when multiple GitHub integrations exist
tolmo query --integration <id> -- gh repo list
```

#### AWS CLI passthrough (`tolmo query -- aws ...`)

Uses the local AWS CLI with requests proxied through the backend for
credential injection. The `--` separator is **required**.

```bash
tolmo query -- aws ec2 describe-instances
tolmo query -- aws s3 ls
tolmo query -- aws iam list-roles --region us-east-1
tolmo query --org klarify -- aws ec2 describe-security-groups --region ca-central-1
```

### Threat model artifacts

```bash
tolmo threat-model list                    # List pipeline runs
tolmo threat-model get                     # Download latest run
tolmo threat-model get --run <scanId>      # Download specific run
tolmo threat-model get --step vuln-qualif  # Download single step
```

### Findings

Manage security findings for the current organization. `findings list` is
the unified org list (Tolmo-authored and third-party scanner rows). Findings
have a severity (`critical`|`high`|`medium`|`low`|`info`), an origin
(`tolmo` or a provider), a lifecycle state, and a status
(`open`|`in_review`|`closed`|`acknowledged`|`false_positive`). Tolmo-authored
rows also have a visibility (`draft`|`published`).

Finding IDs support prefix matching — the short IDs shown by `list`
(first 8 chars) work in all commands. `findings list` returns published
and scanner rows by default; pass `--drafts-only` when you need only
in-flight draft findings, or the deprecated `--include drafts` alias to
keep drafts in addition to the published list.

`findings list` prints at most `--limit` rows (default 200), page by page as
they arrive, and says on stderr when more match. An org can hold millions of
scanner rows, so filter instead of paging: `--origin tolmo` keeps
Tolmo-authored findings only, and `--severity` takes a CSV. Pass `--all` only
when you really need every row. `--json` prints a JSON array, `--ndjson` one
item per line.

> **Formatting the description body:** the markdown passed to
> `--description` / `--description-file` (and edited via
> `findings update`) is what dev/CTO customers actually read. Keep it
> concise, evidence-backed, and specific about the affected resource,
> impact, and next action. Before writing or editing that body, load the
> **`tolmo-finding-format`** skill (installed alongside this one by
> `tolmo skill install`) for the required structure and checklist.

#### Author a finding as a document (pentesters and admins)

A pentester or admin authors a finding as one **finding document**: pull it,
edit it, push it, submit it for publication. The document holds everything the finding page
shows (summary, proof-of-concept steps, root cause, fix, CVSS) whatever the storage
layout underneath, so never reconstruct a finding from `get` / `update`.

```bash
tolmo findings pull TL-BAKIRO              # ./TL-BAKIRO/ (or -o finding.yaml)
tolmo findings validate ./TL-BAKIRO        # dry run: issues and warnings, nothing written
tolmo findings push ./TL-BAKIRO            # save; new ids and the new revision are written back
tolmo findings submit TL-BAKIRO            # Tolmo replays the exploits, publishes once one reproduces
tolmo findings submission TL-BAKIRO        # none / checking / not_reproduced / published
tolmo findings attachments upload TL-BAKIRO ./repro.sh --kind repro-script \
  --exploit <exploit id> --invocation "TOKEN=<OPERATOR_TOKEN> bash repro.sh" \
  --placeholder OPERATOR_TOKEN="A seller operator session token"
tolmo findings attachments update TL-BAKIRO <attachment id> \
  --invocation "…" --placeholder …         # change how a script runs, keep the file
```

- Push a document without an `id` to create a new draft.
- **Submit, don't publish.** `submit` needs what publishing needs (a title,
  at least one exploit and a prerequisite, below), then Tolmo replays each exploit and publishes
  the finding, exploited, as you once one reproduces; a check that does not
  reproduce leaves it a draft. Only when the person asks to skip the check,
  use `publish`, which publishes at once and vouches for the finding in their
  name: pass their own words on why as `--reason`, and `--state` when they
  publish it as `defense_in_depth` or `not_exploitable` (default `exploited`).
- **Ids come from the server only.** Never type, invent or copy an exploit id:
  a push naming an exploit that is not a live exploit of this finding is
  refused. Leave `id` out to create an exploit; use `retireExploits` to
  remove one. Leaving an exploit out of the document keeps it.
- A push is refused when the finding changed since it was pulled
  (`revision`): pull again and reapply the edits.
- **Read a draft back with `findings get --draft`** (or `pull`), never plain
  `get`: `get` reads published findings only and refuses a draft. An exploit
  you edited on a draft is unproven until the submit replays it, so only the
  draft view shows it.
- Steps carry `title`, `summary`, `important` and markdown details. Put
  requests in ` ```http-exchange ` fences (request, `===`, response) and
  write secrets as `<UPPER_SNAKE>` placeholders.
- A finding in the legacy markdown format (what `findings create` makes) is
  never published, by `submit`, `publish` or `update --visibility published`:
  convert it first. It is pulled as a v1 draft with warnings; the first push
  converts it. Rewrite the derived steps (their
  titles are cut from the old text) from the old Proof of Concept. The old
  Recommendation lands in `fix/short.md` (Immediate correction) and
  `fix/long.md` (Permanent correction), or wholly in `fix/short.md`: review
  it and split it into the four horizons. The code analysis is not
  converted: write the root cause as `rca/` steps (see
  `tolmo-finding-format`). Once a finding is v1,
  `findings update --description` is refused: edit its document instead.
- A finding in another org needs `--org <slug>`.

The folder (`tolmo findings pull --help` has the full layout):

```
TL-BAKIRO/
  finding.yaml       title, severity, category, modusOperandi, rcaSource, cvss, ids
  summary.md         2-3 sentences, consequence first
  rca/NN-<claim>.md  root-cause steps: frontmatter title / summary, body = code citations
  fix/mitigation.md  fix/short.md  fix/long.md  fix/tests.md   (each optional)
  exploits/<n>/      exploit.yaml + NN-<slug>.md proof-of-concept steps
```

**CVSS and the prerequisite (`cvss` in `finding.yaml`).** Each live score is

```yaml
cvss:
  - vector: CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N
    rationales: {AV: …, PR: …}           # one sentence per metric
    guessedPrerequisite: credentials_required
    guessedPrerequisiteRationale: Needs any seller operator account, which self-signup gives.
```

`guessedPrerequisite` is **required**: what an attacker must already have for
the exploit to work. Publishing and submitting are refused until a live score
sets it, unless a replay already proved it. A value pushed under your own
login is what the finding displays, over anything a replay found. Choosing it
is a step of scoring (the `cvss` skill), one value of this closed list:

| Value | Shown as | Meaning |
| --- | --- | --- |
| `no_precondition_needed` | Nothing | Anyone on the internet, with no account of any kind. |
| `credentials_required` | A user account | Any account in the app, whether self-signup, invited or provided. |
| `admin_credentials_required` | An admin account | An administrator or other privileged role in the app. |
| `code_access` | Source code access | Read or write access to the organization's source code. |
| `cloud_access` | Cloud or internal tool access | An identity in the organization's cloud or internal tools: AWS or GCP IAM, Datadog, Tailscale, CI. |
| `network_position` | Internal network access | A position inside the organization's network or a foothold on its servers: VPN, in-cluster pod, host shell. |

- **Pick the most demanding one the exploit cannot do without.**
- **An account is an account:** a self-signup account is still
  `credentials_required`.
- **What the finding itself exposes is not a prerequisite:** a key leaked by
  an unauthenticated endpoint or a public bundle is reached with
  `no_precondition_needed`; a secret only readable in the private repository
  is `code_access`.
- **Not prerequisites:** a victim's action (that is `UI`) and the
  configuration you observed.
- `guessedPrerequisiteRationale` is one sentence naming what must be held and
  the evidence. Keep the two together, as `pull` writes them: leaving
  `guessedPrerequisite` out keeps both stored values, but a
  `guessedPrerequisite` without its rationale clears the stored rationale, and
  `""` clears both.
  `push` refuses a value off the list before sending anything.

**Root cause (`rca/`).** The root cause is a numbered chain of reasoning
from the entry point to the flaw: one file per step, `rca/NN-<slug>.md`,
read in file-name order. No file in `rca/` means no root cause.

- `rcaSource: {repo, commit}` in `finding.yaml` (`rca.source` in a single
  file) is the default repository (`owner/name`, as `tolmo code list` shows
  it) and the full commit SHA every snippet was read at.
- **One claim per step.** The frontmatter `title` is the claim, as a
  sentence ("The invitation handler takes the role from the request"); the
  `summary` is one or two sentences on why it holds.
- The body is the step's **code citations**, in order. Each citation is its
  markdown (what this code shows, in the step's reasoning), then one fenced
  block whose info string carries `file=` (path from the repository root,
  required), `lines=` (as displayed, containing the snippet), `role=`, and
  `repo=` + `commit=` only for code read in another repository or at another
  commit. Quote a value with spaces: `lines="74-84, 277-283"`. A citation may
  have no markdown (just the fence); a step may have no citation (an empty
  body).
- **Roles.** `vulnerable`: where the flaw is. `fix`: where the change goes.
  `reference`: code read for comparison, for example the route that already
  has the right check.
- **The snippet** is the few lines that prove the claim, copied verbatim at
  the commit: not the whole function. When it contains ```` ``` ````, use a
  longer fence (```` ```` ````). A fence without `file=` (or an indented
  one) is ordinary markdown, part of the next citation's text.
- **The impacted-file list is derived from the citations**, never written
  by hand: cite every file you mention.
- **`[[step:N]]`** in a summary or a citation's text cites step N
  (1-based). It is checked on push: a number with no step is refused.
- Text after the last citation is refused: it goes in a citation's
  markdown or in the summary.

`rca/01-the-invitation-handler-takes-the-role-from-the-request.md`:

````markdown
---
title: The invitation handler takes the role from the request
summary: InviteUserUseCase copies the role from the request body into the invitation. Nothing compares it with the caller's own role.
---
The role comes from the body and is saved unchanged.

```kotlin file=user/InviteUserUseCase.kt lines=79-82 role=vulnerable
val role = request.role
val invitation = Invitation(email = request.email, role = role)
invitationRepository.save(invitation)
```

The user-update route already checks the role. The invitation route needs
the same call, before the save.

```kotlin file=user/UpdateUserUseCase.kt lines=41-43 role=reference
requireRole(caller, atLeast = target.role)
```
````

`rca/02-the-gateway-forwards-the-role-unchanged.md`, citing code in another
repository:

````markdown
---
title: The gateway forwards the role unchanged
summary: The API gateway passes the body through, so the handler in [[step:1]] is the only place the role could be checked.
---
```typescript file=src/routes/invitations.ts lines=12-14 role=reference repo=acme/api-gateway commit=9b8a7c6d5e4f3a2b1c0d9e8f7a6b5c4d3e2f1a0b
router.post('/invitations', (req, res) =>
  proxy(req.body, res));
```
````

**Fix (`fix/`).** One markdown file per horizon; leave a file out when it has
nothing to say (no file at all means no fix):

- `fix/mitigation.md`: what reduces exposure now, before the fix ships (a
  feature flag, a WAF rule, a revoked key). Put the clean-up of what the
  flaw already let through under a `### Clean up …` heading
  (`### Clean up invitations created with role 0`).
- `fix/short.md`: the code changes. One `- [ ]` task item per change, with
  an indented paragraph below it as its note (where, and how).
- `fix/long.md`: what keeps the class of bug from coming back (a shared
  guard, a lint rule, a default-deny policy).
- `fix/tests.md`: the regression cases that prove the fix, as a list.

The fix files are GFM: task items (`- [ ] text`, the indented paragraphs
after it being its note) and alerts (`> [!NOTE]`, `> [!WARNING]`). The
checkboxes are display only: a ticked `[x]` still reads as open.

`fix/short.md`:

```markdown
- [ ] Check the caller's role before saving the invitation.

  In `InviteUserUseCase`, call `requireRole(caller, atLeast = request.role)`
  before `invitationRepository.save`, as `UpdateUserUseCase` does.

- [ ] Refuse role 0 from any caller that is not an administrator.

  Return 403, not 400, so that a client cannot tell a forbidden role from a
  malformed request.

> [!NOTE]
> Invitations already created with role 0 stay valid after the fix: see the
> clean-up in the mitigation.
```

**Warnings.** `validate` and `push` warn, without refusing, when the
document has no root cause (`rca`) or no short-term fix (`fix.short`):
write both unless you have a reason not to.

```bash
# List findings (unified list; opt in to drafts)
tolmo findings list
tolmo findings list --origin tolmo --scope open
tolmo findings list --status open --severity critical,high --origin wiz
tolmo findings list --origin wiz --all --ndjson
tolmo findings list --drafts-only --json

# Show a single finding: header, CVSS, assets (repositories, services,
# domains, environments), then the v1 summary / root cause / fix (or the
# stored body of a legacy or scanner finding)
tolmo findings get <findingId>
# The full detail as JSON (state, recordOrigin, metas, cvss, contentV1,
# assessment reports, ...)
tolmo findings get <findingId> --json
# ... plus the provider's raw payload, left out by default
tolmo findings get <findingId> --json --raw
# The finding's full report as markdown, the best input for an LLM. The Proof
# of concept is included only for a person's login, never an org API token.
tolmo findings get <findingId> --format md
# get reads PUBLISHED findings, with the exploits that are proof. A draft is
# refused: read it with --draft, the editor's view (the document `findings
# pull` downloads), every live exploit included, proven or not. YAML, or JSON
# with --json.
tolmo findings get <findingId> --draft
tolmo findings get <findingId> --draft --json

# Create a finding. Exactly ONE resource flag is required — --resource-name —
# and only when you authenticate as a human (user token / `tolmo auth login`)
# and pass no --target-url: the backend rejects a manual finding anchored to
# nothing. A finding you REPORT in your own product is exempt (the server
# attributes it to you, not to Tolmo), so --target-url alone is enough there.
# This is the whole minimal invocation:
tolmo findings create \
  --title "Exposed S3 bucket" \
  --severity high \
  --resource-name my-bucket \
  --description "Markdown description here"

# The other resource flags are OPTIONAL and independent of each other. Add
# --resource-key to tie the finding to its graph node (what the remediation
# agent anchors on), and --resource-type / --resource-arn when you have them:
tolmo findings create \
  --title "Exposed S3 bucket" \
  --severity high \
  --resource-name my-bucket \
  --resource-key arn:aws:s3:::my-bucket \
  --resource-type S3Bucket \
  --description "Markdown description here"

# A web finding. --resource-name is WHAT is affected; --target-url is the exact
# live endpoint verification re-probes. They are usually different strings: the
# resource is the asset, the target is the one address that reproduces the bug.
# Only --target-url has to be probe-able, so cloud/IAM/policy findings simply
# leave it unset.
tolmo findings create \
  --title "Unauthenticated export endpoint" \
  --severity critical \
  --resource-name api.example.com \
  --target-url https://api.example.com/v2/exports?format=csv \
  --description-file ./finding.md

# Set the vulnerability type with --category, NOT a "[Type] " title prefix.
# Customers see it as the finding's type badge. Use a slug: xss, sqli,
# injection-other, ssrf, xxe, idor, broken-access-control,
# missing-authentication, auth-bypass, auth, jwt, session, secret-exposure,
# info-leak, open-redirect, csrf, ssti, rce, path-traversal, file-upload,
# deserialization, race-condition, crypto, security-headers, cloud-misconfig,
# subdomain-takeover, iam-privesc, supply-chain, dos, logging, misc.
# `supply-chain` is a CI/CD, build or release compromise path. A dependency
# version inside an advisory's range is a scanner's result, not a finding to
# file: file the impact you demonstrated through it instead. Common aliases
# ("bola", "sql-injection") are stored as their slug; any other value is
# rejected with 400 and the list. `tolmo findings create --help` prints it.
tolmo findings create \
  --title "Any user can read another tenant's invoices" \
  --severity high \
  --category idor \
  --resource-name api.example.com \
  --target-url https://api.example.com/v2/invoices/42 \
  --description-file ./finding.md

# Create with description from a file (or '-' for stdin). --source-name labels
# the finding's origin (default "Tolmo"); set it to the engagement.
tolmo findings create \
  --title "IAM role misconfiguration" \
  --severity critical \
  --resource-name "arn:aws:iam::123456789012:role/ci-deploy" \
  --description-file ./finding.md \
  --source-name "Pentest Q3 2026" \
  --status open

# Record the internal modus operandi (how the finding was produced). Internal
# Tolmo-side triage narrative — never shown to the customer; readable only
# through admin tooling. Requires a super-admin or pentester (a non-privileged
# org token is rejected with 403). MANDATORY when a pentester creates a finding
# — a pentester create that omits it fails with 400; super-admins are exempt.
# Editable ad-hoc later via `findings update --modus-operandi`. Also accepts
# --modus-operandi-file <path> ('-' for stdin).
tolmo findings create \
  --title "IAM role misconfiguration" \
  --severity critical \
  --resource-name "arn:aws:iam::123456789012:role/ci-deploy" \
  --description-file ./finding.md \
  --modus-operandi "Assumed the CI role via the unscoped trust policy, then enumerated attached policies."

# Update authoring fields (only specified flags are changed; status uses the
# dedicated `findings status` command below)
tolmo findings update <findingId> --severity critical
tolmo findings update <findingId> --description-file ./updated.md
tolmo findings update <findingId> --source-name "Pentest Q3 2026"
tolmo findings update <findingId> --category idor   # --category '' clears it
tolmo findings update <findingId> --modus-operandi "Re-confirmed via the CI role after the Q3 key rotation."

# Transition status (dedicated endpoint — only changes status).
# Scanner rows (GitHub and the rest) close in Tolmo only: the server writes
# the provider status and does not call GitHub. A later scan that still
# reports the alert reopens it. `canceled` is refused for those rows.
tolmo findings status <findingId> in_review
tolmo findings status <findingId> closed \
  --justification "Remediated in production and verified by a follow-up scan."
tolmo findings status <findingId> closed \
  --justification-file ./closure-note.md
tolmo findings status <findingId> acknowledged
# --justification also applies to false_positive (stored as falsePositiveReason)
tolmo findings status <findingId> false_positive \
  --justification "Scanner matched a test fixture, not the production config."

# View status change audit trail
tolmo findings history <findingId>

# Link a ticket that already exists, in any tracker. It syncs when its URL is
# in a connected Linear/Jira/Fibery workspace; otherwise it is a plain link.
tolmo findings tickets link <findingId> https://linear.app/acme/issue/SEC-12
tolmo findings tickets link <findingId> https://tickets.example.com/view/881 \
  --identifier INC-881

# Remove a ticket link (by URL, key or link id); the ticket stays in its tracker
tolmo findings tickets unlink <findingId> SEC-12

# Manage private evidence attachments (text, images, video, or other files)
tolmo findings attachments list <findingId>
tolmo findings attachments list <findingId> --json
tolmo findings attachments upload <findingId> ./evidence.png
tolmo findings attachments upload <findingId> ./poc.png --title "Reflected XSS PoC"
tolmo findings attachments download <findingId> <attachmentId>
tolmo findings attachments download <findingId> <attachmentId> \
  --output ./evidence.png --force
tolmo findings attachments delete <findingId> <attachmentId> --yes

# Working papers: internal material behind a finding (Burp projects, HARs,
# terminal logs, notes), never shown to the customer. Pentesters and Tolmo
# admins only (the backend refuses anyone else); listed in --help only when
# TOLMO_PENTESTER is set. Files up to
# 50 GB. ALWAYS pass --note: what the file is and why it was kept.
tolmo findings working-papers upload <findingId> ./session.burp \
  --note "Burp project for the invite IDOR, admin and member sessions"
tolmo findings working-papers list <findingId>
tolmo findings working-papers download <findingId> <workingPaperId>
# Deleting should be rare: only when the pentester asks. Only the paper's
# uploader (or a Tolmo admin) may. It asks to type the file name; --yes skips
# that and is the only way without a terminal.
tolmo findings working-papers delete <findingId> <workingPaperId>

# Pentester review (hidden from --help the same way, pentesters and Tolmo admins
# only, never shown to the customer): an internal comment thread and the
# duplicate link, as in the app's "Pentester review" card.
tolmo findings comments list <findingId>
tolmo findings comments add <findingId> "False positive: only reachable over the VPN"
tolmo findings comments add <findingId> --body-file notes.md
tolmo findings comments delete <findingId> <commentId>   # your own only
tolmo findings duplicate candidates <findingId> --query "workspace logo"
tolmo findings duplicate set <findingId> <originalFindingId>
tolmo findings duplicate get <findingId>
tolmo findings duplicate clear <findingId>

# Delete (requires --yes)
tolmo findings delete <findingId> --yes
```

`create` prints a shareable app URL for the finding, and `get` / `list --json`
include it as the `url` field — link a customer straight to the finding page
with it.

`findings update` authorization: a super-admin may edit any finding; a human
pentester may edit findings throughout their granted org, regardless of creator
or visibility. Status still uses `findings status`; `--source-name` stays
super-admin-only. Edits keep the original creator and record the editing actor.
Use pull/push for v1 or scanner report content; scanner-owned fields stay protected.
Granted pentesters may also unpublish other authors' Tolmo findings in that org.

Finding attachments are sensitive evidence. They may be any regular file up
to 250 MiB and are streamed only through Tolmo's authenticated API; no public
object URL is returned. `--title` is optional at upload; when set, it becomes
the primary label reviewers see next to the file name in the app. Attachment
commands require an interactive user token for an organization member, an
explicitly granted pentester, or a Tolmo admin.
Machine organization tokens are rejected by the CLI evidence commands. These
commands target Tolmo-authored findings. A scoped pentester can manage other
humans' uploads in the granted org, including departed pentesters' uploads.
Deletion excludes agent/provider uploads and files with active public links,
even for the human uploader; revoke the link first through the existing sharing
permissions. Ordinary members still need uploader ownership to delete;
super-admins retain their override. Finding targets accept UUIDs, case-insensitive
display IDs, or unique UUID prefixes; attachment IDs accept unique prefixes.
Downloads default to the stored filename,
reduce implicit names to a safe basename, refuse to overwrite existing files
without `--force`, and create files with owner-only permissions (`0600`). With
`--force`, the CLI replaces the destination only after the download completes,
so a failed request cannot truncate existing evidence.

#### Findings field reference

| Flag | Values | Default | Notes |
|------|--------|---------|-------|
| `--title` | any string (max 512) | — | Required on create |
| `--severity` | `critical` `high` `medium` `low` `info` | — | Required on create |
| `--description` | markdown string | `""` | Mutually exclusive with `--description-file` |
| `--description-file` | file path or `-` for stdin | — | Mutually exclusive with `--description` |
| `--source-name` | any string (max 256) | `Tolmo` | Create/update. Origin label for the finding (e.g. `"Pentest Q3 2026"`, `"HackerOne"`); shown as `Source:` in `get` |
| `--modus-operandi` | text | — | Create/update. Internal Tolmo-side notes on how the finding was produced; never shown to the customer; requires super-admin/pentester (non-privileged token → 403). Mandatory when a pentester creates (omitting it → 400); super-admins exempt. Mutually exclusive with `--modus-operandi-file` |
| `--modus-operandi-file` | file path or `-` for stdin | — | Create/update; mutually exclusive with `--modus-operandi` |
| `--include` | `drafts` | — | List-only; returns draft findings alongside published findings |
| `--visibility` | `draft` `published` | `draft` | Create/update-only; controls the finding publication state. `create` always makes a Tolmo finding a draft: submit or publish it afterwards. A legacy (markdown) finding, which `create` makes, is never published: convert it to v1 first |
| `--status` | `open` `in_review` `closed` `acknowledged` `false_positive` | `open` | Create and `findings status` only; generic `findings update` does not accept lifecycle changes |

### Upload third-party findings

Import consolidated DeepSec/Codex Security reports through the same `findings`
command used for Tolmo-authored findings. `--provider` identifies who produced
the findings; `--source` is the stable idempotency namespace for that feed.

```bash
# Import a consolidated DeepSec/Codex Security Markdown report. Reusing the
# same provider, source, and USR-* IDs refreshes those rows idempotently.
tolmo findings upload ./security-scan-unified-report.md \
  --provider code-security \
  --source repo-1-security-scans
```

The command preserves detailed Markdown, scanner severity, confidence,
locations, source IDs, and provenance records. It batches large reports and
reports partial progress if a later batch fails. `--status` defaults to `open`,
`--kind` defaults to `code_security`, and `--json` emits the full upload
summary.

### Datadog monitors (managed by the platform)

The `monitor` subcommand manages Datadog monitors that the platform owns
on behalf of the org. The backend decrypts the org's Datadog credentials
from the CloudAccount + KMS envelope — the CLI never sees them. Every
monitor created here is stamped with the `managed-by:tolmo` tag, and
update/delete refuse with HTTP 403 on any monitor that does not carry
that tag.

```bash
# Discover what we already manage
tolmo monitor list --tag managed-by:tolmo --json
tolmo monitor get 12345 --json

# Create from a JSON spec (stdin or file). Backend always adds
# `managed-by:tolmo` to the tags before forwarding to Datadog.
tolmo monitor create -f /tmp/cpu-spec.json
cat spec.json | tolmo monitor create -f -

# Update / delete: refused unless the live monitor already carries
# `managed-by:tolmo`. The CLI surfaces the refusal with a clear message.
tolmo monitor update 12345 -f /tmp/patch.json
tolmo monitor delete 12345

# Disambiguate when the org has multiple Datadog integrations
tolmo monitor list --integration <integration-id>
```

### Website data

```bash
tolmo website list               # List crawled domains
tolmo website scans              # List scan history
```

### Domain inventory

Canonical customer hostnames from `domain_inventory` (not crawled websites).

```bash
tolmo domains list
tolmo domains list --q api --lifecycle current --dns resolved
tolmo domains list --source cert_spotter --limit 100 --json
tolmo domains list --page 2 --limit 50
```

### Vulnerabilities (CVEs)

Known vulnerabilities in the packages of the org's repositories. Any id of an
advisory (CVE, GHSA, distro id) resolves to one canonical id. Lists are
ordered most severe first (then CVSS score), then KEV, then EPSS. With
`--json`, `internetFacing` is an approximation from the graph: `true` when an
app built from an affected repository is internet-facing, which does NOT mean
the vulnerable package is reachable; `false` and `null` (unknown) say nothing.

```bash
tolmo vulns list                                   # one row per vulnerability
tolmo vulns list --severity critical,high --kev    # --kev=false: only non-KEV
tolmo vulns list --min-epss 0.5 --deployed yes,unknown
tolmo vulns list --ecosystem npm -q lodash         # OSV spelling: npm, PyPI, Go, Maven
tolmo vulns get CVE-2021-44228                     # detail + affected resources, versions, fix
tolmo vulns get GHSA-jfh8-c2jp-5v3q --json
tolmo vulns resource github:repo/acme/storefront   # same as: list --resource <key>
```

### Red Agent test accounts

The accounts the Red Agent signs in with, same as the Red page. Secrets go in
by file or stdin, never as a flag value, and are never printed back.

```bash
tolmo red-agent accounts list
tolmo red-agent accounts get <id>
printf '%s' "$PW" | tolmo red-agent accounts create --kind password \
  --username qa@acme.com --role admin --privileged --domain app.acme.com \
  --secret-file -
tolmo red-agent accounts create --file accounts.json   # object or array of API bodies
tolmo red-agent accounts update <id> --role member --notes "rotated weekly"
tolmo red-agent accounts delete <id>
```

### Email (pentester mailbox)

For pentesters, the platform provisions per-engagement email aliases
(`<name>@its-me-tolmo.com`) and stores the mail they receive. It is forwarded
to your real address only for the engagements where you turn forwarding on.
These commands let you view those aliases and read the mail without leaving
the terminal. Everything is scoped to your own account. The command is
hidden from `--help` unless you signed in as a pentester or super-admin, but it
always operates on your own mail.

```bash
tolmo email aliases              # List your alias addresses and where each forwards
tolmo email aliases --json

tolmo email forwarding on        # Forward the selected org's mail to your email
tolmo email forwarding off       # Stop forwarding it

tolmo email list                 # List inbound emails (newest first)
tolmo email list --alias <id>    # Only mail for one alias
tolmo email list --org <slug>    # Only mail for one organization
tolmo email list --limit 50 --json

tolmo email read <message-id>    # Print the email body (plain text)
tolmo email read <message-id> --html   # Print the raw HTML body instead
tolmo email read <message-id> --json
```

You can also browse mail interactively in the TUI (`tolmo` with no args): the
**Email** sidebar entry lists messages and opens each one's body.

### Out-of-band callbacks (OAST sink)

Your org owns a public callback zone, `<org-label>.sink.its-me-tolmo.com`. Every
DNS query and HTTP(S) request to any name under it is recorded — nothing to
register. Use it to prove blind SSRF, blind XSS, XXE, OOB RCE/SQLi, Log4Shell/
JNDI (LDAP on 389) and mail-based flows (SMTP on 25: mail to anyone@<name>.<zone>).
The commands work for any org member; they are listed in `--help` only when
`TOLMO_PENTESTER` is set.

```bash
tolmo oast info                                   # org zone + sink IPs
tolmo oast url pb-ssrf-1                          # https://pb-ssrf-1.<org zone>/ (+ http, dns)
tolmo oast interactions --name pb-ssrf-1 --follow # method, path, headers, body, source IP
tolmo oast interactions --match /steal --since 1h --json

# Pin DNS answers for a name (private addresses allowed; authoritative per name)
tolmo oast dns set mcp --a 203.0.113.7 --a 10.0.0.1
tolmo oast dns set rebind --a 203.0.113.7 --ttl 0
tolmo oast dns set mail --mx '10 mx.example.com'          # also --srv, --caa
tolmo oast dns ls; tolmo oast dns rm mcp

# Serve a fixed response on every path of a name (e.g. a PoC JSON, or a 302 hop)
tolmo oast response set mcp --body-file poc.json --content-type application/json
tolmo oast response set hop --status 302 --header 'Location: http://169.254.169.254/' --body ''
tolmo oast response ls; tolmo oast response rm mcp
```

HTTPS (publicly trusted certificate) covers one label below the org zone;
deeper names work over HTTP and DNS. Changes reach the sink within ~10s and
expire after 7 days (`--expires-in`). History is also in SQL: `oast_interactions`.

### Organization management

```bash
tolmo org list                   # List organizations
tolmo org switch <slug>          # Switch active organization
tolmo org egress-ips --json      # Attribute Tolmo integration and pentest source IPs
```

### Skill management

`tolmo skill install` installs the Tolmo CLI skill — this file, covering the
CLI surface (queries, repos, findings, threat-model, integrations) — into the
user-level Claude / agent skill directories, together with two companion
skills: `tolmo-finding-format` (how to write a finding body) and `pq-posture`
(a read-only post-quantum cryptography review of your org).

Each skill is written to `~/.claude/skills/<name>/` and
`~/.agents/skills/<name>/`.

```bash
tolmo skill install              # Install or update the skills
tolmo skill status               # Check installation state
```

## Rules for automation

- Always use `--json` for machine-readable output when parsing results
  programmatically.
- Use `--org <slug>` to override the active organization for a single command.
- Use environment variables (`TOLMO_API_TOKEN`, `TOLMO_ORG_SLUG`) in CI/CD
  pipelines instead of interactive login.
- All `query` subcommands proxy through the backend — providers are discovered
  dynamically, so new backend adapters work without a CLI update.
- For `query -- gh` and `query -- aws`, the `--` separator is mandatory.
  Without it, cobra strips unknown flags (like `--region`, `--repo`) before
  they reach the underlying CLI.
