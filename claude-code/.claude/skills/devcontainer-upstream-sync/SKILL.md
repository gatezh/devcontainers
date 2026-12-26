---
name: devcontainer-upstream-sync
description: Use to audit a project's .devcontainer/ and bundled .claude/skills/ against gatezh/devcontainers upstream, adopt missed changes, draft upstream issues for shared bugs, and self-update. Triggers on "check upstream devcontainer", "sync devcontainer with upstream", "is upstream up to date", "check the latest changes", "make sure everything was picked up", "upstream is the source of truth".
metadata:
  author: Serge Gatezh
  url: https://github.com/gatezh
  version: "1.5.0"
---

# Devcontainer Upstream Sync

## Overview

This project's `.devcontainer/` and bundled `.claude/skills/` track
[`gatezh/devcontainers`](https://github.com/gatezh/devcontainers) (the
`claude-code` template) as the single source of truth. Upstream evolves —
new postStartCommand wiring, new bundled
skills, retired allowlist hosts, image refactors. Without an audit loop
those changes silently rot the local config.

This skill codifies the audit/adopt loop: per-file diff against upstream,
classify drift as intentional vs unwanted, adopt the unwanted, draft
upstream issues for bugs that exist on both sides, and update itself.

## Decision flow

```dot
digraph upstream_sync {
  rankdir=TB;
  "User asked about upstream / sync / drift" [shape=doublecircle];
  "Run audit (Workflow 1)" [shape=box, style=filled, fillcolor="#d4edda"];
  "Per-row verdict" [shape=diamond];
  "Adopt drift (Workflow 2)" [shape=box, style=filled, fillcolor="#d4edda"];
  "Drift = upstream bug?" [shape=diamond];
  "Draft issue (Workflow 3)" [shape=box, style=filled, fillcolor="#fff3cd"];
  "Skill differs from upstream?" [shape=diamond];
  "Self-update (Workflow 4)" [shape=box, style=filled, fillcolor="#d4edda"];
  "Done — report" [shape=doublecircle];

  "User asked about upstream / sync / drift" -> "Run audit (Workflow 1)";
  "Run audit (Workflow 1)" -> "Per-row verdict";
  "Per-row verdict" -> "Adopt drift (Workflow 2)" [label="framework-track drift"];
  "Per-row verdict" -> "Drift = upstream bug?" [label="local diverges intentionally"];
  "Per-row verdict" -> "Skill differs from upstream?" [label="all clean"];
  "Drift = upstream bug?" -> "Draft issue (Workflow 3)" [label="yes"];
  "Drift = upstream bug?" -> "Skill differs from upstream?" [label="no"];
  "Adopt drift (Workflow 2)" -> "Skill differs from upstream?";
  "Draft issue (Workflow 3)" -> "Skill differs from upstream?";
  "Skill differs from upstream?" -> "Self-update (Workflow 4)" [label="yes"];
  "Skill differs from upstream?" -> "Done — report" [label="no"];
  "Self-update (Workflow 4)" -> "Done — report";
}
```

## Sync manifest

Authoritative list of what this skill tracks. Spelled out — do not
discover paths from the filesystem; that misses files that should exist
but don't, and includes files that shouldn't be tracked.

| local path | upstream path | bucket |
|---|---|---|
| `.devcontainer/devcontainer.json` | `claude-code/.devcontainer/devcontainer.json` | framework-track |
| `.devcontainer/docker-compose.yml` | `claude-code/.devcontainer/docker-compose.yml` | starter-customize |
| `.devcontainer/init-plugins.sh` | `claude-code/.devcontainer/init-plugins.sh` | starter-customize |
| `.devcontainer/claude-sandbox/devcontainer.json` | `claude-code/.devcontainer/claude-sandbox/devcontainer.json` | framework-track |
| `.devcontainer/claude-sandbox/docker-compose.yml` | `claude-code/.devcontainer/claude-sandbox/docker-compose.yml` | starter-customize |
| `.devcontainer/claude-sandbox/allowed-domains.txt` | `claude-code/.devcontainer/claude-sandbox/allowed-domains.txt` | starter-customize |
| `.claude/skills/sandbox-fetch-docs/SKILL.md` | `claude-code/.claude/skills/sandbox-fetch-docs/SKILL.md` | framework-track |
| `.claude/skills/stacked-prs/SKILL.md` | `claude-code/.claude/skills/stacked-prs/SKILL.md` | framework-track |
| `.claude/skills/devcontainer-upstream-sync/SKILL.md` | `claude-code/.claude/skills/devcontainer-upstream-sync/SKILL.md` | framework-track |
| `.claude/settings.json` | `claude-code/.claude/settings.json` | starter-customize |
| `.mise.toml` | `claude-code/mise.toml` | starter-customize |

### Retired paths

Upstream no longer ships these. If the project still has one, report it as
`retired: delete` and delete it in Workflow 2 — don't diff it.

| local path | why |
|---|---|
| `.devcontainer/claude-sandbox/init-firewall.sh` | The sandbox image bakes the firewall in, and sudo refuses a bind-mounted script (#208). Before deleting, move the domains it adds beyond the image's defaults into `allowed-domains.txt`, and drop its `mounts` entry. |
| `.claude/skills/sandbox-playwright/` | Replaced by `devcontainer-browser`, which the image ships at `/etc/claude-code/.claude/skills/`. The names differ, so a leftover copy loads alongside it and contradicts it (it makes the Playwright MCP the default). |

### Bucket meanings

- **framework-track** — should match upstream byte-for-byte modulo
  the project-name substitution in §"Customization-preservation rules".
  Drift is a bug to fix locally, or a bug to file upstream if upstream
  has it too.
- **starter-customize** — upstream is a starter template; downstream
  edits are *expected* (project-specific extension lists, allowlists,
  marketplaces, tool versions). Don't auto-overwrite. Surface
  upstream's diff and ask which hunks to adopt.
- **exemplar** — upstream provides a canonical example at a
  *different* path than the framework root. Treat as starter-customize,
  but use the special source path noted in the manifest.

## Customization-preservation rules

When adopting an upstream change, preserve these per-project patterns:

1. **Volume-name prefixes.** Upstream uses `myproject-…`; downstream
   uses `<project>-…`. Read the project name from
   `.devcontainer/docker-compose.yml`'s top-level `name:` field, then
   substitute, but leave `bun-global-store` alone: every project shares it.
   Never give the sandbox the default variant's volumes. If a project does,
   report it as a security finding (README "Why the variants don't share
   volumes").
2. **VS Code `extensions` list.** Keep local additions (e.g. Hugo,
   OpenAI Codex). When adopting upstream, only port over upstream's
   *new* additions; don't strip what's local.
3. **`runArgs`** like `--hostname=<project>` — keep verbatim.
4. **`postCreateCommand` / `postStartCommand`.** These chain commands.
   Keep local additions (e.g. `bash .devcontainer/init-plugins.sh`,
   `ln -sfn /workspace/.codex ~/.codex`); sync upstream's *required*
   additions and removals. Upstream dropped `/usr/local/bin/patch-playwright-mcp`
   (the image sets `PLAYWRIGHT_MCP_*` instead): remove local calls to it.
5. **`allowed-domains.txt` allowlist** and **`init-plugins.sh` plugin
   list** — never auto-overwrite. Surface upstream's recipe; ask
   before adopting.
6. **`.mise.toml` versions.** Versions may legitimately lead or lag
   upstream. Surface; ask.
7. **`.devstate` bind mounts (default variant).** They replace the
   `zsh-history` volume and cover `~/.claude/projects`. Before adopting
   them, tell the user to copy the old sessions out first (README
   "Claude state on the host"), or the sessions disappear from
   `claude --resume` after the rebuild.

## Conventions

- Upstream branch is `master` (not `main`).
- Raw URL prefix:
  `https://raw.githubusercontent.com/gatezh/devcontainers/master/`
- Use `gh api` for repo introspection (commits, issues, file listings)
  and `curl -sSL <raw-url>` for plain file fetches.
- All workflows are read-only by default. Apply changes only after
  showing the diff to the user.
- Run the sync on the host or in the default variant. The sandbox
  mounts `.devcontainer/` read-only (#289), so Workflow 2 can't write
  there. Check first with `test -w .devcontainer`: if it fails, run the
  audit, report the `.devcontainer/` rows that need action, and tell
  the user to adopt them on the host. Don't start edits that would fail
  halfway.

## Workflow 1: Audit

Walk the manifest, fetch each upstream file, diff, classify, report.

```sh
# Per-row commands (run for each manifest row). The full path keeps the three SKILL.md rows apart.
curl -fsSL --create-dirs "https://raw.githubusercontent.com/gatezh/devcontainers/master/${UPSTREAM_PATH}" -o "/tmp/upstream-sync/${UPSTREAM_PATH}"
if [ ! -e "${LOCAL_PATH}" ]; then
  echo "LOCAL_MISSING"
else
  diff -u "${LOCAL_PATH}" "/tmp/upstream-sync/${UPSTREAM_PATH}" || true
fi
```

Classification rules per row:

- Local file does not exist → **local-missing**. For `framework-track`,
  treat as drift-needs-adopt (file should exist; copy upstream). For
  `starter-customize` or `exemplar`, surface and ask — the project may
  legitimately not use that file (e.g. a project that pins tool
  versions elsewhere has no `.mise.toml`).
- Diff is empty → **clean** (or `clean (after project-name substitution)`).
- Diff is non-empty AND row is `framework-track`:
  - If every hunk maps to a customization-preservation pattern → **intentional-customization**.
  - Otherwise → **drift-needs-adopt**. Note the offending hunks.
- Diff is non-empty AND row is `starter-customize` or `exemplar`:
  - **template-divergence**. Show the diff in the report; do not adopt
    automatically.

Security findings, reported whatever the row's verdict:

- `.devcontainer/claude-sandbox/docker-compose.yml` lacks upstream's
  read-only `.devcontainer` mount
  (`- ../../.devcontainer:/workspace/.devcontainer:ro`) → **security**:
  the sandboxed agent can edit the devcontainer config and firewall
  allowlist, which take effect at the next start, before review: the
  host runs `initializeCommand`, and the firewall reads
  `allowed-domains.txt` (#289, README "Host files the sandbox can
  write"). The file is starter-customize, so
  surface the line and ask; don't add it automatically.
- The sandbox shares the default variant's volumes → **security** (see
  §"Customization-preservation rules", rule 1).

Report format (one row per manifest entry):

```
✓ .devcontainer/claude-sandbox/devcontainer.json    framework-track    clean
✓ .devcontainer/devcontainer.json                   framework-track    intentional-customization (Hugo extensions, hostname)
⚠ .devcontainer/claude-sandbox/allowed-domains.txt starter-customize  template-divergence: see Workflow 2
⚠ .mise.toml                                        starter-customize  local-missing (project may not use mise)
✗ .claude/skills/stacked-prs/SKILL.md               framework-track    drift-needs-adopt: 3 hunks
✗ .claude/skills/sandbox-playwright/                retired            retired: delete
✗ .devcontainer/claude-sandbox/docker-compose.yml   starter-customize  security: no read-only .devcontainer mount (#289)
```

Audit is read-only. Don't apply edits in this phase.

## Workflow 2: Adopt

Driven by Workflow 1's report. For each row that needs action:

### `drift-needs-adopt` (framework-track)

1. Print the diff (already in `/tmp/upstream-sync/…`).
2. Confirm with the user it's not actually intentional.
3. Apply via `Edit` (preserving customization-preservation rules in §3).
4. Stage the file: `git add <local-path>`. Don't commit — let the user
   review and gate.

### `template-divergence` (starter-customize, exemplar)

1. Print the diff.
2. Walk hunks one at a time (or in a small batch) with the user.
3. Apply only the hunks they accept.
4. Stage; don't commit.

### `retired: delete`

1. Show the path and its "why" from §"Retired paths".
2. Confirm with the user, then `git rm -r <local-path>`. Don't commit.

### Special cases

- **`postStartCommand` chains:** when upstream adds a step, splice it into the local
  chain rather than overwriting the chain. Verify the binary is in the
  image first:
  ```sh
  docker run --rm --entrypoint /bin/sh \
    ghcr.io/gatezh/devcontainers/claude-code-sandbox:latest \
    -c 'ls -la /usr/local/bin/<binary>'
  ```

## Workflow 3: Draft upstream issue

When Workflow 1 surfaces drift that exists in *both* local and
upstream — i.e. the upstream is shipping a bug — draft an issue.

### Search for existing reports first

```sh
gh issue list --repo gatezh/devcontainers --search '<keyword>' --state all --json number,title,state
gh search issues --repo gatezh/devcontainers '<keyword>' --json title,state,number
```

If a relevant open issue exists, **stop**. Add a comment if needed; do
not file a duplicate.

### Draft the issue body

Save to `docs/upstream-issue-<short-slug>.md` in the project. Use this
template (replace placeholders):

```markdown
## Summary

<one paragraph: what's broken, where it is, what the user-visible
symptom is>

## Reproduction

1. <step>
2. <step>

```
<verbatim error excerpt>
```

## Verification

```
<commands proving the bug>
```

## Suggested fix

<diff or prose>

## Affected files in this repo

- `<upstream path>:<line>`
- `<other upstream path>` (if a sibling copy exists)

## Related

- <other repo / issue references>
```

### Print the file command

```sh
gh issue create --repo gatezh/devcontainers \
  --title "[BUG] <concise title>" \
  --body-file docs/upstream-issue-<short-slug>.md
```

**Do not run the `gh issue create` command.** Filing public issues is a
user action — print the command and let the user run it. The harness
blocks unattended posts to external systems, correctly.

## Workflow 4: Self-update

Check whether this skill itself is up to date. Compare the content, not
only `version:`: an upstream edit that forgot to bump the version must
still show up.

1. Fetch upstream's copy and diff it against this file:
   ```sh
   curl -fsSL "https://raw.githubusercontent.com/gatezh/devcontainers/master/claude-code/.claude/skills/devcontainer-upstream-sync/SKILL.md" \
     -o /tmp/upstream-skill.md
   diff -u .claude/skills/devcontainer-upstream-sync/SKILL.md /tmp/upstream-skill.md
   ```
2. If the diff is empty → up to date, done.
3. Otherwise compare the two `version:` values:
   - **Upstream is newer** → show the diff.
   - **Versions match** → report `drift: same version, different content`
     and show the diff. Either upstream changed without a bump, or
     someone edited the local copy; the diff tells which.
   - **Local is newer** (e.g. the user is working on a future version) →
     report; do nothing.
4. On accept, overwrite the local file with `/tmp/upstream-skill.md`.
   **Do not auto-overwrite.**

## One-time install (for new projects)

For a new downstream project to adopt this skill, paste these lines
once:

```sh
curl -fsSL --create-dirs -o .claude/skills/devcontainer-upstream-sync/SKILL.md \
  https://raw.githubusercontent.com/gatezh/devcontainers/master/claude-code/.claude/skills/devcontainer-upstream-sync/SKILL.md
git add .claude/skills/devcontainer-upstream-sync/SKILL.md
```

After the one-time copy, the skill manages its own updates via
Workflow 4.

## Out of scope

- **Auto-merging Dockerfile changes.** The Dockerfile is a baked-image
  concern; downstream consumes the image, not the Dockerfile.
- **`init-plugins.sh` semantic merge.** The marketplace and plugin
  lists are legitimately project-specific. Skill surfaces upstream's
  diff and stops.
- **Reverse direction (project → upstream PRs).** Filing issues is in
  scope; opening upstream PRs uses normal `gh pr create` flow, not
  this skill.
