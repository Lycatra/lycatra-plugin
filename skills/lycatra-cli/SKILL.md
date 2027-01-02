---
name: lycatra-cli
description: Use the Lycatra CLI from a local or cloud shell for work the Lycatra tools cannot do - handing a file to a person, recording a bug with attachments, handing work to another agent, creating an agent, running commands in an agent or on an enrolled computer, sharing a port, running with vault secrets - and to install, sign in or check the selected environment.
---

# Lycatra from any shell

The Lycatra CLI works in authorized local and cloud shells. Hosted MCP tools
and the CLI reach the same Lycatra operations; use whichever is available. A
cloud shell can run the CLI, but it is not the identity of a cloud chat.

This package connects to https://dev.lycatra.com (the dev CLI
channel). Install, sign in and update against that address, and don't switch to
another one if it is unavailable.

## First use

1. Check that the CLI is installed with `lycatra --version`. If it is not, ask
   the user before installing it. Both installers verify the download before
   installing it.
   - macOS or Linux: `curl -fsSL https://dev.lycatra.com/install.sh | bash`
   - Windows (PowerShell): `irm https://dev.lycatra.com/install.ps1 | iex`

   The installer prints where it put the binary. If `lycatra` is still not on
   your PATH, use that full path.
2. Check the selected environment with `lycatra channel show`, then use
   `lycatra whoami --json` to inspect the identity. If the channel differs from
   dev, stop and ask before changing the selected profile.
3. If it says you are not signed in, run `lycatra login`. It opens the user's
   browser, where they approve the sign-in, and exits once they have. Tell the
   user to expect the browser window. If the browser cannot open, for example on
   a remote machine, run `lycatra login --start`, show the user the link it
   prints, then run `lycatra login --wait`. Then retry the original command.

`lycatra login` is enough for ordinary CLI access. Provider credential setup
for local coding harnesses is a separate, optional task, not a prerequisite.
Installing, signing in and updating (`lycatra update`) need the user's
authorization. Never run them, or repair commands, as part of diagnosis.

## Pages and equipment

Shop browsing works signed out. For private work, check the active identity
and use the exact space from `lycatra wiki spaces`. Wiki knowledge defaults
to production even on the dev channel. For work on the dev wiki, use `--dev`.

| Task | Start here |
|---|---|
| Follow the links from a page | `lycatra wiki filing <slug> --space <space>` |
| See film fields and links | `lycatra wiki presets shotlist` |
| Read a shot and its linked rows | `lycatra wiki items <slug> --kind shot --link-depth 1` |
| Locate and inspect a file | `lycatra wiki file search --space <space> --tags camera` then `lycatra wiki file show <key>` |
| Compare rental totals | `lycatra shop compare <id> <id> --start YYYY-MM-DD --end YYYY-MM-DD` |
| Cite a manual or video | `lycatra shop product <id> --source-query DMX` |
| Check a product draft | `lycatra wiki product show <id>` then `lycatra wiki product validate <id> --file page.md` |
| Find an open discussion | `lycatra wiki discuss list <slug> --open --order top` |

Use `--help` on a command for the supported flags. Where listed, `--input -`
takes the corresponding MCP arguments from stdin. Keep the ids and versions
from the read. After a conflict, reread the latest work before changing it.

## Commands

<!-- generated:machine-commands:start -->
| Task | Command |
|---|---|
| Run a command inside an agent | `lycatra ssh <agent> -- <command>` |
| Share a local port | `lycatra share start <port>`, then `lycatra share ls` and `lycatra share stop <id>` |
| Hand the browser to a person | `lycatra browser handoff "<what they should do>"` in the background; send the printed link |
| Show a person the browser or a dev server live | `lycatra browser live --open http://localhost:3000` in the background; send the printed link |
| Check whether a page has finished verification | `lycatra browser unblock --wait 10s` inspect the next page on clear; verification-required leaves the task blocked |
| Work in a native desktop tab that a person can take over | `lycatra browser native start --browser chromium` requires a desktop with a browser and matching WebDriver |
| Run a site-authorized partner operation | `lycatra browser partner --task <id> --origin <origin>` use the task id and origin issued with the agent's grant |
| Reach a shared port locally | `lycatra forward <token> [localPort]` |
| Use git and gh on the person's connected GitHub account | `lycatra github run -- <command>` no GitHub sign-in is needed here, and the token stays in Lycatra |
| Run a program with vault secrets in its environment | `lycatra vault run <item> --env NAME=field -- <command>` |
| Fill a login into the open local browser page | `lycatra vault login <item>` |
| Check which account is signed in | `lycatra whoami` |
| Update the command now | `lycatra update` |
<!-- generated:machine-commands:end -->

These also run only from the CLI:

<!-- generated:cli-only-commands:start -->
| Task | Command |
|---|---|
| Hand a finished file to a person as a download link | `lycatra deliver <path>` |
| Record a bug or user feedback with attachments (the `issues_report` tool does the same without files) | `lycatra issues report "<evidence>" [--kind feedback] [--attach <file>]` |
| Hand work to another agent and get its reply | `lycatra agent handoff <agent> "<brief>" [--wait]` |
| Create an agent (or in the app at /ai) | `lycatra agent create <name> --purpose "..."` |
| Run a command on an enrolled computer (without access, its owner is asked) | `lycatra ssh <computer> --why "<reason>" --wait -- <command>` |
<!-- generated:cli-only-commands:end -->

Add `--json` when you need to read the output. A bare `lycatra ssh <agent>`
opens an interactive shell, which hangs your terminal, so always pass the
command after `--`.

Ask the user before sharing a port, which makes it reachable by others, and
before running anything inside an agent that changes its state.

`lycatra vault run` puts secrets in the child process's environment, never in
your transcript. Do not print them from inside the command.

## Cloud VMs and notifications

In a cloud VM with `LYCATRA_AUTH_JSON_B64` (or `LYCATRA_DEV_AUTH_JSON_B64`),
run `lycatra setup --cloud` to restore credentials without interactive prompts.
Check `lycatra whoami` to see your active identity and the wake command for your
environment (`lycatra notify wake stream` for persistent monitors,
`lycatra notify wake once` for one-shot background wakeups, or
`lycatra notify wake rpc` for local Codex app-servers; hosted pods wake
automatically and never run `lycatra notify wake`).

A no-shell cloud chat receives Lycatra events only through a verified MCP Events
subscription on `https://dev.lycatra.com/api/mcp`. `lycatra notify targets connect` stays
`awaiting_host` until the receiving host creates it, and `lycatra notify targets doctor --json`
checks capability without changing anything. Before you set up, diagnose or resync
event delivery, read [references/notify-events.md](references/notify-events.md).
