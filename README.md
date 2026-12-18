# tolmo

Command-line interface for interacting with Tolmo.

## Installation

### Homebrew (macOS / Linux)

```bash
brew tap tolmohq/tolmo https://github.com/tolmohq/tolmo
brew install tolmohq/tolmo/tolmo
```

Homebrew 6.0.0+ requires third-party taps to be trusted before it will load
their formulae. Installing the fully-qualified `tolmohq/tolmo/tolmo` name
trusts just this formula, so no extra step is needed. To trust the whole tap
instead (e.g. for `brew upgrade`), run `brew trust tolmohq/tolmo`.

The Homebrew formula installs the CLI only. It does not modify Claude Code or
other coding-agent directories during `brew install`.

Install the Tolmo skills (`tolmo`, `tolmo-finding-format`, `pq-posture`)
explicitly when you want them:

```bash
tolmo skill install
tolmo skill status
```

Nightly builds:

```bash
brew install tolmohq/tolmo/tolmo-nightly
```

### Install script (macOS / Linux)

```bash
curl -fsSL https://tolmo.com/install.sh | sh
```

The install script uses a writable user install directory when
`/usr/local/bin` is not writable, so the default macOS/Linux flow does not
require sudo. Set `TOLMO_INSTALL_DIR` to choose a different target directory.

For nightly builds:

```bash
curl -fsSL https://tolmo.com/install.sh | sh -s -- --nightly
```

### Debian / Ubuntu

Download the `.deb` package from the
[latest release](https://github.com/tolmohq/tolmo/releases/latest):

```bash
sudo dpkg -i tolmo_<version>_<arch>.deb
```

## Updating

```bash
tolmo update
```

Tolmo keeps Homebrew installations managed by Homebrew. Direct installations
download the matching release archive, verify it against the published
SHA-256 checksum, and replace the binary atomically. Debian package installs
remain managed by dpkg; `tolmo update` identifies them and prints the command
for installing the latest `.deb` instead of modifying `/usr/bin/tolmo`
directly.

Interactive CLI runs check for a new release in the background and shows a
short notice when one is available. Successful checks are cached for 24 hours;
failed checks retry after 15 minutes. The check is disabled in CI and
non-interactive sessions; set
`TOLMO_DISABLE_UPDATE_CHECK=1` to disable it explicitly.

## Authentication

```bash
tolmo auth login
```

Opens a browser-based OAuth flow against the production API. Credentials
are stored in `~/.tolmo/` as a named profile.

### Override organization

Use `--org` to override the active organization for a single command:

```bash
tolmo --org other-org sql "SELECT 1"
```

### Check status

```bash
tolmo auth status
```

### Logout

```bash
tolmo auth logout
```

### Environment variable overrides (CI/CD)

For CI/CD or scripted usage, set these instead of using profiles:

| Variable | Description |
|----------|-------------|
| `TOLMO_API_URL` | Backend API base URL (defaults to production) |
| `TOLMO_API_TOKEN` | API token (skips profile lookup) |
| `TOLMO_ORG_SLUG` | Organization slug (required with `TOLMO_API_TOKEN`) |

## Commands

### `code list`

List repositories available in your organization.

```bash
tolmo code list                  # Table output
tolmo code list --cloneable      # Only repos available for cloning
tolmo code list --json           # JSON output
```

### `code clone`

Clone a repository from storage.

```bash
tolmo code clone org/repo
tolmo code clone github.com/org/repo
tolmo code clone --github-pull-request 123 --ref <head-sha> --cloud-account-id <integration-id> org/repo
```

### `sql`

Execute a SQL query against the organization database.

```bash
tolmo sql "SELECT id, name FROM organization"
tolmo sql --json "SELECT 1"
```

### `cypher`

Execute a Cypher query against the graph database.

```bash
tolmo cypher "MATCH (n) RETURN labels(n), count(*)"
tolmo cypher --json "MATCH (n) RETURN n LIMIT 5"
```

### `findings upload`

Import a consolidated third-party security report through the unified
findings command. Reusing the same provider, source, and report finding IDs
refreshes existing rows instead of creating duplicates.

```bash
tolmo findings upload ./security-scan-unified-report.md \
  --provider code-security \
  --source repo-1-security-scans
```

### `oast`

Your org's out-of-band callback sink: every DNS query and HTTP(S) request to
any name under `<org-label>.sink.its-me-tolmo.com` is recorded, with no setup.
Any member of the org can run it; it is listed in help only when
`TOLMO_PENTESTER` is set.

```bash
tolmo oast url pb-ssrf-1                           # callback URLs for a name
tolmo oast interactions --name pb-ssrf-1 --follow  # what reached it
tolmo oast dns set mcp --a 203.0.113.7 --a 10.0.0.1
tolmo oast response set mcp --body-file poc.json --content-type application/json
```
