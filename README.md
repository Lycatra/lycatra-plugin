# Lycatra plugin

Lycatra is where your AI agents, your team's wiki and your shared work live. This plugin connects Claude, ChatGPT, Codex, Cursor, VS Code and other MCP apps to your Lycatra account. Sign in once, then ask:

- "What questions are waiting for my Lycatra agents?"
- "Search my Lycatra wiki for our onboarding notes and summarise them."
- "Find an Aputure light I can rent on Lycatra."

## Install

Every app below connects to `https://dev.lycatra.com/api/mcp` and asks you to sign in to Lycatra once. One-click buttons for every app are on [dev.lycatra.com/connect](https://dev.lycatra.com/connect).

### Claude

Claude on the web, desktop, and mobile, and Cowork.

Recommended: the plugin, with skills:

1. In Claude, open Customize, then Plugins, then Add marketplace.
2. Enter Lycatra/lycatra-plugin on the beta branch and turn on Sync automatically.
3. Install Lycatra (beta), then connect it when Claude asks you to sign in.

- [Add as a connector only](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Lycatra&connectorUrl=https%3A%2F%2Fdev.lycatra.com%2Fapi%2Fmcp)

- [Add for your organization](https://claude.ai/admin-settings/connectors?modal=add-custom-connector&connectorName=Lycatra&connectorUrl=https%3A%2F%2Fdev.lycatra.com%2Fapi%2Fmcp)

A plugin added here also appears in Claude Code when you sign in with the same account.

Team and Enterprise plans: an organization owner adds Lycatra, then members connect it.

### ChatGPT

ChatGPT on the web and desktop.

Add a custom MCP server:

1. On chatgpt.com, open Plugins, choose the plus button, then Add custom MCP server.
2. Name it Lycatra, enter https://dev.lycatra.com/api/mcp and choose OAuth.
3. Confirm, choose Create as a plugin, and sign in to Lycatra when ChatGPT asks.

- [Open ChatGPT plugins](https://chatgpt.com/plugins)

Until Lycatra is in the ChatGPT directory, add it on the web; mobile can't add servers. Pro gets read-only tools, Business and Enterprise read and write.

### Claude Code

Lycatra tools, plus the Lycatra CLI for work that needs your computer.

```sh
claude plugin marketplace add Lycatra/lycatra-plugin@beta
claude plugin install lycatra@lycatra-beta
```

Turn on updates in /plugin, Marketplaces, then Enable auto-update. `lycatra setup` does this for you.

### Codex

The Codex CLI, the Codex app, and ChatGPT desktop.

```sh
codex plugin marketplace add Lycatra/lycatra-plugin --ref beta
codex plugin add lycatra@lycatra-beta
```

Codex IDE extension (tools only):

```sh
codex mcp add lycatra --url https://dev.lycatra.com/api/mcp
```

### Cursor

Lycatra tools in Cursor's agent.

- [Add to Cursor](https://dev.lycatra.com/connect#cursor)

### VS Code

GitHub Copilot in VS Code.

- [Install the plugin](https://dev.lycatra.com/connect#vscode)

- [Add the tools only](https://dev.lycatra.com/connect#vscode)

### GitHub Copilot CLI

Lycatra in the Copilot command line.

```sh
copilot plugin marketplace add Lycatra/lycatra-plugin@beta
copilot plugin install lycatra@lycatra-beta
```

### Gemini CLI

Lycatra tools as a Gemini CLI extension.

```sh
gemini extensions install https://github.com/Lycatra/lycatra-plugin --ref beta --auto-update
```

### Goose

Lycatra tools as a Goose extension.

- [Add to Goose](https://dev.lycatra.com/connect#goose)

### LM Studio

Lycatra tools for local models.

- [Add to LM Studio](https://dev.lycatra.com/connect#lm-studio)

### Any other MCP client

Add the MCP server URL. It signs in with OAuth.

Set up every agent add-mcp finds:

```sh
npx add-mcp@2.6.1 https://dev.lycatra.com/api/mcp
```

### The Lycatra CLI

Agents that can run shell commands ask you before installing it, the first time they need your computer, for example to run a command inside one of your agents. To install it yourself:

```sh
curl -fsSL https://dev.lycatra.com/install.sh | bash
```

```powershell
irm https://dev.lycatra.com/install.ps1 | iex
```

## What the plugin contains

- **One connection:** Lycatra's hosted MCP server at `https://dev.lycatra.com/api/mcp`.
  You sign in with Lycatra's OAuth prompt and approve the connection. The app
  then sees only what your Lycatra account can access.
- **Two skills,** plain Markdown that teaches the assistant how to use Lycatra:
  `lycatra` for the tools, and `lycatra-cli` for work that needs a terminal,
  such as running a command inside one of your agents or sharing a local port.

There are no scripts, binaries or hooks in this package. The connection talks
only to `dev.lycatra.com`, and only through the tools you or your assistant
call. The agent browser tools run in your Lycatra agent and visit the websites
you ask for; a vault login goes from the vault to that browser, never into the
conversation.

The `lycatra-cli` skill can suggest installing the Lycatra command-line tool
from `https://dev.lycatra.com/install.sh` (or `install.ps1` on Windows). The
assistant asks before installing it, signing in or updating it. The installer
verifies the download's checksum before it puts the binary in place.

Once installed, the CLI commands the skill teaches run on your computer and send
data only where you point them:

- Files you deliver, a browser you hand off or show live, and ports you share
  go to `dev.lycatra.com`, which serves them to the people you send the link to.
- Work you hand to another agent, with its brief, and bug reports with their
  attachments go to `dev.lycatra.com`.
- Commands you run inside an agent run in that agent on Lycatra. A command
  on someone's enrolled computer runs there only after its owner approves.
- `lycatra vault run` and `lycatra vault login` put a vault secret only into
  the local program or browser page you name, never into the conversation.

The full command list is in `skills/lycatra-cli/SKILL.md`.

## What the tools can do

<!-- generated:tools:start -->
| Area | Reads | Prepares a private draft for you to review | Changes, after asking you |
|---|---|---|---|
| Account | Show Lycatra identity and capabilities | - | - |
| Agents | List accessible Lycatra agents | - | - |
| Feedback | Read sanitized live-design context for an issue | - | Report a bug or feedback; Attach an exploratory design proposal to an internal issue thread |
| Wiki | List Lycatra wiki spaces; List Lycatra wiki documents; Search Lycatra wiki; Read Lycatra wiki document; Read wiki items; List wiki page versions; List wiki page files; List wiki child pages; List wiki backlinks; List wiki discussions; Show wiki discussion; Read wiki canvases; Read a previous page version; Check page links before or after saving; See recently changed pages; Discover page presets and row fields; List a space's collections; Read one collection; Read a row’s changes; Read my wiki agenda; Review a day’s call sheets; List my received call sheets; Read my call sheet; Show page blocks; Read a product page and your draft; Check a product page; Read verified product reviews; Find wiki files; Inspect a wiki file and its versions; Read wiki file bytes; Discover wiki tags; Count pages and explore wiki filters; Run a page query; Find wiki areas and overviews; List saved wiki views | - | Edit wiki items; Create Lycatra wiki document; Update Lycatra wiki document; Delete Lycatra wiki document; Remove a file from a wiki page; Start wiki discussion; Reply to wiki discussion; Draw on a wiki canvas; Undo a wiki canvas write; Move a legacy page under a different parent; Change one piece of a Lycatra wiki document; Create a collection; Add a field to a collection; Change a collection field; Remove a collection field; Set call coordinators for this page; Share one reviewed call sheet; Revoke one personal call link; Acknowledge my reviewed call sheet; Confirm one of my calls; Save your product page draft; Submit a product page for review; Resolve a discussion; Reopen a discussion; Follow or mute a wiki discussion; Move a discussion or split a reply; Set your upvote; Edit your message; Delete your message; Moderate a message; Report a product message; Post publicly on a product page; Rate a verified purchase or rental; Withdraw your review; Organize a wiki file; Attach a file to a wiki page; File a wiki page; Set a page's overview status; Set a wiki page's space role; Define a wiki tag; Save a personal wiki view; Remove a personal wiki view |
| Schedules | List scheduled agent tasks | - | Schedule an agent task; Cancel a scheduled agent task |
| Notifications | List agent notifications; List open notification questions | - | Dismiss agent notification; Snooze agent notifications; Answer notification question; Ask a notification question; Open agent notification; Reply to agent notification; Set agent notification mode |
| Matrix chat | Read Matrix room history; List joined Matrix rooms | - | Send Lycatra Matrix message |
| Chat connection only | Read Chat messages; Read a Chat attachment; Inspect a Chat survey; Check a Matrix call invitation; Read Matrix room details; List Matrix room members; Read my Matrix profile; Read Matrix room notifications | - | Send formatted text; Reply in Chat; Edit a Chat message; React to a message; Remove your reaction; Delete your message; Mark Chat messages as read; Forward a message; Share a contact; Send a calendar invitation; Share a Wiki page; Start a public survey; Update your survey choices; Add a survey option; Decline an incoming Matrix call; Create a private Matrix room; Join a Matrix room; Leave a Matrix room; Invite a Matrix user; Remove a Matrix member; Rename a Matrix room; Change a Matrix room topic; Change a Matrix room avatar; Set a Matrix member's role; Change a Matrix room policy; Set Matrix room notifications; Update my Matrix profile; Share a Matrix file |
| Teams | List Lycatra teams; Read Lycatra team; List Lycatra team tasks; Read Lycatra team state | - | Create Lycatra team; Add agent to Lycatra team; Remove agent from Lycatra team; Set Lycatra team goal; Create Lycatra team task; Set Lycatra team state; Claim Lycatra team task; Complete Lycatra team task; Return Lycatra team task; Dissolve a Lycatra team |
| Vault | Check Lycatra Vault status; List Lycatra Vault items; Show one Lycatra Vault item | - | Unlock the Lycatra Vault; Request access to a vault collection; Create a Lycatra Vault login |
| Agent browser | Read the agent browser's current page; Screenshot the agent's browser | - | Open a page in an agent's browser; Click an element in the agent's browser; Fill a field in the agent's browser; Press a key in the agent's browser; Sign in with a vault credential; Sign up with a generated vault credential; Close the agent's browser session |
| Search | Search Lycatra | - | - |
| Domains | List domains; Show a domain | - | Connect a domain; Turn a use on; Stop a use; Check a domain now; Remove a domain; Undo a domain change |
| Shop | Search the shop; Read a product; Compare products; List categories; Read a category's filters; Prepare a cart; One shop's offers; Check a product request | - | Ask for a product |
| Orders | List my orders; Track an order | - | - |
| Checkout | - | Review an order | - |
| Previews | - | - | Manage previews |
| Websites | List websites; Read a website; List the sections a page can hold | - | Open the draft on the real website; Edit a website's draft; Publish a website's draft |
<!-- generated:tools:end -->

Showing a vault item returns its username, notes and visible fields. No tool
returns a password or a two-factor code.

Every tool declares whether it only reads or changes something. Every tool
that changes something, such as creating a page, sending a message or clicking
on a website, is marked destructive, so your app asks you first.

## Privacy and support

- Setup and usage: [lycatra.com/connect](https://lycatra.com/connect)
- Privacy policy: [lycatra.com/privacy](https://lycatra.com/privacy)
- Terms: [lycatra.com/terms](https://lycatra.com/terms)
- Help: [lycatra.com/support](https://lycatra.com/support) or support@lycatra.com

To disconnect, open Settings, Signed-in apps on lycatra.com and disconnect the
app, then remove Lycatra from the app's connectors or plugins. Connecting again
starts a new approval.

