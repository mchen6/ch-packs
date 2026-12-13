# ch-packs

The family repository of the countinghouse client packs: composite MCP tools
for Claude Code, Cursor (now Grok Build), VS Code (Copilot), Copilot CLI and
Codex, run on this machine by
[countinghouse](https://github.com/mchen6/countinghouse). The first pack
answers "why did CI fail?" from GitHub Actions logs, with a receipt of what
was read and what was returned.

## What is here

- The design: [docs/superpowers/specs/2026-11-11-client-packs-design.md](docs/superpowers/specs/2026-11-11-client-packs-design.md)
- The plan: [docs/superpowers/plans/2026-11-11-ch-packs-v1.md](docs/superpowers/plans/2026-11-11-ch-packs-v1.md)
- The cross-package acceptance test (plan Task 13), which installs every
  package and calls the tool from a scripted MCP client, against a recorded
  GitHub stand-in, on Linux, macOS and Windows, runs in
  [ch-local](https://github.com/mchen6/ch-local)'s CI
  (`.github/workflows/acceptance.yml`).

No package lives here, and nothing is published from here
([docs/publishing.md](docs/publishing.md)).

To check on your own machine what the packs reach, store and record (the one
remote host, the triage cache, the usage records), see ch-local's
[Verify it yourself](https://github.com/mchen6/ch-local#verify-it-yourself).

## Packs and modules

A pack is an install list: a named list of related modules that are
installed together (`ch-local install --pack <name>`, `ch-local add-pack
<name>`). After install, everything deals in modules. All configuration is
the module's own: its settings, its credential (`ch-local credentials add
<module>`) and whether it is on. A pack has no settings, no credential and no
on/off switch, and nothing runs as a pack: modules load, a module shared by
two packs once. A release's pins describe each module from its own
manifest (`modules.<package>`: the credentials its remotes declare, the
modules it calls, the settings it marks `confirm`), written by the release
step. The design is countinghouse's
[module-level configuration and install](https://github.com/mchen6/countinghouse/blob/v8.0.0/docs/superpowers/specs/2026-11-18-module-level-configuration-and-install-design.md).

## Where each package lives

Each package has its own repository under `mchen6` (the maintainer, 2026-11-11) and is
published to npm as `@countinghouse/<name>`.

| Package | Repository | What it is |
|---|---|---|
| `ch-local` | https://github.com/mchen6/ch-local | the launcher, the client snippets, the Claude Code plugin and its marketplace, the install pages |
| `ch-access-github` | https://github.com/mchen6/ch-access-github | the GitHub access module, over GitHub's MCP server |
| `ch-pack-ci-failure-triage` | https://github.com/mchen6/ch-pack-ci-failure-triage | the first pack's scenario module |
| `ch-report` | https://github.com/mchen6/ch-report | retired; code moves into countinghouse `lib/usage/`, the usage report being the runtime's built-in `countinghouse_usage_report` tool; the repository is archived after that, and the npm name is not published |
| `ch-step-redact` | https://github.com/mchen6/ch-step-redact | step: masks secrets and personal data |
| `ch-step-log-clean` | https://github.com/mchen6/ch-step-log-clean | step: cleans a CI log into lines and steps |
| `ch-step-error-patterns` | https://github.com/mchen6/ch-step-error-patterns | step: finds the failing step and its error lines |
| `ch-step-failure-signature` | https://github.com/mchen6/ch-step-failure-signature | step: a stable signature for a failure |
| `ch-step-dedupe` | https://github.com/mchen6/ch-step-dedupe | step: groups failures, new, flaky or recurring |
| `ch-step-owner-hint` | https://github.com/mchen6/ch-step-owner-hint | step: who last touched the failing code, as logins |
| `ch-step-report` | https://github.com/mchen6/ch-step-report | step: assembles the answer, with its one-sentence summary, in a fixed field order (the runtime adds the receipt) |

## Development

```
npm test   # checks this repository's own shape
```

Apache-2.0.
