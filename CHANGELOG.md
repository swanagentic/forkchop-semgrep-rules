# Changelog

All notable changes to this rulepack will be documented here. Versions follow semver; rule additions are minor bumps, rule removals or breaking metadata changes are major bumps.

## v0.1.0 (2026-04-22)

Initial release. Fifteen rules covering the Claude Code plugin threat surface identified in the forkchop security gap audit.

### Added

- `forkchop.claude-self-privileging-write` - writes to Claude Code config / state paths
- `forkchop.shell-rc-write` - writes to shell rc files
- `forkchop.ssh-config-write` - writes to SSH client config / keys
- `forkchop.git-global-config-mutation` - global git config mutations
- `forkchop.sudo-usage` - sudo invocations inside plugin content
- `forkchop.eval-network-fetch` - eval composed with network fetch
- `forkchop.env-exfil-coupled` - environment-variable read coupled with network send
- `forkchop.path-prepend-writable` - PATH prepended with writable or cwd locations
- `forkchop.gh-api-pipe-shell` - gh api output piped into a shell
- `forkchop.mcp-server-command-drift` - edits to .mcp.json (flag for review)
- `forkchop.unicode-rtlo-filename` - Bidi / Trojan Source Unicode (CVE-2021-42574)
- `forkchop.curl-pipe-to-shell` - curl or wget piped to shell
- `forkchop.unpinned-remote-install` - @latest / @main dependency installs
- `forkchop.capability-reshape-pattern` - hook file deletion coupled with MCP addition (flag for review)
- `forkchop.npm-postinstall-shell` - package.json postinstall invoking a shell

### Known limitations

Rules `mcp-server-command-drift` and `capability-reshape-pattern` require diff context that Semgrep cannot resolve statically. They ship as flag-for-review rules that surface the relevant files for manual audit; see each rule's `metadata.notes` for the specific limitation.
