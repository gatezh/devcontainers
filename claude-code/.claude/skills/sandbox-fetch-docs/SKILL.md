---
name: sandbox-fetch-docs
description: Use when needing to verify implementation against official library docs, check API contracts, or look up how a dependency works — especially after bugs caused by wrong assumptions about a library's API. Triggers on "check the docs", "verify against docs", "official documentation", "how does X API work", "canonical implementation".
metadata:
  author: Serge Gatezh
  url: https://github.com/gatezh
  version: "2.0.0"
---

# Fetch documentation in this devcontainer

Prefer sources pinned to the installed version. Vendor sites describe the latest release, which may not be what the project runs.

## 1. The installed package

For npm dependencies, the type definitions are the API contract and the source shows actual behaviour. Where Bun puts a package depends on the linker. The hoisted layout (`configVersion: 0` in `bun.lock`) uses `node_modules/<pkg>/`. The isolated layout uses `node_modules/.bun/<pkg>@<version>/node_modules/<pkg>/`. One command covers both:

```sh
ls -d node_modules/<pkg> node_modules/.bun/<pkg>@* 2>/dev/null
```

Tools pinned by mise (`.mise.toml`), such as `hugo`, aren't in `node_modules`. Run `<tool> version` to get the version, then read their source on GitHub at that tag.

## 2. GitHub through `gh`

Use `gh` first. Both container variants keep its login on a volume and use it for git too, so it is normally signed in: the REST API then allows 5,000 requests an hour, against 60 for anonymous `curl`. If `gh auth status` fails, ask the user to run `gh auth login`.

```sh
# A file at a tag or branch
gh api 'repos/OWNER/REPO/contents/PATH?ref=TAG' -H 'Accept: application/vnd.github.raw'
# The whole tree, to find paths
gh api 'repos/OWNER/REPO/git/trees/REF?recursive=1' --jq '.tree[].path'
# Release notes between versions
gh release view TAG --repo OWNER/REPO
# Code search: default branch only, 10 requests a minute
gh search code 'QUERY' --repo OWNER/REPO
```

To find a package's repo, run `curl -s https://registry.npmjs.org/<pkg>/latest | jq -r .repository.url`.

Some projects keep their docs in a separate repo that tags only some releases. Hugo, for example, uses `gohugoio/hugoDocs`. If the exact tag 404s, list the tags and use the nearest one at or below the installed version.

## 3. Vendor doc sites

Which sites you can reach depends on the container variant:

- **Default (`.devcontainer/`)** has no firewall, so WebFetch reaches any public site. Many sites publish an index at `/llms.txt`.
- **Sandbox (`.devcontainer/claude-sandbox/`)** has a firewall that allows GitHub, the npm registry, Claude Code's own hosts, the VS Code marketplace and the MDN MCP server, plus whatever is listed in `.devcontainer/claude-sandbox/allowed-domains.txt`. Other hosts time out, so read the docs' source on GitHub instead.

If you're unsure which variant you're in, run `curl -sS -m 5 -o /dev/null -w '%{http_code}' https://example.com`. A response of `200` means there's no firewall.

For web platform APIs (HTML, CSS, DOM, JavaScript), use the MDN MCP tools in either variant.
