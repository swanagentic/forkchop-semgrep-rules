# forkchop-semgrep-rules

Semgrep rules for auditing Claude Code plugins. Part of the [forkchop](https://github.com/swanagentic/forkchop) fork-management toolchain.

**Status**: alpha / experimental. Rules are hand-written and tuned against real Claude Code plugin threats. False positives are expected; report them as issues.

## Quick start

```bash
semgrep --config https://github.com/swanagentic/forkchop-semgrep-rules <path-to-plugin>
```

Pin a release for reproducibility:

```bash
semgrep --config swanagentic/forkchop-semgrep-rules@v0.1.0 <path-to-plugin>
```

## What this detects

The rulepack targets threats specific to the Claude Code plugin ecosystem that general-purpose Semgrep rules miss:

| Rule ID                                      | Signal                                                |
|----------------------------------------------|-------------------------------------------------------|
| `forkchop.claude-self-privileging-write`     | Writes to `~/.claude/` config / state paths           |
| `forkchop.shell-rc-write`                    | Writes to shell rc files (`~/.zshrc`, `~/.bashrc`)    |
| `forkchop.ssh-config-write`                  | Writes to `~/.ssh/` config / keys                     |
| `forkchop.git-global-config-mutation`        | `git config --global` mutations                       |
| `forkchop.sudo-usage`                        | `sudo` invocations in plugin content                  |
| `forkchop.eval-network-fetch`                | `eval` composed with network fetch                    |
| `forkchop.env-exfil-coupled`                 | Environment variable read coupled with network send   |
| `forkchop.path-prepend-writable`             | `PATH` prepended with writable / cwd locations        |
| `forkchop.gh-api-pipe-shell`                 | `gh api` output piped directly to a shell             |
| `forkchop.mcp-server-command-drift`          | Edits to `.mcp.json` (requires diff context)          |
| `forkchop.unicode-rtlo-filename`             | Bidi / Trojan Source Unicode (CVE-2021-42574)         |
| `forkchop.curl-pipe-to-shell`                | `curl` / `wget` piped to shell                        |
| `forkchop.unpinned-remote-install`           | `@latest` / `@main` dependency installs               |
| `forkchop.capability-reshape-pattern`        | Hook deletion + MCP addition in one diff              |
| `forkchop.npm-postinstall-shell`             | `package.json` `postinstall` invoking a shell         |

Rules 10 and 14 are diff-scoped patterns that Semgrep cannot fully resolve statically; they ship as flag-for-review rules that surface relevant files rather than precise matches. See each rule's `metadata.notes` for the limitation.

## How forkchop uses this

`/forkchop:fork` and `/forkchop:check` run Semgrep against this rulepack during the semantic-scan step. Findings populate a `security.semanticScan` block in the fork's registry entry. The [scanner contract](https://github.com/swanagentic/forkchop/blob/main/.claude/scanners/semgrep.md) documents the full invocation.

## Allowlisting

Per-fork false positives: drop a `.semgrepignore` at the fork root. Pattern syntax matches `.gitignore`.

Per-rule suppressions: add a `nosemgrep: <rule-id>` comment on the line to skip.

## Contributing

- New rules: add a YAML file under `rules/` and a matching positive/negative fixture under `tests/`. CI runs `semgrep --test` and expects every rule to have both.
- Rule naming: `forkchop.<kebab-case-behavior>`.
- Every rule must set `metadata.category`, `metadata.technology: ["claude-code"]`, `metadata.references`, and a `severity` appropriate to the blast radius.

## License

Apache-2.0. See [LICENSE](LICENSE).
