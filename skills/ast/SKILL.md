---
name: ast
description: Use when an agent needs to interact with the Eclipse Agent Studio platform — authentication, workspace management, creating servers, running service jobs, managing data in volumes, skills, MCP servers, and more.
argument-hint: [optional: command context like "login", "create workspace", "run lens design job", etc.]
---

# Eclipse Agent Studio

Agent Studio is a cloud platform for AI-assisted development. Users configure **workspaces** that bundle tools (services), data (volumes), behavior rules, and MCP integrations. From a workspace, users launch **servers** — cloud development environments with a built-in IDE and AI agent (Claude Code). Services are developed, tested, deployed and used **on** servers. Service jobs run **within** workspace context. Volumes mount **to** servers for persistent, shared storage.

---

# 1. Install the CLI

Before running any command, determine which binary to use:

```bash
# 1. Already on PATH
if command -v ast >/dev/null 2>&1; then
    CLI="ast"
# 2. Claude Code skill directory
elif [ -f "$HOME/.claude/skills/ast/bin/ast" ]; then
    CLI="$HOME/.claude/skills/ast/bin/ast"
# 3. Gemini skill directory
elif [ -f "$HOME/.gemini/skills/ast/bin/ast" ]; then
    CLI="$HOME/.gemini/skills/ast/bin/ast"
# 4. Codex skill directory
elif [ -f "$HOME/.codex/skills/ast/bin/ast" ]; then
    CLI="$HOME/.codex/skills/ast/bin/ast"
# 5. Legacy default install location
elif [ -f "$HOME/.local/bin/ast" ]; then
    CLI="$HOME/.local/bin/ast"
# 6. Install from GitHub
elif curl -fsSL https://raw.githubusercontent.com/Eclipse-Space/ast-cli/main/install.sh | bash; then
    CLI="$HOME/.local/bin/ast"
# 7. Offline fallback — build from source (requires git + cargo)
elif command -v cargo >/dev/null 2>&1 || [ -x "$HOME/.cargo/bin/cargo" ]; then
    CARGO="${HOME}/.cargo/bin/cargo"
    command -v cargo >/dev/null 2>&1 && CARGO="cargo"
    git clone https://github.com/Eclipse-Space/ast-cli /tmp/agent-studio-cli 2>&1
    cd /tmp/agent-studio-cli
    $CARGO build --release 2>&1
    CLI="/tmp/agent-studio-cli/target/release/ast"
else
    echo "ERROR: Cannot install ast." >&2
    echo "" >&2
    echo "All install methods failed. To build from source, install the following dependencies:" >&2
    echo "  1. git    — https://git-scm.com/downloads" >&2
    echo "  2. cargo  — curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh" >&2
    echo "" >&2
    echo "Then re-run this script, or build manually:" >&2
    echo "  git clone https://github.com/Eclipse-Space/ast-cli /tmp/agent-studio-cli" >&2
    echo "  cd /tmp/agent-studio-cli && cargo build --release" >&2
    echo "  cp target/release/ast ~/.local/bin/" >&2
    exit 1
fi
```

Use `$CLI` in place of `ast` in all commands below.

## Global Options

These apply to every command:

| Option | Description | Default |
|--------|-------------|---------|
| `--format <json\|table>` | Output format | `json` |
| `--env <prod\|staging\|dev\|local>` | Target environment (env: `AST_ENVIRONMENT`) | `prod` |
| `--api-key <KEY>` | API key, overrides config (env: `AST_API_KEY`) | — |
| `--bearer-token <TOKEN>` | Bearer token, overrides API key (env: `AST_BEARER_TOKEN`) | — |
| `-v, --verbose` | Debug logging | off |
| `AST_ANASYNC_URL` (env only) | Base URL of the local anasync API used by `preauth` and `refresh` — server-only, no platform credential | `http://localhost:8051` |

Auth priority: `--bearer-token` > `--api-key` > config file > keychain token.

`--format` applies everywhere except the `preauth` group and `refresh`, which
are human diagnostics: both default to a readable summary and take their own
`--json` flag.

A failed command normally exits 1 with one JSON object on stderr: `error` (ast's own code), `message`, `hint`, and when the platform answered with GraphQL errors `platform_code`, `extensions` (the first error's whole object, e.g. `reason`, `activeJobs`), `errors` (all of them, when there are two or more) and `data`. `PUBLISH_REFUSED` adds `refusal_code`. `completed_mutations` lists the mutations that had already succeeded (`volumes files delete` names each deleted key there, as `deleteVolumeData(key: "a.txt")`). `outcome` is `not_run` when no GraphQL mutation was sent, or every attempted mutation was refused with every error explicitly saying `notRun: true`; otherwise it is `unknown` (the `skills download-url` request counts as a mutation, since it records an invocation). For `unknown`, inspect current state before retrying: a write may have happened. Commands classified `local_only` always report `unknown`, since they may write through Git, Docker or other APIs. Already-shown setup failures and clap errors keep text output. `TOKEN_EXPIRED` means the platform answered `UNAUTHENTICATED` or HTTP 401.

Through the connector, use `ast_read`, `ast_write` and `ast_delete` (and `run_job` for a persistent-service job). The version 3 manifest from `ast schema commands`
describes command classes, confirmation requirements and delete targets for callers.

---

# 2. Authentication

Both `auth login` and `auth register` use a two-phase OAuth pattern. **This is the first step for any new user.**

## CRITICAL: Always run the background task BEFORE presenting the URL to the user

```
Phase 1: run auth login / auth register  →  exits immediately, prints [INSTANCE_ID] [WAIT_TOKEN]
Phase 2: start auth callback in background IMMEDIATELY  →  blocks on SSE until tokens arrive
Then:    present the URL to the user  →  wait for background task completion notification
```

**Do NOT:**
- Tell the user to "let me know when you've logged in" — the background task handles this automatically
- Ask the user for confirmation before starting the callback — start it immediately after Phase 1
- Poll or check task status manually — you will be notified automatically when it completes

**Do:**
- Start `auth callback` in the background immediately after parsing Phase 1 output
- Present the URL to the user in a friendly, simple way (no raw labels or tech details)
- Wait silently — when the background task completes you are notified automatically
- Read the task output immediately when notified (before doing anything else)

---

## auth login — Existing Account

### Phase 1: Initiate Login

Run synchronously (not in background) — it exits immediately:

```bash
$CLI auth login 2>&1
```

The labels below are printed when stdout is not a terminal (the usual agent shell). If you run `ast` under a pseudo-terminal, set `AST_AGENT=1` (or pass `--format json`); otherwise `auth login` prints a plain link for a person and waits.

#### Expected Output

```
[AUTH_URL] https://keycloak.example.com/realms/eclipse/protocol/openid-connect/auth?client_id=...
[INSTANCE_ID] xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
[WAIT_TOKEN] yyyyyyyy-yyyy-yyyy-yyyy-yyyyyyyyyyyy
[ACTION] Start `auth callback --instance-id xxx --wait-token yyy` in the background, then present AUTH_URL to the user...
```

### Phase 2: Complete Login (Callback)

Start this **immediately after Phase 1, in the background** — before presenting the URL to the user:

```bash
$CLI auth callback \
  --instance-id <INSTANCE_ID_FROM_PHASE_1> \
  --wait-token <WAIT_TOKEN_FROM_PHASE_1> \
  2>&1
```

Use `run_in_background: true` (Bash tool) so the agent continues while the callback waits on SSE.

### Phase 2 Alternative: Non-blocking Status Check

If your client **cannot run background processes**, use `auth poll` instead of `auth callback`. It makes a single GET request and returns immediately:

```bash
$CLI auth poll \
  --instance-id <INSTANCE_ID_FROM_PHASE_1> \
  --wait-token <WAIT_TOKEN_FROM_PHASE_1> \
  2>&1
```

- `[AUTH_COMPLETE]` — tokens stored, user is authenticated (exit code 0)
- `[AUTH_WAITING]` — user hasn't completed browser flow yet (exit code non-zero)
- `[AUTH_FAILED]` — error occurred (exit code non-zero)

Call `auth poll` on your own schedule — retry until you get `[AUTH_COMPLETE]` or `[AUTH_FAILED]`.

### Agent Flow

1. Run `auth login` synchronously — parse `[AUTH_URL]`, `[INSTANCE_ID]`, `[WAIT_TOKEN]`
2. **Immediately** start `auth callback --instance-id <ID> --wait-token <TOKEN>` in the background (or use `auth poll` if background processes are unavailable)
3. Present the login link to the user (see "Presenting to the User" below)
4. Do NOT poll — you will be automatically notified when the background task completes
5. **Immediately read the task output when notified** — before doing anything else
6. Parse `[AUTH_USER]` and tell the user they're logged in

### If Manager Relay Fails

If you see `Warning: Manager relay login failed`, the CLI fell back to the paste-URL flow:

1. Tell the user to open the `[AUTH_URL]`
2. After login, the browser redirects to `http://localhost:9090/?code=...` (page won't load)
3. The user copies that full URL and pastes it into the terminal

---

## auth register — New Account

### Phase 1: Initiate Registration

```bash
$CLI auth register 2>&1
```

#### Expected Output

```
[REGISTER_URL] https://deckard.example.com/register-as/?source=cli&instanceId=xxx&loginUrl=<encoded>
[INSTANCE_ID] xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
[WAIT_TOKEN] yyyyyyyy-yyyy-yyyy-yyyy-yyyyyyyyyyyy
```

### Phase 2: Same `auth callback` (or `auth poll`) command as login

### Agent Flow

1. Run `auth register` synchronously — parse `[REGISTER_URL]`, `[INSTANCE_ID]`, `[WAIT_TOKEN]`
2. **Immediately** start `auth callback --instance-id <ID> --wait-token <TOKEN>` in the background (or use `auth poll` if background processes are unavailable)
3. Present the registration link to the user
4. Do NOT poll — you will be automatically notified when the background task completes
5. **Immediately read the task output when notified** — before doing anything else
6. Parse `[AUTH_USER]` and tell the user they're registered and logged in

### What the User Does in the Browser

1. Opens `[REGISTER_URL]` → Deckard registration form
2. Fills in name, email, password, optional organization → clicks "Create account"
3. Lands on verify email page — checks inbox, clicks the verification link
4. Returns to the verify page (keep this tab open) → clicks **"Continue to Login"**
5. Keycloak login page → logs in with their new credentials
6. Browser shows authentication success page — done

> **Note on email verification:** The verification link in the email goes to Keycloak,
> not back to the Deckard verify page. The user should keep the Deckard verify tab open
> so they can click "Continue to Login" after verifying.

---

## Expected Callback Output (for both login and register)

```
[AUTH_USER] c w (user@example.com) | MyOrg
[AUTH_COMPLETE] Tokens stored. You are authenticated.
```

If the output is unavailable when notified (file cleaned up), fall back to:
```bash
$CLI auth whoami 2>&1
```

---

## Presenting to the User

**IMPORTANT:** The labeled output (`[AUTH_URL]`, `[REGISTER_URL]`, `[INSTANCE_ID]`, etc.) is
for the agent to parse — never show raw labels or technical details to the user.

**For login — before:** show the user something like:

> Please open this link to log in:
>
> https://keycloak.example.com/realms/...
>
> I'm waiting in the background — you'll be signed in automatically once you complete the browser flow.

**For register — before:** show something like:

> Please open this link to create your account:
>
> https://deckard.example.com/register-as/...
>
> After signing up, check your email and click the verification link. I'm waiting in the background — you'll be signed in automatically once you're done.

**After login/register — parse `[AUTH_USER]` and show:**

> You're logged in as c w (user@example.com) on the MyOrg organization.

Keep it simple — no instance IDs, wait tokens, phases, or JSON dumps.

---

## Auth Error Cases

| Output | Meaning |
|--------|---------|
| `AST_MANAGER_URL is not set` | Should not occur with prod defaults — set `AST_ENVIRONMENT=prod` |
| `AST_DECKARD_URL is not set` | Should not occur with prod defaults (register only) |
| `Manager relay returned error` | Management server rejected the request |
| `Invalid wait token — access denied` | Wrong wait_token — re-run Phase 1 |
| `Session expired or not found` | Took too long — re-run Phase 1 |
| `Timed out waiting for authentication` | User didn't complete browser flow within 15 min |
| `Auth failed: Token exchange with Keycloak failed` | Server-side PKCE exchange failed |

## Auth Troubleshooting

- **"Keycloak OAuth is not configured on this server"** — Management server missing `KEYCLOAK_ISSUER` or `KEYCLOAK_CLI_REDIRECT_URI` env vars.
- **"Manager relay request failed: connection refused"** — Management server not running or wrong `AST_MANAGER_URL`. Check: `curl -s $AST_MANAGER_URL/health`
- **"Invalid redirect_uri"** — Manager's callback URL needs to be added to Keycloak `deckard` client's "Valid redirect URIs".
- **Fallback: Direct PKCE Flow** — `export AST_MANAGER_URL="" && $CLI auth login 2>&1`

---

## Auth Architecture (same for both login and register)

```
Agent                   Management Server              Keycloak / Deckard
  |                           |                           |
  | Phase 1: auth login/register                          |
  |-- POST /cli-auth -------->|                           |
  |<-- { url, instanceId,     |                           |
  |      waitToken }          |                           |
  |                           |                           |
  | print [URL] [INSTANCE_ID] [WAIT_TOKEN] → exit Phase 1|
  |                           |                           |
  | Phase 2: auth callback (background)                   |
  |== GET /events/:id =======>| (SSE connection held open)|
  |    ?token=waitToken       |                           |
  |                           |                           |
  | [present URL to user]                                 |
  |                           |                           |
  |  [user opens url in browser] ----------------------->|
  |  [user completes flow]                                |
  |                           |<-- GET /callback?code= ---|
  |                           |-- POST /token (PKCE) ---->|
  |                           |<-- { access_token } ------|
  |                           |                           |
  |<== SSE push: { success,   | (instant delivery)        |
  |     token, refreshToken } |                           |
  |                           |                           |
  | stores tokens, sets org   |                           |
  | background task exits 0   |                           |
  | → agent notified → tells user they're authenticated   |
```

---

# 3. Onboarding the User

After authentication, get the user into a running server as fast as possible. **The server URL is the deliverable of onboarding — not the workspace ID.** Do not explain all platform concepts upfront. Do not list all available features. Do not ask "what would you like to do next?" — the next step is always: open the IDE.

## Post-Auth Checklist (follow this exactly)

### Step 1: Confirm organization context

1. Run `organizations get --format table`
2. If the user belongs to **multiple organizations**, list them and ask which one to use
3. Switch if needed with `organizations use --organization-id <ORG_ID>`

**Do not skip this step.** If you default to the wrong org, everything downstream is wrong.

**Important:** Once the organization is confirmed, use `--organization-id <ORG_ID>` on all subsequent commands to scope results to that org. Without it, queries return resources across ALL organizations the user belongs to.

### Step 2: Find or create a workspace

1. Run `workspaces get --organization-id <ORG_ID> --format table`
2. If the user **has workspaces**, ask which one they want to use (or if they want a new one)
3. If the user **has no workspaces**, create one with `workspaces create`
4. If creating a new workspace, ask only for a name and brief description — keep it simple

### Step 3: Get the server URL (this is the goal)

1. Run `servers get --format table`
2. Find the server associated with the workspace (a server auto-starts when a workspace is created)
3. If the server is running, construct the URL: `https://<editorId>.tyrell-proxy.studio.eclipse.space/#/workspace`
4. If the server is stopped, start it with `servers start --editor-id <EDITOR_ID>`, then construct the URL
5. **Present the server URL to the user immediately.** This is the deliverable.

### Step 4: Hand off

After giving the URL, say something like:

> Your workspace "lens-design" is ready, and a server is running for you.
>
> Open your IDE here:
> https://ed-1234567890.tyrell-proxy.studio.eclipse.space/#/workspace
>
> Once you're in, your AI assistant can help you find and use services, work with data, and more.

**Do NOT:**
- List all platform features or available commands
- Ask "what would you like to do next?" — the next step is opening the IDE
- Show workspace IDs, org IDs, or other technical details unless the user asks

**Do:**
- Make the URL prominent and clickable
- Keep the message short and actionable
- Signal that more capabilities are available inside the IDE without listing them all

## Example: Ideal Onboarding Interaction

```
User: Can you help me get started with Eclipse Agent Studio?

Agent: [resolves CLI, checks auth — already logged in]

       Welcome back, Ethan! You're authenticated.

       You belong to multiple organizations:
       - Eclipse Agent Studio
       - Nullspace

       Which organization would you like to work in?

User: Eclipse Agent Studio

Agent: [switches org, checks workspaces — none found]

       You don't have any workspaces yet in this org.
       Shall I create one? What will you use it for?

User: Create a new one for lens design

Agent: [creates workspace, checks servers, constructs URL]

       Your workspace "lens-design" is ready, and a server is
       running for you.

       Open your IDE here:
       https://ed-1773262942743.tyrell-proxy.studio.eclipse.space/#/workspace

       Once you're in, your AI assistant can help you find and use
       services, work with data, and more.
```

Notice: no feature dump, no "what next?", no IDs shown. The user goes from zero to a running IDE in four exchanges.

## After Onboarding: Teach by Doing

Once the user is on a server, introduce concepts **only when the user's current task requires it**:

| User wants to... | Introduce... | How |
|---|---|---|
| Work with data or files | **Volumes** | Create/upload a volume, turn it on in the workspace, show mount path |
| Use a tool or run a job | **Services** | Browse available services, turn one on in the workspace, run a job with it |
| Change how the AI behaves | **Rules** | Show current rules, edit workspace rules |
| Connect external tools (Slack, GitHub, etc.) | **MCP Configs** | Add an MCP server config to the workspace |
| Store API keys securely | **Secrets** | `secrets create --value-stdin --workspace-id <ID>`, explain it becomes an env var |
| Build a custom tool | **Service development** | Walk through scaffold → build → test → deploy on the server |
| Share with teammates | **Members** | Add members to the org or share workspace access |
| Reuse prompts or workflows | **Skills** | Explain skills, show how to create one or turn one on in the workspace |
| Add a marketplace Claude Code plugin | **Plugins** | `plugins add --name <name>[@<marketplace>]`, then `resources enable --type plugin --ids <ID> --workspace-id <ID>` |
| Add a custom Claude Code plugin | **Plugins** | `plugins upload --file <dir>`, then `resources enable --type plugin --ids <ID> --workspace-id <ID>` |
| Change or remove a Claude Code plugin | **Plugins** | `plugins get --mode organization`, `resources enable\|disable --type plugin --ids <ID> --workspace-id <ID>` / `plugins edit --description`, `plugins delete --plugin-id <ID>` |

**Always frame concepts in terms of the user's goal**, not as abstract platform features. For example:
- Good: "To get your data onto the server, we'll create a volume — think of it as a shared folder."
- Bad: "Volumes are persistent storage containers that can be shared across workspaces."

## If the User Asks for a Tour

If the user explicitly asks to understand the platform or wants a walkthrough, start from one of their workspaces (`workspaces get`), preferably one that already has services, volumes and rules on, so they can see everything working together before learning the individual pieces.

Walk them through what's set up there:
1. "This workspace has **service X** turned on — that's a tool the AI can run for you."
2. "It has a **volume** mounted with sample data — you'll find it at `/workspace/volumes/<name>/`."
3. "The **workspace rules** are set to guide the AI to focus on Y."

Learning by inspecting a working workspace is more effective than reading definitions.

---

# 4. Understanding the Platform

Reference material for the agent — the concepts and URL patterns needed to help users effectively.

## Platform Hierarchy

```
Organization
├── Members (roles: admin, member)
├── Organization Services (containerized tools, shared catalog)
├── Organization Volumes (shared storage across workspaces)
├── Organization Rules (company-wide agent behavior)
├── Organization MCP Configs (company-wide mcp configurations)
├── Organization Agent Skills (company-wide shared skills)
├── Organization Secrets (shared env vars)
└── Organization Workspaces (project configurations)
     ├── Workspace Services → agent can invoke their tools
     ├── Workspace Volumes → mounted to servers
     │   ├── Workspace Volume (auto-created, scoped to workspace)
     │   └── Organization Volumes (turned on in the workspace)
     ├── Workspace Rules (project-specific agent guidance)
     ├── Workspace MCP Configs (on or off here)
     ├── Workspace Secrets (project-specific env vars)
     └── Workspace Servers (cloud dev environments, 1+ per workspace)
          ├── Configured Agent (Tyrell - browser only, Claude Code, Codex, Gemini, etc.)
          │   ├── Agent Context (primed with combined rules)
          │   ├── Agent MCP (ability to run service jobs, develop services, update rules, use custom MCPs, etc.)
          │   └── Agent Skills (reusable prompt packages that extend agent capabilities for specific tasks)
          ├── Web IDE (browser, no setup needed)
          ├── Desktop IDE (VS Code, Cursor, Windsurf via SSH)
          ├── Mounted volumes at /workspace/volumes/<volume-name>/
          ├── Injected secrets as environment variables
          └── Docker runtime for service development
```

### Key Concepts

- **Organizations** are shared team spaces on the platform. Members share services, volumes, rules, and billing. Users can belong to multiple organizations — always confirm the user is operating in the correct org context before taking actions (use `organizations get` to list, `organizations use` to switch).
- **Workspaces** are configurations — they define what tools, data, and rules are available. Creating a workspace auto-starts a new server.
- **Servers** are where all work happens. Services are used here, volumes are accessible here, the AI agent runs here. Think of them as cloud dev machines.
- **Services** are containerized tools with defined inputs/outputs that agents can invoke. They must be on in a workspace before use or developed on the server. Two types: **standard** (run on-demand on the server, terminate after) and **persistent** (run continuously on its own server).
- **Volumes** are persistent storage shared across servers/workspaces. Organization volumes can be shared; workspace volumes are auto-created and scoped. Mount path: `/workspace/volumes/<volume-name>/`.
- **Rules** are text instructions compiled into the agent's context at startup. Hierarchy (broadest → most specific): Organization → User → Service → Workspace.
- **MCP Configs** extend agent capabilities by connecting additional MCP servers. Library configs start Off in every workspace; personal and workspace configs start on.
- **Secrets** are environment variables injected into servers, useful for API keys.

---

## URL Patterns & Entity Resolution

### Deckard UI URLs (Web Dashboard)

| Resource | URL Pattern |
|----------|-------------|
| Organization home | `https://studio.eclipse.space/<organizationId>/` |
| Workspace | `https://studio.eclipse.space/<organizationId>/workspaces/<workspaceId>/` |
| Agent library | `https://studio.eclipse.space/<organizationId>/resources` |
| Agent resource | `https://studio.eclipse.space/<organizationId>/agent-resources/<type>/<resourceId>`, where `<type>` is `rule`, `skill`, `mcp_server`, `plugin`, `service`, `secret` or `volume` |
| Volume folder | `https://studio.eclipse.space/<organizationId>/agent-resources/volume/<volumeId>?path=<folder>` (`<folder>` URL-encoded, e.g. `results%2Frun-1`) |

### Server URLs (Browser IDE)

| Resource | URL Pattern |
|----------|-------------|
| Web IDE | `https://<editorId>.tyrell-proxy.studio.eclipse.space/#/workspace` |

### ID Formats

All entity IDs (organization, workspace, volume, service, editor) use UUID format: `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`

### Extracting IDs from User-Provided URLs

When a user provides a URL, parse out the relevant IDs:

| URL | Extracted IDs |
|-----|---------------|
| `https://studio.eclipse.space/abc123-…/workspaces/def456-…/` | organizationId=`abc123-…`, workspaceId=`def456-…` |
| `https://studio.eclipse.space/abc123-…/agent-resources/volume/ghi789-…?path=results` | organizationId=`abc123-…`, volumeId=`ghi789-…`, folder=`results` |
| `https://studio.eclipse.space/abc123-…/agent-resources/skill/jkl012-…` | organizationId=`abc123-…`, skill id=`jkl012-…` (the path segment after `agent-resources` names the type) |
| `https://studio.eclipse.space/abc123-…/volumes/ghi789-…/` (older link; the page no longer exists) | organizationId=`abc123-…`, volumeId=`ghi789-…` |
| `https://xyz789-….tyrell-proxy.studio.eclipse.space/#/workspace` | editorId=`xyz789-…` |

### Validating User Input

If a user provides a URL that doesn't match the patterns above:
1. Explain the expected URL format for what they're trying to do
2. Ask them to copy the URL from their browser address bar while on the relevant page in Deckard
3. Or use `$CLI workspaces get --format table` / `$CLI servers get --format table` to look up the correct IDs

**Never guess or fabricate IDs.** Always verify with the CLI or ask the user.

---

# 5. Common Workflows

## Onboarding — New User

```bash
# Register and authenticate
$CLI auth register       # two-phase flow (see Auth section above)
$CLI auth whoami         # verify identity

# Explore the platform
$CLI organizations get --format table   # see your org(s)
$CLI workspaces get --format table      # list workspaces

```

After registration, guide the user to create their first workspace.

## Onboarding — Existing User

```bash
$CLI auth login          # two-phase flow (see Auth section above)
$CLI auth whoami         # verify identity
$CLI workspaces get --format table   # list workspaces
$CLI servers get --format table      # check server status
```

If the user provides a Deckard URL, parse the IDs (see URL Patterns above) and use them directly.

## Full Workflow: Workspace → Server → Work

```bash
# 1. Create workspace (auto-starts a server)
$CLI workspaces create \
  --organization-id <ORG_ID> \
  --name "My Workspace" \
  --description "Description"

# 2. Turn services on in the workspace
$CLI services get --format table                # browse services; Tags and Category (label) columns show each service's labels
# for tag lookups use the default JSON (tags, category, categoryLabel), e.g. | jq '.getServices[] | select(.tags | index("cfd"))'
$CLI resources enable --type service \
  --workspace-id <WS_ID> \
  --ids <SERVICE_ID>

# 3. Turn volumes on in the workspace
$CLI volumes get --organization-id <ORG_ID> --format table   # list volumes
$CLI resources enable --type volume \
  --workspace-id <WS_ID> \
  --ids <VOL_ID>

# 4. Check server status (one was auto-created with the workspace)
$CLI servers get --format table

# 5. If no running server, start one
$CLI servers start --editor-id <EDITOR_ID>

# 6. User opens the IDE:
#    Browser: https://<editorId>.tyrell-proxy.studio.eclipse.space/#/workspace
#    Desktop: VS Code / Cursor / Windsurf via SSH (requires SSH keys in Profile)

# 7. From within the IDE, the agent can:
#    - Develop services (Docker build/test/deploy)
#    - Run service jobs
#    - Access volume data at /workspace/volumes/<volume-name>/
#    - Use all services that are on in the workspace as tools
```

## Create and Upload to a Volume

```bash
# Create an organization volume
$CLI volumes create \
  --organization-id <ORG_ID> \
  --name "My Data"

# Upload files (multipart + resumable above 50 MiB; re-run to resume after an interruption)
$CLI volumes files upload \
  --volume-id <VOL_ID> \
  --file /path/to/file.json \
  --key results/file.json

# Download files (nested keys work; directory structure is preserved under
# --output-dir since 0.1.4 — pass --flat for the old basename-only layout)
$CLI volumes files download \
  --volume-id <VOL_ID> \
  --keys sim-runner/jobs/<SIM_ID>/results/out.bin \
  --output-dir ./results

# Presign for external tools (bare URL on stdout with --format table; expires in 24 h)
aria2c -x16 "$($CLI volumes files download-url --volume-id <VOL_ID> --key results/out.bin --format table)"

# Turn it on in a workspace (makes it available on servers at /workspace/volumes/My Data/)
$CLI resources enable --type volume \
  --workspace-id <WS_ID> \
  --ids <VOL_ID>
```

## Run a Persistent-Service Job (e.g. a solver)

```bash
# Which persistent service runs what — ids, default volume, workspace and tool names —
# with this environment's ids (never copy ids from a document)
$CLI persistent-services get --organization-id <ORG_ID>
# One service in detail, by id or exact name: tools, inputs, gaps
$CLI persistent-services get --name <SERVICE_NAME>

# Submit — volume paths in inputs use the volume UUID; queues even if stopped
$CLI persistent-services jobs create \
  --persistent-service-id <PS_ID> \
  --workspace-id <WS_ID> \
  --volume-ids <VOLUME_UUID> \
  --payload '{"tool": "hfss_solve", "inputs": {"project_file": "/workspace/volumes/<VOLUME_UUID>/in.aedt"}}'

# Wait for finalizedAt; exit 0 means the read succeeded, even for a failed job
$CLI persistent-services jobs get --ps-job-id <PS_JOB_ID> --wait 120
```

## Service Development Lifecycle (on a server)

Services are developed **on servers** inside the IDE:

1. **Scaffold** — Use templates from `~/.agent-studio/templates` or ask the agent
2. **Configure** — Edit `service.yaml` (tools, inputs, outputs; optional top-level `rules:` for the agent-facing document; mark a tool's file inputs `format: file-path` and its output folder `format: output-dir`). The service's name and description are settings: change them with `ast services edit`
3. **Implement** — Write tool handlers, `entrypoint.py`, Dockerfile
4. **Build** — `docker build -t my-service -f .devcontainer/Dockerfile .`
5. **Test locally** — `docker run -e payload='{"tool":"...","inputs":{...}}' -v /workspace:/workspace -u $(id -u):$(id -g) my-service`
6. **Publish** — Commit in the service's Git copy and run `ast services publish` (or the editor's publish tool)

GPU support: add `--gpus all` to docker run. Mount source code for rapid iteration without full rebuilds.

---

# 6. CLI Reference

## auth — Authentication

| Command | Required Options | Description |
|---------|-----------------|-------------|
| `auth login` | — | OAuth2 PKCE login (two-phase, see above) |
| `auth logout` | — | Clear stored credentials and revoke this machine's Git tokens (every platform) |
| `auth whoami` | — | Show current user info |
| `auth register` | — | Register new account (two-phase, see above) |
| `auth callback` | `--instance-id`, `--wait-token` | Complete two-phase auth (run in background) |
| `auth poll` | `--instance-id`, `--wait-token` | Non-blocking auth check (single request, returns immediately) |
| `auth claude-token setup` | — | Store the person's long-lived Claude login as their own secret `CLAUDE_CODE_OAUTH_TOKEN`; a second run replaces it |
| `auth claude-token status` | — | Say whether the person's Claude login is stored; never shows it |

Options for `auth login`: `--interactive` (open browser directly).

`auth claude-token setup` needs a person at a terminal: the Claude sign-in happens in their browser, so an agent cannot do that step. Never ask the person to paste the token into chat. Use `auth claude-token status` to check whether a login is stored.

A completed sign-in (`login --interactive`, `callback` or `poll`) also sets up Git for that platform's Git server: a token for this machine and platform, served to Git by the hidden `auth git-credential` helper. Each platform keeps its own Git login, and a Git command (`clone`, `publish`) uses the one of the platform it targets; with none and no sign-in to that platform it fails with `AUTH_REQUIRED` and names the `ast auth login --env …` to run. On an editor, its own platform's Git commands use the editor's Git login, with no sign-in needed.

## organizations — Organization management

| Command | Required Options | Optional |
|---------|-----------------|----------|
| `organizations get` | — | `--organization-id`, `--limit` (50), `--cursor`, `--fields` |
| `organizations edit` | `--organization-id`, `--name` | — |
| `organizations use` | — | `--organization-id` or `--interactive` (one required) |


## workspaces — Workspace management

| Command | Required Options | Optional |
|---------|-----------------|----------|
| `workspaces get` | — | `--organization-id`, `--workspace-id`, `--limit` (50), `--cursor`, `--fields`, `--text` and `--tag` (repeatable) |
| `workspaces create` | `--organization-id`, `--name` | `--description`, `--tags`, `--volume-ids` (repeat) |
| `workspaces edit` | `--workspace-id` | `--name`, `--description`, `--tags` |
| `workspaces delete` | `--workspace-id` | — |
| `workspaces members add` | `--workspace-id`, `--emails` (repeat) | — |
| `workspaces members remove` | `--workspace-id`, `--emails` (repeat) | — |
| `workspaces duplicate` | `--workspace-id` | `--name`, `--description`, `--objective`, `--tags`, `--service-ids`, `--volume-ids` |
| `workspaces transfer` | `--workspace-id`, `--email` | — |
| `workspaces thumbnail-upload-url` | `--workspace-id` | — |
| `workspaces edit-thumbnail` | `--workspace-id`, `--thumbnail` | — |
| `workspaces repos add` | `--workspace-id`, `--url` | `--ref`, `--path`, `--description` |
| `workspaces repos remove` | `--workspace-repo-id` | — |

On an editor, `--workspace-id` falls back to `AST_WORKSPACE_ID` (the editor's own workspace) when it is left out, for
`workspaces members add/remove`, `transfer`, `thumbnail-upload-url`, `edit-thumbnail`, `duplicate` and `repos add`: give it explicitly to act on another workspace.
A required id or email given empty is refused locally (`EMPTY_ARGUMENT`, exit 1, no request); a usage error exits 2.
An omitted option is not sent. None of these has a `--no-` form.

Options of the members, duplicate and transfer commands:

| Option | Default when omitted | Unit and rules | Empty |
|--------|---------------------|----------------|-------|
| `members add/remove --emails` (repeat) | — | matched in any case | `[]` (no change) |
| `duplicate --name` | "Getting Started" | — | `""` (the default) |
| `duplicate --description` | "A simple workspace for getting started." | — | `""` (the default) |
| `duplicate --objective` | "A sandbox workspace." | — | `""` (the default) |
| `duplicate --tags`, `--service-ids` (repeat) | none | services are attached to the copy | `[]` |
| `duplicate --volume-ids` (repeat) | none | the source's workspace-volume ID copies its files, in the background; other volumes are attached | `[]` |
| `transfer --email` | — | an account in the organization | refused |
| `edit-thumbnail --thumbnail` | — | a key inside the workspace's own files, as `thumbnail-upload-url` answers it; not a local path, never fetched by ast | refused |
| `repos add --url` | — | `https://host/owner/repo` or `git@host:owner/repo`, at most 500 characters; stored, not fetched | refused |
| `repos add --ref` | the default branch | a git ref, at most 200 characters | `""` (none) |
| `repos add --path` | the whole repository | a folder **inside the repository** (relative, no `..`), at most 300 characters; not a path on this machine | `""` (the whole repository) |
| `repos add --description` | none | text | `""` (none) |
| `repos remove --workspace-repo-id` | — | the `workspaceRepoId` that `repos add` answered | refused |

- `members add` adds every email that matches an account in the organization, saves, and only then fails
  `BAD_USER_INPUT` if any did not, naming those emails and the ones added (`extensions` `notAdded` and `added`).
- `members remove`: the owner can remove anyone; anyone else only themselves, with one email. An email with no account is
  not skipped: the others are removed, then the call fails `BAD_USER_INPUT`, naming it and the ones removed (`extensions`
  `notRemoved` and `removed`).
- `duplicate` copies the rules at once and the workspace volume's files in the background (see `--volume-ids`), and
  neither copy reports a failure: check the new workspace before relying on them.
- `repos add` answers the repository with its `slug` (the clone folder name). Through the connector `repos add` is
  refused `NOT_THROUGH_CONNECTOR` (`--url`), and `repos remove` `UNKNOWN_COMMAND`, until graphql-api's connector rules
  classify it.
- `transfer` makes the target the owner and a member, and gives them all the workspace's servers. You are not
  added as a member, so you lose access unless you already were one. An address with no account is refused `BAD_USER_INPUT` and nothing changes.
  Transfer to yourself is not a no-op: it adds you as a member, updates the workspace's updated time, and gives the
  workspace's servers' API keys a 7-day expiry.
- `thumbnail-upload-url` answers `{ key, url }`: a PUT link valid for 1 h and the key it stores to. The table format
  prints only the link. PUT a PNG to it (ast reads no local file), then run `edit-thumbnail --thumbnail <key>`. The
  image must be inside the workspace's own files; the platform refuses any other key (`FORBIDDEN`), and a key with no
  object behind it (`NOT_FOUND`). Both need the right to open the workspace.

## members — Member management

| Command | Required Options | Optional |
|---------|-----------------|----------|
| `members get` | `--organization-id` | `--limit` (50), `--cursor` |
| `members add` | `--organization-id`, `--email`, `--role` | — |
| `members remove` | `--organization-id`, `--email` | — |
| `members edit` | `--organization-id`, `--email`, `--role` | — |

Role values: `admin`, `member`.

## volumes — Volume management

| Command | Required Options | Optional |
|---------|-----------------|----------|
| `volumes get` | — | `--volume-id`, the shared get flags (see **The flags every type shares**), `--fields` (e.g. `volumeId,permission`) |
| `volumes create` | `--name` | `--organization-id` (default: `AST_ORGANIZATION_ID`, then `ast orgs use`), `--description`, `--tags`, `--category` |
| `volumes edit` | `--volume-id` | `--name`, `--description`, `--tags` (replaces the set), `--category`, `--no-category` |
| `volumes delete` | `--volume-id` | — |

`volumes get --organization-id` lists the Library's volumes; a workspace's own volumes are listed with `--mode workspace --workspace-id`. `volumes get --workspace-id` lists what the workspace's servers get: the volumes on there, or used by a service that is on there. Turn a volume on or off in a workspace with `resources enable|disable --type volume`.

## volumes files — Volume data operations

| Command | Required Options | Optional |
|---------|-----------------|----------|
| `volumes files get` | `--volume-id` | `--keys` (exact lookup, repeatable), `--dir`, `--recursive` (bare flag), `--limit` (50), `--cursor` |
| `volumes files upload` | `--volume-id`, `--file` | `--key`, `--no-resume` |
| `volumes files download` | `--volume-id`, `--keys` (repeatable) | `--output-dir`, `--flat` |
| `volumes files delete` | `--volume-id`, `--keys` (repeat; at least one) | — |
| `volumes files download-url` | `--volume-id`, `--key` | — |
| `volumes files upload-url` | `--volume-id`, `--key`, `--size` (bytes) | — |
| `volumes files finalize-upload` | `--key` | `--upload-id`, `--parts <n>:<eTag>` (repeatable) |
| `volumes files share` | `--volume-id`, `--key` | `--expires-in` |
| `volumes files revoke-share` | `--share-id` | — |
| `volumes files request-archive` | `--volume-id` | `--keys` (repeatable), `--dir`, `--expires-in` |
| `volumes files cancel-archive` | `--job-id` | — |
| `volumes files move` | `--volume-id`, `--source`, `--key` | — |
| `volumes files thumbnail-upload-url` | `--volume-id`, `--key` | — |

Notes:
- Uploads stream in 50 MiB parts; files above 50 MiB use multipart with a resume
  checkpoint under `~/.ast/uploads/` — an interrupted upload picks up where it
  left off on re-run (`--no-resume` forces a fresh start).
- Downloads look up keys exactly (nested keys like `sim-runner/jobs/<id>/results/x`
  work), stream to disk, and preserve the key's directory structure under
  `--output-dir` (since 0.1.4). `--flat` restores the pre-0.1.4 layout: every
  file lands directly in `--output-dir` under its basename.
- `download-url --format table` or `upload-url --format table` prints the bare URL(s) on stdout for shell composition,
  e.g. `aria2c -x16 "$($CLI volumes files download-url --volume-id <V> --key <K> --format table)"`.
  Download URLs expire after 24 h. For multipart PUT sizes, table format prints
  one part URL per line on stdout with `uploadId`/`partSize` and the finalize
  command on stderr. `--format json` (default) returns the full contract; for
  multipart PUT it includes `urls[]`, `partSize`, `uploadId`, and the exact
  `finalize-upload` command to run afterwards.
- `finalize-upload` registers an object uploaded via presigned PUT — until it runs, the
  object does not appear in `volumes files get`. Uploads via `volumes files upload`
  finalize automatically.
- In `share`, `revoke-share`, `request-archive`, `cancel-archive`, `move` and `thumbnail-upload-url`,
  a required id or key given empty is refused locally (`EMPTY_ARGUMENT`, exit 1, no request)
  and a usage error exits 2. An omitted option is not sent; none has a `--no-` form.

Options of the share, archive, move and thumbnail commands:

| Option | Default when omitted | Unit and rules | Empty |
|--------|---------------------|----------------|-------|
| `share --key` | — | a file's key; a folder cannot be shared | refused |
| `share --expires-in` | 86400 | seconds, 300 to 604800; the platform refuses others (`platform_code` `BAD_USER_INPUT`) | usage error |
| `revoke-share --share-id` | — | the `shareId` that `share` answered | refused |
| `request-archive --keys` (repeat) | every file under `--dir` | a file, or a folder ending in `/` | `[]` (same as omitted) |
| `request-archive --dir` | the volume root | zip entry names are relative to it | `""` (the root) |
| `request-archive --expires-in` | 3600 | seconds the link lasts once the archive is built | usage error |
| `cancel-archive --job-id` | — | the `jobId` that `request-archive` answered | refused |
| `move --source` | — | current key; a folder must end in `/` | refused |
| `move --key` | — | new key | refused |

- A share link is public: anyone holding it can download the file until it expires or
  is revoked. Only `share` answers the `shareId`, and no command lists shares, so keep it.
- Repeat the same `request-archive` to poll: once the archive is ready the answer carries
  the download link. `cancel-archive` fails (exit 1) when the job finished first.
- `move` needs a trailing `/` on a folder. It is refused, and nothing moves, when `--source`
  does not exist or names a folder without `/` (`platform_code` `NOT_FOUND`; for a folder, the
  message says to add the `/`), or when `--key` already exists as a file or folder (`CONFLICT`).
- `thumbnail-upload-url` answers a PUT link valid for 24 h; PUT a PNG to it, there is no
  finalize step. `--format table` prints the bare URL. The platform may not show an
  uploaded thumbnail yet.

## services — Service management

| Command | Required Options | Optional |
|---------|-----------------|----------|
| `services get` | — | `--service-id`, the shared get flags (see **The flags every type shares**), `--fields` |
| `services create` | `--name` | `--organization-id`, `--description`, `--instance-type`, `--tags`, `--category`. Creates only the record and prints `services clone <id>` to run next |
| `services clone` | `<name-or-id>` | `--organization-id`, `--dir` (default `./<name>`). Creates `<user>-<machine>-develop` |
| `services edit` | `--service-id` | `--name`, `--description`, `--instance-type`, `--tags` (replaces the set), `--add-tags`, `--remove-tags`, `--category`, `--no-category` |
| `services delete` | `--service-id` | — |
| `services publish` | run in the service's Git copy (the folder's remote names the service; elsewhere it is refused with `NOT_A_GIT_COPY`) | `--service`, `--path`, `--dockerfile`, `--yes`, `--log-file`, `--test-build` (local build, no sign-in), `--no-poll`, `-m/--message` |
| `services rollback` | `--version`; `--service-id` outside the service's Git copy | `--yes` (no confirmation; needed where there is no terminal, else exit 2), `--no-poll` |
| `services publish-status` | `--job-id` | — |
| `instance-types get` | — | `--instance-type` |

**Publishing:** in a Git copy, `services publish` refuses uncommitted changes (commit them, or try them with `--test-build`), pushes your branch, publishes its last commit and follows the job; afterwards the branch starts again from the new main (after `--no-poll`, `publish-status` run in the same Git copy does that; run elsewhere, or for another service's or skill's job, it only reports and leaves the folder as it is). A refusal is `{"error": "PUBLISH_REFUSED", "message": "CODE: what to do", "refusal_code": "CODE"}`; under `--format json` progress lines go to stderr; a failed build is `PUBLISH_FAILED` with the build log link. A network error or a gateway's 502/503/504 while following is tried again for about a minute; if the server stays out of reach the error is `PUBLISH_STILL_RUNNING`: the publish may still be running or may have finished, so follow it with the `ast services publish-status --job-id <job>` the message names.

**Service types:**
- **Standard** — run on-demand, complete task, terminate. Good for batch processing and isolated jobs.
- **Persistent** — run continuously alongside servers, maintain state. Good for APIs and stateful operations.

## persistent-services — Persistent service management (lifecycle + jobs)

| Command | Required Options | Optional |
|---------|-----------------|----------|
| `persistent-services get` | — | `--persistent-service-id` or `--name` (detail; `--name` is an exact match and not accepted with `--fields`), `--rules` (include README; needs `--persistent-service-id` or `--name`, and is not accepted with `--fields`), `--organization-id` (default: `AST_ORGANIZATION_ID`, then the configured org), `--workspace-id` (narrows; not read from env), `--limit` (50), `--cursor`, `--fields` (raw selection) |
| `persistent-services start` | `--persistent-service-id` | — |
| `persistent-services stop` | `--persistent-service-id` | `--confirmed-job-ids` (repeatable) |
| `persistent-services restart` | `--persistent-service-id` | `--confirmed-job-ids` (repeatable) |
| `persistent-services create` | `--service-id`, `--workspace-id` (or `AST_WORKSPACE_ID`) | `--default-volume-name`, and the settings below |
| `persistent-services edit` | `--persistent-service-id` | `--ami`, `--upgrade-to-version`, the settings below, `--no-health-check-port`, `--no-health-check-interval-seconds`, `--no-health-check-timeout-seconds`, `--no-health-check-failure-threshold`, `--no-service-timeout` |
| `persistent-services delete` | `--persistent-service-id` | `--confirmed-job-ids` (repeatable) |
| `persistent-services instances restart` | `--persistent-service-id`, `--instance-id` | `--confirmed-job-ids` (repeatable) |
| `persistent-services instances delete` | `--persistent-service-id`, `--instance-id` | — |
| `persistent-services add-to-workspace` | `--persistent-service-ids` (repeatable) | `--workspace-id` (or `AST_WORKSPACE_ID`) |
| `persistent-services remove-from-workspace` | `--persistent-service-ids` (repeatable) | `--workspace-id` (or `AST_WORKSPACE_ID`) |
| `persistent-services jobs cancel-all` | `--persistent-service-id` | `--statuses` (repeatable), `--editor-id`, `--confirmed-job-ids` (repeatable) |
| `persistent-services jobs create` | `--persistent-service-id`, exactly one of `--payload`, `--payload-file`, or `--tool` with `--inputs` | `--workspace-id`, `--volume-ids` (UUID, repeatable), `--editor-id`, `--job-id` (UUID) |
| `persistent-services jobs get` | — | `--ps-job-id`, `--wait [seconds]`, `--organization-id`, `--workspace-id`, `--persistent-service-id`, `--status`, `--mine`, `--since`, `--limit` (50), `--cursor` |
| `persistent-services jobs logs` | `--ps-job-id` | `--cursor`, `--direction OLDER|NEWER`, `--limit-bytes` |
| `persistent-services jobs results` | `--ps-job-id` | — |
| `persistent-services jobs cancel` | `--ps-job-id` | — |
| `persistent-services jobs delete` | `--ps-job-id` | — |

### Options of the new commands

`--opt value` or `--opt=value`. A list repeats the option once per value. **Omitted**: not sent (on `update`,
left as saved). **Empty**: a String sends `""`; a list given one empty value sends `[]`; an Int or Boolean
empty value is a usage error (exit 2); an empty required id is refused locally (`EMPTY_ARGUMENT`). Int is a
32-bit decimal; Boolean is `true` or `false`. `--no-<option>` sends null. `create` launches its first server
at once.

| Option | Type | Default on create | Unit | Bounds and rules | Null (`--no-...`) |
|--------|------|-------------------|------|------------------|-------------------|
| `--name` | String | the service's name, then `-2`, `-3` | — | unique per service; a clash is `CONFLICT` | — |
| `--default-volume-id` | String | a new volume `<name> Default Volume` | — | a writable volume of the org; not with `--default-volume-name` (create) | — |
| `--default-volume-name` (create) | String | as above | — | a name the org holds is `CONFLICT` | — |
| `--instance-type` | String | `t3.medium` | EC2 type | not checked by ast | — |
| `--concurrent-requests` | Int | 1 | jobs per server | — | — |
| `--max-queue-size` | Int | 100 | jobs | a job is refused once this many are active | — |
| `--startup-script` | String | none | script text | saved only | — |
| `--startup-payload` | String (JSON) | none | — | must parse as JSON (checked before sending); empty clears it | — |
| `--health-check-enabled` | Boolean | false | — | `true` needs a port | — |
| `--health-check-port` | Int | none | port | 1-65535 | `--no-health-check-port` (update; refused while the check is on) |
| `--health-check-endpoint` | String | `/health` | URL path | empty falls back to `/health` | — |
| `--health-check-interval-seconds` | Int | 60 | s | — | update: `--no-...` resets to 60 |
| `--health-check-timeout-seconds` | Int | 5 | s | — | update: `--no-...` resets to 5 |
| `--health-check-failure-threshold` | Int | 3 | checks in a row | — | update: `--no-...` resets to 3 |
| `--service-timeout` | Int | none (manager uses 300) | s per job | — | update: `--no-service-timeout` clears it |
| `--disk-size-gb` | Int | deployment default (300) | GB | 100-1024; on update it can only grow, and a server's disk changes at most once per 6 h | — |
| `--disk-iops` | Int | 3000 | IOPS | 3000-16000 | — |
| `--disk-throughput` | Int | 125 | MiB/s | 125-1000, at most a quarter of the IOPS | — |
| `--license-profile-ids` (repeatable) | String list | none | license-profile ids | the org must be allowed; empty list removes license access | — |
| `--min-instances` | Int | 1 | servers kept in the pool, running or stopped | 1 <= min <= max <= the deployment's limit (10) | — |
| `--max-instances` | Int | 1 | servers | as above | — |
| `--idle-minutes` | Int | 30 | min | 1-35791394 | `--no-idle-minutes`: never stop idle servers |
| `--scale-in-minutes` | Int | 30 | min | at least 1 | — |
| `--ami` (update) | String | — | image id | saved only | — |
| `--upgrade-to-version` (update) | Int | — | version | a released version of the service, older or newer | — |
| `--instance-id` | String | — | — | the server's `instanceId`, printed by `persistent-services get --persistent-service-id <ID>`; not the EC2 id | — |
| `--statuses` (cancel-all, repeatable) | String list | queued, starting, running | — | allowed: queued, starting, running; `running` also covers `starting` | — |
| `--editor-id` (cancel-all) | String | every editor's jobs | — | — | — |
| `--persistent-service-ids` (repeatable) | String list | — | — | each a live service of the workspace's org | — |

`--confirmed-job-ids` (on `stop`, `restart`, `instances restart`, `delete` and `jobs cancel-all`) names the jobs
the command may cancel, and it cancels exactly those. Omitted on `stop` and `restart`, the command is refused
(`ACTIVE_JOBS`) while jobs are queued, starting or running; given, a stop must name every one, a restart every
starting or running one (queued jobs wait). On `jobs cancel-all`
it limits the cancel to the named jobs, so a job queued later is left alone. One empty value sends `[]` (no
job). `delete` without it cancels every job; it is not accepted by older platforms.

Notes:
- Payload contract is the same `{"tool": "<name>", "inputs": {...}}` shape as
  standard service jobs. Paths inside `inputs` that reference volumes MUST use
  the full volume UUID: `/workspace/volumes/<volume_uuid>/...`, and each UUID
  must be passed via `--volume-ids`.
- Submitting to a **stopped** service is valid: the job queues and the
  platform auto-starts the service. Don't gate submissions on service state.
  A full queue is rejected server-side ("Job queue is full (N/M)").
- `jobs create --job-id <uuid>` sets the job's id: a fresh random UUID from a generator (for
  example `uuidgen`), never typed by hand or reused for a new job. An id that already
  names a job is refused (`JOB_ID_IN_USE`, `outcome: not_run`), so after a create whose
  outcome is unknown, read the job with `jobs get --ps-job-id <id>`, and create again with
  the same id only if no such job exists: a second job cannot be queued under it.
- The `--status` filter accepts queued, starting, running, success, error, failed, cancelled and timeout.
  Unknown filters are rejected locally; returned status strings are preserved.
- Jobs are final only when `finalizedAt` is set. `completedAt` alone does not mean
  results are immutable. `jobs get --ps-job-id <id> --wait [seconds]` waits up to
  300 seconds by default and reports `waitOutcome` as `final` or `timed_out`.
  Failed jobs still exit 0 because the read succeeded; inspect the reason and log tail.
- `jobs logs --ps-job-id <id>` reads the tail. Page with `--cursor`,
  `--direction OLDER|NEWER`, and `--limit-bytes` (maximum 1048576).
- `jobs results --ps-job-id <id>` reads the service verdict and result links.
  A missing verdict is unknown, not success. Re-query to refresh expiring links.

### Running a job

1. Find the service with `ast persistent-services get --organization-id <org>`.
   Page with `--limit` and `--cursor`. The list ignores `AST_WORKSPACE_ID`.
   Each record has `service_name`, `persistent_service_id`, `service_id`,
   `service_status`, `description`, `instance_type`, `tools` (sorted names),
   `volume_id` (the default volume) and `workspace_id`; unset values are `null`.
2. Read its tool descriptions, inputs, defaults, format marks and gaps with
   `ast persistent-services get --persistent-service-id <id> --rules`
   (or `--name <exact-name>`). Rules text appears only with `--rules`;
   `--fields` returns raw fields.
3. Follow the service's rules file and load the skill it names before running a job.
   If inputs or rules leave a question open, ask the person instead of guessing.
   If the job reads or writes files and the service has no `volume_id` (its default volume),
   ask which volume to use and pass `--volume-ids <volume id>` to `jobs create`; input files
   and the output folder go under `/workspace/volumes/<volume id>/`.
4. Start with `ast persistent-services jobs create --persistent-service-id <id>
   --workspace-id <workspace> --tool <name> --inputs '<json-object>'`, or use
   `--payload '{"tool":"<name>","inputs":{}}'`. These forms are mutually exclusive.
5. Follow with `ast persistent-services jobs get --ps-job-id <id> --wait 120`,
   then read `ast persistent-services jobs results --ps-job-id <id>` and, if needed,
   `ast persistent-services jobs logs --ps-job-id <id>`. Report its verdict, or the job's
   status if the service gave none (a job with no verdict has finished, which is not the
   same as succeeded).
   After `timed_out`, run `jobs get --ps-job-id <id> --wait 120` again.
   Use this bounded wait through the connector; the CLI default remains 300 seconds.

Afterwards, if anything had to be asked, or a run was refused or failed for a reason the
service's rules could have told you, suggest improving the service so the next run goes
right the first time:
add input descriptions and examples in `service.yaml`, add a "Running a job" section
with an example to the rules file, or create a skill for running its jobs and name it
in the rules file. Then publish a new version of the service (this needs an editor or
Claude Code) and run
`ast persistent-services edit --persistent-service-id <id> --upgrade-to-version <n>`.

## servers — Server management

**Important:** The CLI uses `--editor-id` (not `--server-id`) due to legacy naming. The UI calls these "servers" but the API still uses "editor" terminology.

| Command | Required Options | Optional |
|---------|-----------------|----------|
| `servers get` | — | `--editor-id`, `--workspace-id`, `--fields` |
| `servers create` | `--name`, a workspace (`--workspace-id` or `AST_WORKSPACE_ID`) | `--storage-size` (default `small`=300GB; `medium`=500GB, `large`=1000GB), `--instance-type`, `--preauth` (pre-auth on; off by default) |
| `servers delete` | `--editor-id` | — |
| `servers start` | `--editor-id` | — |
| `servers stop` | `--editor-id` | — |
| `servers edit` | `--editor-id` | `--name`, `--instance-type`, `--auto-stop-enabled`, `--auto-stop-cpu-threshold`, `--auto-stop-timeout-minutes`, `--auto-delete-enabled`, `--auto-delete-timeout-days`, `--auto-update-enabled`, `--ssh-auto-start`, `--visibility`, `--no-auto-stop-cpu-threshold`, `--no-auto-stop-timeout-minutes`, `--no-auto-delete-timeout-days` |
| `servers members add` | `--editor-id`, `--emails` (repeat) | — |
| `servers members remove` | `--editor-id`, `--emails` (repeat) | — |

Without `--storage-size` the platform's default, 300 GB, applies.

Options of `servers edit` (an omitted option keeps the saved value; an empty `--editor-id` is refused locally):

| Option | Platform default | Unit and bounds | Empty |
|--------|------------------|-----------------|-------|
| `--name` | — | unique among the workspace's servers (`CONFLICT`) | `""` (no change) |
| `--instance-type` | — | a supported EC2 type; the server must be stopped (`FAILED_PRECONDITION`) | `""` (no change) |
| `--auto-stop-enabled`, `--auto-delete-enabled`, `--auto-update-enabled`, `--ssh-auto-start` | true | `true`\|`false` | usage error |
| `--auto-stop-cpu-threshold` | 20 | percent CPU, 5 to 100 | usage error |
| `--auto-stop-timeout-minutes` | 180 | minutes, 30 to 1440 | usage error |
| `--auto-delete-timeout-days` | 14 | days, 1 to 90 | usage error |
| `--visibility` | — | `workspace` or `private`; only the server's owner or the workspace's owner may change it | `BAD_USER_INPUT` |

The platform refuses an out-of-range value (`BAD_USER_INPUT`). `--no-auto-stop-cpu-threshold`,
`--no-auto-stop-timeout-minutes` and `--no-auto-delete-timeout-days` set the value back to its default; the four
Booleans have no `--no-` form (use `false`).

- On a stopped server, any auto-delete change (`--auto-delete-enabled`, `--auto-delete-timeout-days`,
  `--no-auto-delete-timeout-days`) restarts the delete countdown from now. `--no-auto-delete-timeout-days` stores the
  default (14 days), but the platform computes the delete date from the previously saved value (a platform bug).
- `servers members add` switches a `workspace`-visibility server to `private`, adds every email that matches an
  account in the organization, saves, then fails `BAD_USER_INPUT` if any did not, naming those emails and the ones added
  (`extensions` `notAdded` and `added`).
  `members remove`: the owner can remove anyone; anyone else only themselves, with one email; a server's owner cannot
  be removed. An email with no account fails the call `BAD_USER_INPUT` after the others are removed, naming it and the ones
  removed (`extensions` `notRemoved` and `removed`).

**Server states:**
- **Running** — active, billable for compute
- **Stopped** — inactive, retains data, storage costs persist
- **Transitioning** — starting or shutting down

**Access methods:**
- **Browser** — `https://<editorId>.tyrell-proxy.studio.eclipse.space/#/workspace`
- **VS Code** — Remote SSH extension (requires SSH keys in Profile settings)
- **Cursor** — Remote SSH (requires SSH keys in Profile settings)
- **Windsurf** — Remote SSH (requires SSH keys in Profile settings)

**Instance types:**
- General Purpose (e.g., t3.xlarge, t3.2xlarge) — standard dev, lightweight tasks
- GPU Accelerated (e.g., g6.xlarge) — ML, rendering, GPU workloads

Use `$CLI instance-types get` to read all instance types with CPU, RAM, GPU, supported and preferred fields.

## api-keys — API key management

| Command | Required Options | Optional |
|---------|-----------------|----------|
| `api-keys get` | — | `--name` |
| `api-keys create` | `--name`, `--scope` (`user`\|`organization`\|`workspace`) | `--organization-id`, `--workspace-id`, `--expires-at` |
| `api-keys delete` | `--name` | — |

## Agent resources: places, workspace defaults and On here

Rules, skills, MCP servers, plugins, services, secrets and volumes share one model, named as Studio names it:

- **Place:** Only you (`PERSONAL`), This workspace (`WORKSPACE`), or the organization's Library (`ORGANIZATION`). A new library resource's workspace default is **Off**. Services and new volumes are library resources; a workspace's own volume stays in its workspace.
- **Workspace default** (`resources set-default --default off|on|required`; `reach` in the API: `OPT_IN`, `ON_BY_DEFAULT`, `REQUIRED`): a library resource's default in workspaces. **Off** is off until a workspace adds it; **On** is on until a workspace turns it off; **Required** is on and locked. Making a resource Required clears its workspace choices. Lowering its workspace default keeps workspace choices and can turn it off where it was on only by default.
- **On here:** a workspace's choice to turn a resource on or off: `resources enable --workspace-id <WS_ID>` turns it on there, `resources disable` off. Without `--workspace-id` they turn a personal resource on or off for you, in every workspace; they deliberately ignore `AST_WORKSPACE_ID`, and existing workspace choices still take precedence. A personal resource's `reach` is `ON_BY_DEFAULT` or `OPT_IN`, never Required; when you turn it off and no workspace choice applies, its reason is `OFF_BY_DEFAULT`. `set-default` is for library resources only.
- **Remove from workspace:** a workspace keeps its choice for a library resource whose default is Off once it has added it, so turning that resource off keeps it listed there as off. `resources remove` deletes the choice: the resource goes back to Off in that workspace, and `resources enable` adds it again (Studio's Add from library). A resource whose default is On is turned off with `resources disable`, not removed; removing one that is On, Required or not in the library is refused before anything is written.

```bash
ast resources get --workspace-id <WS_ID>
ast resources get --organization-id <ORG_ID> --type plugin
ast resources get --personal
ast resources get --organization-id <ORG_ID> --counts
ast resources enable --type skill --ids <ID> --workspace-id <WS_ID>
ast resources disable --type secret --ids <ID> --workspace-id <WS_ID>
ast resources disable --type secret --ids <PERSONAL_ID>
ast resources remove --type skill --ids <ID> --workspace-id <WS_ID>
ast resources set-default --type plugin --id <ID> --default on
ast resources move-to-library --type mcp-server --id <ID>
ast resources activity --type skill --id <ID> --limit 50
ast resources activity --organization-id <ORG_ID> --action disabled --workspace-id <WS_ID>
```

Types are `rule`, `skill`, `mcp-server`, `plugin`, `service`, `secret`, `volume`. `enable`, `disable` and `remove` accept repeated `--ids` or comma-separated IDs (1–100 of one type), atomically; `remove` needs `--workspace-id`. `get` accepts repeated `--type`, `--tag`, `--category`, `--text`, plus `--is-on-in-workspace true|false` and `--is-delivered-to-servers true|false` when a workspace is given, and `--limit` (50; 1–500). `activity` accepts `--limit` (50; 1–200), repeated `--user-id`, `--workspace-id` and `--action`: `created`, `edited`, `deleted`, `enabled` (Turned on), `disabled` (Turned off), `default-changed` (Workspace default changed), `moved-to-library`, `published`, `rolled-back`. `get` and `activity` return `nextCursor`; pass it as `--cursor` for the next page. `get` needs exactly one of `--workspace-id`, `--organization-id` or `--personal`; `activity` takes either `--type` with `--id`, or `--organization-id` (optionally with `--type`). With `--format table`, places and workspace defaults read as in Studio (Only you, This workspace, Library; Off, On, Required); JSON keeps the API's fields, so whether a resource is on is `statusInWorkspace.isOn` (in a workspace), `ownerEnabled` (a personal resource for you) or `reach` (a library resource's workspace default).

When a workspace is given, each resource includes `statusInWorkspace`: `isOn`, `isFollowingDefault`, `reason`, `isDeliveredToServers`, `replacedByResourceId`, `usedByServiceIds`, `canSwitch` and `lock` (code and message). Its reasons are `LIBRARY_REQUIRED`, `WORKSPACE_CHOICE`, `BELONGS_TO_WORKSPACE`, `PERSONAL_ON_BY_DEFAULT`, `LIBRARY_ON_BY_DEFAULT`, `OFF_BY_DEFAULT`. A resource can be on but replaced by a nearer same-name resource; Required wins. Every rule that is on is delivered in full. Services and volumes deliver by ID; a volume used by a delivered service can remain delivered while it is itself off there.

Moving a resource to the library keeps its ID and its status in the workspace it came from, and its workspace default starts Off. It applies to workspace rules, skills, MCP servers, plugins and secrets. Services already live in the library; workspace-owned volumes cannot move. Only admins can set or lower Required or change a library rule's workspace default. Activity includes versions and only names workspaces the caller may open.

### The flags every type shares

`rules`, `skills`, `mcp-servers`, `plugins`, `secrets`, `services` and `volumes` take the same flags for the same things:

| Command | Flags |
|---|---|
| `<type> get` | `--<type>-id <ID>` reads one (with `--workspace-id` or `AST_WORKSPACE_ID`, with its status there); it takes none of the list flags. Otherwise one page of a list: `--mode organization\|workspace\|user` (the Library, the workspace's own, yours; `--personal` is `--mode user`). Without `--mode`, what the command line names wins over the environment: `--personal`, else `--workspace-id` (what that workspace's servers get), else `--organization-id` (the Library); else `AST_WORKSPACE_ID`; else the Library of `AST_ORGANIZATION_ID` or of the organization set with `ast orgs use`; with none of these the get is refused `NO_ORGANIZATION_SET`. Services live in the Library only and volumes are never personal, so `services get` refuses `--personal`, `--mode user` and `--mode workspace`, and `volumes get` refuses `--personal` and `--mode user`. Filters: `--tag` (repeat; all must match), `--category` (repeat; any may match), `--text` (repeat; matched against name, description and tags). Paging: `--limit` (50; 1–500), `--cursor` (the `nextCursor` ast printed); a workspace's list comes whole. JSON is `{"get<Type>s": [...], "nextCursor": ...}` |
| `<type> create` | Exactly one place, named on the command line: `--workspace-id` (This workspace), `--organization-id` (Library) or `--personal` (Only you); the environment never picks it. Services and volumes live in the Library only, so they take `--organization-id` alone, with `AST_ORGANIZATION_ID`, then `ast orgs use`, as its default |
| Labels | Create: `--tags` (repeat), `--category`. Edit: `--tags` (repeat; replaces the set), `--add-tags`, `--remove-tags` (repeat; not with `--tags`), `--category`, `--no-category`. Skills, MCP servers and services take all of them; volumes take `--tags`, `--category` and `--no-category` (the platform cannot add or remove one tag of a volume); rules, plugins and secrets have no labels |
| `<type> edit`, `<type> delete` | `--<type>-id` |

### Resource refusals

A refusal exits **1** with `error` `GRAPHQL_ERROR`, the GraphQL code in `platform_code` and, when there is one, the reason in `extensions.reason`; branch on the reason first, then the code. ast's own `NOT_FOUND` (a resource the platform did not return) is in `error`.

| `extensions.reason`, else `platform_code` | `platform_code` | Meaning |
|---|---|---|
| `IS_REQUIRED` | `FAILED_PRECONDITION` | Cannot turn off or delete a Required resource; lower its workspace default first |
| `WORKSPACE_VOLUME` | `FAILED_PRECONDITION` | A workspace's own volume cannot be turned off in its own workspace, turned on elsewhere after removal, moved, deleted, or given a workspace default |
| `NAME_TAKEN` | `CONFLICT` | The target place already has that name |
| `SKILL_NOT_PUBLISHED` | `FAILED_PRECONDITION` | An unpublished skill cannot be Required |
| `NOT_FOUND` | `NOT_FOUND` | Missing resource, invisible resource, or a volume with no switch here |
| `BAD_USER_INPUT` | `BAD_USER_INPUT` | Invalid place, type, cursor, list or missing field, or `resources remove` on a resource that cannot be removed: anything but a library resource whose default is Off, Required included |
| `NAME_INVALID` | `BAD_USER_INPUT` | Invalid skill name |
| `FORBIDDEN` | `FORBIDDEN` | Caller lacks access, ownership or the required admin role |
| `CONFLICT`, `FAILED_PRECONDITION` | same code | Other conflicts/preconditions without a more specific reason; read the message |

## users — Your own account

| Command | Required Options | Optional |
|---------|-----------------|----------|
| `users get` | — | — |
| `users edit` | `--email`, `--name` | — |
| `users set-preference` | `--preference` | — |

Every `users` command acts on the account you are signed in as; none takes another user.
`users get` also answers for an organization or workspace key. `edit` and `set-preference` need
your own sign-in or a user API key. Account deletion is available in Studio only.
`users get` prints your user id, name, email and preference. `set-preference`
**replaces the whole stored preference**, so read the current one with `users get` first. Through the connector each change
takes the confirmation step.

| Option | Unit and rules | Empty |
|--------|----------------|-------|
| `--email` | required by the platform, which does not change it and stores only the name: pass your current email (`users get`) | refused locally (`EMPTY_ARGUMENT`) |
| `--name` | the new display name; the platform sets no length limit | refused locally |
| `--preference` | one JSON value as text, for example `'{"theme":"dark"}'`; checked as JSON before anything is sent | refused locally (`INVALID_ARGUMENT`: an empty string is not JSON) |

## ssh-keys — SSH public keys

| Command | Required Options | Optional |
|---------|-----------------|----------|
| `ssh-keys get` | — | — |
| `ssh-keys create` | `--name`, `--key` | — |
| `ssh-keys delete` | `--name` | — |

The keys are your own: they need your own sign-in or a user API key (an organization or workspace key is refused
`FORBIDDEN`, with the hint). `get` lists `name`, `key` and `createdAt`. Through the connector `create` and `delete` take the
confirmation step.

| Option | Unit and rules | Empty |
|--------|----------------|-------|
| `create --name` | at most 255 characters; a second key with the same name is refused `CONFLICT` | refused locally (`EMPTY_ARGUMENT`) |
| `create --key` | the public key text inline, one quoted argument, for example `"ssh-ed25519 AAAA... comment"`; never a file path | refused locally |
| `delete --name` | `NOT_FOUND` when no key has that name | refused locally |

## llm-models — Models and the default model

| Command | Required Options | Optional |
|---------|-----------------|----------|
| `llm-models get` | — | `--organization-id` (default: `AST_ORGANIZATION_ID`, then the configured org) |
| `llm-models set-default` | `--model-id` | `--organization-id` |

`get` lists the models and names the organization's default. `set-default` is for organization admins, and takes a `modelId`
from `get`. It is refused `NOT_FOUND` ("No LiteLLM team found for organization ...") until the organization has had an editor.
Through the connector `set-default` takes the confirmation step. An empty `--model-id` is refused locally (`EMPTY_ARGUMENT`).

## mcp-servers — MCP server configuration

MCP (Model Context Protocol) Configs connect additional MCP servers to extend agent capabilities with external tools and data sources.

| Command | Required Options | Optional |
|---------|-----------------|----------|
| `mcp-servers get` | — | `--mcp-server-id`, the shared get flags (see **The flags every type shares**) |
| `mcp-servers create` | `--name`, `--config` (JSON), one of `--workspace-id`, `--organization-id`, `--personal` | `--description`, `--tags`, `--category` |
| `mcp-servers edit` | `--mcp-server-id` | `--name`, `--description`, `--config`, `--tags` (replaces the set), `--add-tags`, `--remove-tags`, `--category`, `--no-category`, `--organization-id` (acting organization for a personal server's labels) |
| `mcp-servers delete` | `--mcp-server-id` | — |

Config example: `'{"command":"npx","args":["@playwright/mcp@latest"]}'`

**Places:**
- Library: workspace default **Off** at first; the workspace default and each workspace's choice decide where it is on
- Only you: personal configs, on for you by default
- This workspace: on in that one workspace by default
- Turn one on or off in a workspace with `resources enable` / `disable --type mcp-server`

## skills — Skill management

| Command | Required Options | Optional |
|---------|-----------------|----------|
| `skills get` | — | `--skill-id`, the shared get flags (see **The flags every type shares**), `--name` (only the skill with exactly this name, in the page read) |
| `skills create` | `--name`, one of `--workspace-id`, `--organization-id`, `--personal` | `--tags`, `--category`. Creates only the record and prints `skills clone <id>` to run next; write the description in the package's SKILL.md |
| `skills clone` | `<name-or-id>` | `--organization-id`, `--workspace-id`, `--dir` |
| `skills publish` | run in the skill's Git copy | `--path`, `-m/--message`, `--version` (`x.y.z`, or `patch`/`minor`/`major`; default: next patch), `--no-poll` |
| `skills rollback` | `--version`; `--skill-id` outside the skill's Git copy | `--workspace-id` (env `AST_WORKSPACE_ID`; a workspace skill), `--yes` (no confirmation; needed where there is no terminal, else exit 2), `--no-poll` |
| `skills publish-status` | `--job-id` | — |
| `skills edit` | `--skill-id` | `--name`, `--description` (these publish a patch version), `--config`, `--tags` (replaces the set), `--add-tags`, `--remove-tags`, `--category`, `--no-category`, `--organization-id` (acting organization for a personal skill's labels) |
| `skills delete` | `--skill-id` | — |
| `skills files get` | `--skill-id` | `--ref` and `--file-path` together for one file |
| `skills draft get` | `--skill-id` | — |
| `skills draft save` | `--skill-id`, `--expected-head`, `--changes` (JSON list or `-` for stdin) | — |
| `skills draft publish` | `--skill-id`, `--branch`, `--commit` | `--version` (default: next patch), `--message` |
| `skills draft combine` | `--skill-id`, `--expected-head` | — |
| `skills draft resolve` | `--skill-id`, `--expected-head`, `--main-sha`, `--resolutions` (repeat) | — |
| `skills draft discard` | `--skill-id`, `--expected-head` | — |
| `skills versions get` | `--skill-id` | — |
| `skills versions diff get` | `--skill-id`, `--from`, `--to` | — |

Server editing needs no local checkout. Read `skills draft get --skill-id S` for the branch and head,
then `skills files get --skill-id S --ref HEAD --file-path SKILL.md` for one file's base64 content
(HEAD is a 40-character lower-case commit SHA; null for files over 4 MB or paths that are not files there). Save with `skills draft save --skill-id S --expected-head HEAD --changes JSON`,
where JSON is a list of `{"path":"SKILL.md","content":"<base64>"}` or `{"path":"old.md","delete":true}`.
Use `--changes -` to read the list from standard input. The server accepts at most 4 MB of content per request
and refuses a moved head with `STALE_DRAFT`; save returns the new head.
Publish with `skills draft publish --skill-id S --branch BRANCH --commit HEAD [--version x.y.z] [--message TEXT]`.
Omitting the version publishes the next patch. This returns `jobId` and `state`; a refusal fails
with `PUBLISH_REFUSED` and its `refusal_code`, as `skills publish` does.
Follow the job with `skills publish-status --job-id JOB`.
Read releases with `skills versions get --skill-id S`, or their file changes with
`skills versions diff get --skill-id S --from 1.0.0 --to 1.0.1` (includes `truncated`).
These reads are class `read`; draft save and publish are class `change`.
JSON output preserves the GraphQL field wrapper, such as `{"saveSkillDraft":{"head":"..."}}`.
Reach uses `resources set-default --type skill --id S --default on|off`.

`skills files get` without `--ref` and `--file-path` reads the published package: it prints the state (version, next version, `revision`; its draft fields are always
"no") and each file's path and size; JSON is the connector's document, every file with its content. Read your draft with
`skills draft get`; `skills draft discard` deletes it. `skills draft get` prints your branch, its head, the main it started from and its
files; head equals main while you have no branch, and `combine` and `discard` take the head.

`skills draft` works on **your own draft branch on the Git flow** (`studio-<you>`, the branch the web app's skill editor saves
to; not a `skills clone` copy); during a migration it is refused
`MIGRATION_IN_PROGRESS`. `--expected-head` is your branch's head (40 lower-case hex characters); a head that moved is
`STALE_DRAFT`. An empty id or SHA is refused locally (`EMPTY_ARGUMENT`); the platform checks the SHA's form (`BAD_USER_INPUT`).

| Command | What it does |
|---------|--------------|
| `draft combine` | merges main into your branch. CLEAN answers the new head. CONFLICTS lists the files and leaves the branch as it was (exit 0); the table prints the `draft resolve` line to run |
| `draft resolve` | `--main-sha` is the main you reviewed, from `combine`'s answer. Each conflicting file exactly once, else `RESOLUTIONS_MISMATCH`. Answers the new head |
| `draft discard` | deletes your branch; the published skill does not change; also true when you have none |

`--resolutions` is repeated, **one JSON object per conflicting file**: `--resolutions '{"path":"SKILL.md","choice":"MINE"}'
--resolutions '{"path":"a.md","choice":"EDITED","content":"<base64>"}'`. `choice` is `MINE`, `THEIRS` or `EDITED`; `EDITED`
takes `content` (base64, which ast does not encode) and no other choice does; `EDITED` without content is `BAD_USER_INPUT` "Send content with EDITED only." A value that is not a JSON object is refused locally
(`INVALID_ARGUMENT`); ast checks nothing else (1 to 500 files and 4 MB in all are the platform's). A lone `""` sends `[]`, which
the platform refuses. One value is at most 128 KiB on Linux.

`skills publish`, `skills rollback` and `skills edit` follow their publish job as `services publish` does: a lost connection is tried again, and `PUBLISH_STILL_RUNNING` means follow the job with `ast skills publish-status --job-id <job>`.

## tags, categories — Labels

| Command | Required Options | Optional |
|---------|-----------------|----------|
| `tags get` | — | `--organization-id` (default: `AST_ORGANIZATION_ID`, then the configured org), `--prefix` |
| `categories get` | — | `--organization-id` (default: `AST_ORGANIZATION_ID`, then the configured org) |
| `categories create` | `--label` | `--organization-id`, `--slug`, `--description` |
| `categories edit` | `--slug` | `--organization-id`, `--label`, `--description` \| `--no-description` |
| `categories delete` | `--slug` | `--organization-id` |
| `tags delete` | `--tag` | `--organization-id` |
| `tags strip-and-delete` | `--tag` | `--organization-id` |

Tags are free-form labels (the server normalizes them); categories are the organization's fixed vocabulary — pass a `slug` from `categories get`. On `edit`, leaving out `--category`/`--no-category` keeps the current category.

The changes (`create`, `edit`, `delete`, `strip-and-delete`) are for **organization admins only**; anyone else gets `FORBIDDEN`. A required value given empty is refused locally (`EMPTY_ARGUMENT`, exit 1); an omitted option is not sent.

| Option | Default when omitted | Unit and rules | Empty |
|--------|---------------------|----------------|-------|
| `categories create --label` | — | at most 128 characters after trimming | refused |
| `categories create --slug` | the slugified label | `a-z0-9` words joined by single `-`, at most 64; never changes later; re-creating a deleted slug restores it, a second category with a live slug is `CONFLICT` | `BAD_USER_INPUT` |
| `categories create --description` | none | text | `""` |
| `categories edit --label` | kept | at most 128 characters | `BAD_USER_INPUT` |
| `categories edit --description` | kept | text; `--no-description` clears it (not with `--description`) | `""` (stored empty) |
| `categories delete --slug` | — | refused `FAILED_PRECONDITION` (`referenceCount`) while any live resource uses the category | refused |
| `tags delete --tag` | — | refused `FAILED_PRECONDITION` (`referenceCount`) while any live resource carries the tag | refused |
| `tags strip-and-delete --tag` | — | removes the tag from **every** resource in the organization that carries it, in one transaction, then deletes it; answers how many live resources changed | refused |

## license-access — License server allowlist

| Command | Required Options | Optional |
|---------|-----------------|----------|
| `license-access get` | — | `--organization-id` (default: `AST_ORGANIZATION_ID`, then the configured org) |
| `license-access add` | `--kind`, `--id`, `--license-profile-ids` (repeat) | `--organization-id` |
| `license-access set-up` | `--kind`, `--id` | `--organization-id` |
| `license-access remove` | `--kind`, `--id` | `--organization-id` |

Admins manage every server of the organization; members only servers they created; all only while license access is on for
the organization. `add` gives the server a fixed IP (an AWS Elastic IP, **billed while held**) and adds it to the license
server allowlist on its tools' ports: it is a **paid start**, and can take minutes (the connector waits up to 240 s).
`set-up` is the retry after a failed `add` and the renewal; it attaches the fixed IP if missing and is not a paid start.
`remove` takes the server off the allowlist and releases the IP; the allowlist entry expires within a day.
`get` prints whether license access is on, the profile ids `add` needs, the servers that have access and the servers it can be
added to; a member of an organization with license access off is refused `FORBIDDEN`.

| Option | Unit and rules | Empty |
|--------|----------------|-------|
| `--kind` | `editor` or `persistent-service`; the platform checks it (`BAD_USER_INPUT`) | refused locally (`EMPTY_ARGUMENT`) |
| `--id` | the server's id (`ed-...`, `ps-...`) | refused locally |
| `--license-profile-ids` (repeat) | profile ids the platform lists (e.g. `ansys`, `nullspace`, `xpedition` on dev); at least one | a lone `""` sends `[]`, which the platform refuses |

`add` and `set-up` answer null, or a warning when the server still cannot reach the license server: the change was made,
the warning goes to stderr, and the exit code stays 0 (`set-up` retries).

## skill-sources — Git repositories that supply skills

| Command | Required Options | Optional |
|---------|-----------------|----------|
| `skill-sources get` | — | `--organization-id`, `--workspace-id` (default: `AST_WORKSPACE_ID`): with it, the organization's sources plus that workspace's |
| `skill-sources add` | `--scope-type`, `--url` | `--organization-id` (left out only for workspace scope with a workspace id), `--workspace-id` (default: `AST_WORKSPACE_ID`), `--ref`, `--path` |
| `skill-sources remove` | `--skill-source-id` | — |

Any organization member can add or remove a skill source. Every editor in its scope loads the skills in that Git
repository, and **removing a source reaches every editor in its scope** just the same.

| Option | Default when omitted | Unit and rules | Empty |
|--------|---------------------|----------------|-------|
| `--scope-type` | — | `organization` or `workspace`; the platform checks it (`BAD_USER_INPUT`) | refused locally (`EMPTY_ARGUMENT`) |
| `--organization-id` | the resolved organization; not sent for `workspace` scope with a workspace id (the workspace names it) | — | `""` is sent |
| `--workspace-id` | `AST_WORKSPACE_ID` (set on an editor); the platform ignores it for `organization` scope | required by the platform for `workspace` scope | `""` is sent |
| `--url` | — | `https://host/owner/repo` or `git@host:owner/repo`, at most 500 characters | refused locally |
| `--ref` | the default branch | a git ref, at most 200 characters | `""` is sent |
| `--path` | the whole repository | a folder **inside the repository** (relative, no `..`), at most 300 characters; not a path on this machine | `""` is sent |
| `remove --skill-source-id` | — | the `skillSourceId` that `add` answered | refused locally |

## web-apps — Web apps

| Command | Required Options | Optional |
|---------|-----------------|----------|
| `web-apps get` | — | `--app-id`, `--organization-id` (default: `AST_ORGANIZATION_ID`, then the configured org), `--status` (repeatable: pending, running, stopped, stale), `--text`, `--limit` (default 50) |
| `web-apps register` | `--editor-id`, `--port` | `--name`, `--description`, `--tags`, `--category`, `--pass-user-identity` |
| `web-apps edit` | `--app-id` | `--name`, `--description`, `--tags`, `--category`, `--pass-user-identity`, `--add-tags`, `--remove-tags`, `--editor-id`, `--port` |
| `web-apps delete` | `--app-id` | — |

Options of `register` and `update` (an omitted option is not sent; an empty `--app-id`, and an empty `--editor-id` on `register` (where it is required), is refused locally; on `update` `--editor-id` is optional and an empty value is sent as `""`, which the platform answers `NOT_FOUND`; none has a `--no-` form):

| Option | Default | Unit and rules | Empty |
|--------|---------|----------------|-------|
| `--port` | — | 3001 to 9000, not 8051 to 8053; on `update` it moves the app | usage error |
| `--name` | `port-<port>` | at most 64 characters | `""` (keeps the name) |
| `--description` | none | at most 500 characters | `""` clears it on `update`; kept on `register` |
| `--tags` (repeat) | none | at most 20 of at most 40 characters from `a-z0-9._:-`; on `update` replaces the list, and not with `--add-tags`/`--remove-tags` | a lone `""` clears them on `update` |
| `--category` | none | a slug from `categories get` | `""` clears it on `update` |
| `--pass-user-identity` | false | `true`\|`false`: tells the app who is looking | usage error |
| `--add-tags`, `--remove-tags` (repeat, `update`) | — | tags to add, tags to remove | `[]` (no change) |
| `--editor-id` (`update`) | the app's server | moves the app to this running server | sent as `""`; the platform answers `NOT_FOUND` |

- `register` needs a **running** server. Registering the same server and port again answers the same app ID and
  address and keeps omitted labels. A port with nothing listening registers as `stopped`.
- `update` keeps the app's ID and address; with nothing to change, `--name ""` alone included, it fails (`BAD_USER_INPUT`).
- `delete` retires the app: its address stops working for everyone.

The `url` of each app opens only in a browser signed in to Agent Studio; stale apps need their server started first.

## base-images — Base images for services

A base image is a Docker image the organization's services build on with their own `FROM` line. Use one when a service's `.devcontainer/Dockerfile` starts `FROM` an image that exists only on this machine (a large image built from an installer, say): the platform builds services in the cloud, so the publish fails with "pull access denied" until the image is published as a base.

| Command | Required Options | Optional |
|---------|-----------------|----------|
| `base-images get` | — | `--organization-id` |
| `base-images push` | `--image <name>:<tag>` (a local image; lowercase name, no registry or `/`) | `--organization-id` |
| `base-images pull` | `--image <name>:<tag>` | `--organization-id` |

- Keep `FROM <name>:<tag>` in the Dockerfile unchanged, then publish the service. A `FROM` that names a base with no tag, or an unpublished tag, is refused `BASE_IMAGE_NOT_FOUND`.
- **Tags are never overwritten.** `push` refuses a published tag before uploading anything. For a new version, `docker tag` the image with a new tag, push that, and change the `FROM` line.
- `push` and `pull` run in the foreground until they finish, with Docker's progress on stderr; a large image can take an hour, so an agent runs them as a background task and checks its output.
- Only members of the organization can list, push or pull its bases, and only where it publishes through Git.

## plugins — Claude Code plugins

| Command | Required Options | Optional |
|---------|-----------------|----------|
| `plugins get` | — | `--plugin-id`, the shared get flags (see **The flags every type shares**) |
| `plugins add` | `--name` (`NAME` or `NAME@MARKETPLACE`), one of `--workspace-id`, `--organization-id`, `--personal` | `--marketplace` (`claude-plugins-official`, the default, or `claude-community`), `--description` |
| `plugins upload` | `--file` (a directory or .zip with `.claude-plugin/plugin.json`), one of `--workspace-id`, `--organization-id`, `--personal` | `--description` |
| `plugins edit` | `--plugin-id`, `--description` (`""` clears it) | — |
| `plugins delete` | `--plugin-id` | — |

## secrets — Secret management

Secrets are environment variables injected into servers — where API keys and tokens belong instead of a repo or a rules file.

| Command | Required Options | Optional |
|---------|-----------------|----------|
| `secrets get` | — | `--secret-id`, the shared get flags (see **The flags every type shares**) |
| `secrets create` | `--name`, a value source, one of `--workspace-id`, `--organization-id`, `--personal` | — |
| `secrets create` (bulk) | `--env-file`, one of `--workspace-id`, `--organization-id`, `--personal` | — |
| `secrets edit` | `--secret-id` | value source |
| `secrets delete` | `--secret-id` | `--yes` |

**Values are write-only.** The platform never returns a secret's value — `secrets get` lists names, places, and timestamps only. There is no command to read a value back. If a user loses a value, the only remedy is replacing it with `secrets edit`.

**Never put a secret value in `--value` when acting on a user's behalf.** It lands in shell history and the process list. Use one of:

```bash
# Preferred — value on stdin, never touches disk or history
printf '%s' "$VALUE" | ast secrets create --name OPENAI_API_KEY \
  --value-stdin --workspace-id <WORKSPACE_ID>

# For multi-line values such as a PEM private key
ast secrets create --name GITHUB_APP_PRIVATE_KEY \
  --value-file ./key.pem --workspace-id <WORKSPACE_ID>
```

A trailing newline is stripped from `--value-stdin` and `--value-file`.

**Never echo a secret value back to the user, into a file, or into a log.** If you read a value from a file to pass it on, pipe it — do not print it as an intermediate step.

**Place:** `--personal` creates in Only you; `--workspace-id` creates there; `--organization-id` creates a library secret whose workspace default is Off. Each is one request. Use `secrets get --personal` for personal metadata. Where a secret is available changes only through `ast resources enable|disable --type secret …` (delivery) and `ast resources set-default --type secret …` (library defaults): `secrets create` takes at most one `--workspace-id` and no `--all-workspaces`, and `secrets edit` changes the value only. Names are unique within a place.

**`secrets get` output:** each secret is a resource object, sorted by name: `place`, `ownerId`, `reach` and, with a workspace, `statusInWorkspace`. The old keys `scope`, `userId`, `workspaceIds` and `includeInAllWorkspaces` are gone.

**Bulk import** with `--env-file` creates one secret per `KEY=VALUE` line. Comments, blank lines, `export ` prefixes, and quoted values are handled. Multi-line values (a PEM spanning lines) are **not** supported and are rejected — create those individually with `--value-file`.

**Deleting** prompts for confirmation in an interactive terminal. When running non-interactively the command proceeds without prompting, so confirm with the user yourself before calling it.

## preauth — Pre-auth enrollment (server-only)

Pre-auth makes a newly created Agent Studio server boot already logged in to `gh`, `claude` and `codex`. It works by holding the user's logins as user-scoped `PREAUTH_*` secrets on the platform and materializing them onto eligible new servers that have pre-auth enabled. None of that happens until the user is **enrolled** — until the platform actually holds those secrets, which takes an upload (`seed`) from a server where they are already logged in.

**Enrollment is per name.** There are six names — `PREAUTH_GH_HOSTS_YML_B64`, `PREAUTH_CLAUDE_CREDENTIALS_JSON_B64`, `PREAUTH_CLAUDE_ONBOARDING_JSON_B64`, `PREAUTH_CODEX_AUTH_JSON_B64`, `PREAUTH_GIT_USER_NAME`, `PREAUTH_GIT_USER_EMAIL` — and each is held by the platform, available on this box, or absent. `status` prints `on platform:`, `can be stored from this box:` and `not on this box:`, then the exact `seed --only` line for the difference (omitted when pre-auth is off or the server has no platform credential). `health` is `unenrolled` before any name is stored, `partial` while this box can still contribute names the platform does not hold, and `healthy` once the platform holds everything this box has — **`partial` counts as enrolled**.

| Command | Options | What it does |
|---------|---------|--------------|
| `preauth status` | `--json` | `GET /preauth/status` — per-name view; says **NOT ENROLLED** when the platform holds nothing yet; says **PRE-AUTH OFF** when the setting is currently off on this server (nothing to seed then; the creator can change it later: server menu -> Edit -> Pre-authenticate, Linux servers only; on a shared server everyone who can use it can act as the creator with those logins) |
| `preauth seed` | `--only`, `--overwrite`, `--json` | `POST /preauth/seed` — the upload; prints names only |
| `preauth push` | `--json` | `POST /preauth/push` — debugging wrapper; the reconcile loop does this every 5 min |
| `preauth materialize` | `--json` | `POST /preauth/materialize` — asynchronous; answers `accepted` and finishes in the background |

**These commands only work from a shell on an Agent Studio server.** They talk to the local anasync API (`http://localhost:8051`, override with `AST_ANASYNC_URL`), not to the platform API — no platform credential, no `~/.ast` access. Anywhere else they fail with `ANASYNC_UNREACHABLE` ("cannot reach anasync API at … — this command must run on the Agent Studio server itself") and print the equivalent `curl`.

**Never run `ast preauth seed` without asking the user first.** Seeding uploads their GitHub and Claude logins to the platform, where they are stored for the server's owner (the person who created the server), not for whoever runs the command. On a shared server that may be someone other than the user you are asking. The design of this feature is that nothing is stored without an explicit, informed "yes" — the editor's enrollment prompt works the same way. The correct agent workflow is:

```bash
# 1. Check, from a shell on the server. Stop if ast itself fails.
out=$(ast preauth status --json) || { echo "ast preauth status failed"; exit 1; }
printf '%s' "$out" | jq -r 'if .shapeRecognised == false or (.enabled | type) != "boolean" then "PREAUTH_UNREADABLE" elif .enabled == false then "PREAUTH_OFF" elif .enrolment.reason == "no_jwt" then "PREAUTH_NO_JWT" else .enrolment.candidates[] end'
```

If `ast` exits non-zero (for example `ANASYNC_UNREACHABLE`), surface its diagnostic, say the status could not be read, and stop: that is not "nothing to seed".

2. If the output is `PREAUTH_UNREADABLE` (`shapeRecognised` is false or there is no top-level `enabled`), the CLI could not read the setting: say so (do not say it is off) and stop. If the output is `PREAUTH_NO_JWT` (`enrolment.reason` is `no_jwt`), this server lacks its own platform credential, so an upload would fail: explain that, do not ask for upload consent, and stop. If the output is `PREAUTH_OFF` (`.enabled` is false), pre-auth is off for this server: tell the user and stop. When `enabledSource` is `override`, a local override (`ANASYNC_PREAUTH_ENABLED`) controls local materialization on this server: point the user to that override instead of the Edit toggle. If `candidates` is empty there is nothing to ask about and nothing to seed — stop. Otherwise **ask the user**, in your own words, naming exactly what a yes would store and whose account it is stored for: the server's owner. Say so even when the user is the owner, and when the server is shared and the user may not be the owner, say that the logins go onto the owner's account. Build that sentence from the candidate names; the CLI projects names only, so there is no server-written prompt to quote:

| Candidate name | Say |
|---|---|
| `PREAUTH_GH_HOSTS_YML_B64` | your GitHub login |
| `PREAUTH_CLAUDE_CREDENTIALS_JSON_B64`, `PREAUTH_CLAUDE_ONBOARDING_JSON_B64` | your Claude login |
| `PREAUTH_CODEX_AUTH_JSON_B64` | your Codex login |
| `PREAUTH_GIT_USER_NAME`, `PREAUTH_GIT_USER_EMAIL` | your git identity (user.name, user.email) |

e.g. for `PREAUTH_GIT_USER_NAME` + `PREAUTH_GIT_USER_EMAIL`: *"Store your git identity (user.name, user.email) on the platform for this server's owner, so new servers commit as that identity? If you are not the owner, this puts your identity on the owner's account."*

3. Only on a yes, seed exactly the names you asked about:

```bash
ast preauth seed --only PREAUTH_GIT_USER_NAME,PREAUTH_GIT_USER_EMAIL
```

**Never widen the consented set.** Seed the names the user was asked about and no others: drop `--only` and you attempt every name, which uploads credentials nobody agreed to. If `enrolment.candidates` is empty there is nothing to ask about and nothing to seed. An omitted candidate list means nothing to seed; never run plain `ast preauth seed`.

`--only` is comma-separated and repeatable, and it changes what a missing input means: with `--only`, a name whose input has vanished since `status` ran is a **skip** and the command exits 0; without it, a missing input is a per-name **error** and the command exits 1, except a missing Codex login, which is skipped (an invalid Codex `auth.json` is still an error). A name outside the known names is rejected locally, before any request leaves the box. `--only` also checks the server first: an anasync that does not advertise `enrolment.candidates` ignores `names` and would seed every name, so the CLI refuses (`does not support per-name seeding`) and sends no upload at all.

**Never echo a credential.** The CLI prints secret *names*, sha256 markers, byte counts and timestamps only — the anasync state file holds no values by contract, and every output path of all four commands is an allow-list, so a new API field is never echoed by accident: the summary prints named fields, and `--json` is a **projection of the known fields** on every one of them — never the response body, in any mode. `status --json` carries the parsed status fields — including `enrolment.{candidates,held,missing}` — plus `enrolled`; `seed --json` carries `status`, `reason`, `selection` (`requested` with `--only`, else `all`), `attempted` and `seeded`/`skipped`/`errors` as `{name, reason?, fix?}` records; `push --json` carries `status`, `reason`, `exit` and `pushed`/`skipped`; `materialize --json` carries `status`, `message`, `operation_id` and `log_file`. A response the CLI cannot parse degrades to the known scalars (for a mutation: `status` and `reason`) plus the top-level key *names*, with `shapeRecognised: false`. Every name list (`enrolment.candidates`/`held`/`missing`, `push.seeded`) passes an identifier guard first — a `PREAUTH_*` name starts with `PREAUTH_`, is `[A-Za-z0-9_]` throughout and is at most 64 characters, and an entry that is not — a token-shaped string included — prints as `(unprintable)`, in both modes and on the fallback path. Do not work around this by reading `~/.config/gh/hosts.yml` or `~/.claude/.credentials.json` yourself.

**Exit codes.** `status` exits 0 whenever the API answered — "not enrolled" is a report, not a failure; script it with `ast preauth status --json | jq .enrolled` (the CLI adds that derived field; it is `null`, with `shapeRecognised: false`, when the CLI could not parse the response). `seed`, `push` and `materialize` exit non-zero on any per-name error, an overall `status: "error"`, a missing status, or a status the CLI does not recognise; the endpoints return HTTP 200 even when they fail, so the body decides — and a result whose success cannot be established is treated as a failure. Per-name errors carry their own fix text and go to stderr — surface them verbatim:

```
  error    PREAUTH_GIT_USER_NAME — git config --global user.name is unset
```

## refresh — Re-sync platform resources (server-only)

`ast refresh` re-syncs what the platform manages on an Agent Studio server — skills, the compiled rules, MCP server configuration and secrets — without sudo and without restarting the editor. It is the manual equivalent of the sync anasync runs at startup and on `entityChanged`. Use it after the user changes a skill, a rule, an MCP server or a secret on the platform and wants it live on this server now.

| Command | Options | What it does |
|---------|---------|--------------|
| `refresh` | — | all four groups, in the fixed order below |
| `refresh --check` | — | report drift, write nothing; **exit 3** when drift is found |
| `refresh --skills` | | re-sync platform skills into `/workspace/skills` |
| `refresh --rules` | | re-sync the compiled agent rules and reference docs |
| `refresh --mcp-servers` | | re-sync MCP server configuration for every editor |
| `refresh --secrets` | | re-sync secrets into `$AST_PATH/.secrets.env` |
| `refresh --all` | | all four groups (the default when no group flag is given) |
| any of the above | `--url <URL>` | base URL of the local anasync API (env `AST_ANASYNC_URL`) |
| any of the above | `--timeout <SECS>` | seconds to wait for **one** group, default 120 |
| any of the above | `--json` | one JSON document instead of the human summary |

**The group order is fixed** whatever order the flags are typed in: `secrets` → `mcp-servers` → `rules` → `skills`. MCP configs resolve `${secrets.NAME}` when they are generated, so stale secrets would be baked into the editor configs; skills runs last because it downloads and extracts zip packages and is the slow one.

**This only works from a shell on an Agent Studio server.** It talks to the local anasync API (`http://localhost:8051`, override with `AST_ANASYNC_URL`), not to the platform API — no platform credential, no `~/.ast` access. Anywhere else it fails with `ANASYNC_UNREACHABLE` ("cannot reach anasync API at … — this command must run on the Agent Studio server itself") and prints the equivalent `curl`.

**Exit codes.** 0 = every selected group succeeded (in check mode: no drift). 1 = anasync unreachable, a group failed, or `--check` is unsupported. **3 = check mode found drift — a report, not a failure**, so it prints no error envelope. Script it:

```bash
ast refresh --check; [ $? -eq 3 ] && echo "something is out of date"
```

**After refreshing secrets, tell the user to open a new shell.** `$AST_PATH/.secrets.env` is sourced at shell startup, so refreshed values are invisible in the current shell and to every agent already running — including you. Do not re-run `ast refresh` expecting the current shell to pick them up; it will not.

**`--check` and per-item detail need anasync-api 0.0.14 or newer** (the CLI gates on the `refresh.check` capability from `/info/version`, not on the version number). On an older server, `--check` is refused before any request is sent (the older API ignores the parameter and would write), and an apply run prints the aggregate message per group instead of per-item outcomes.

`--json` is a projection of the fields this CLI version understands, never the response body. Group keys use the URL spelling, so the MCP key is hyphenated:

```bash
ast refresh --json | jq '.groups["mcp-servers"].summary'
```

## rules — Named rules

Rules are named markdown resources in Only you, a workspace or the library. Every rule that is on is delivered in full; no rule takes precedence over another. Platform and service rules stay separate.

| Command | Required Options | Optional |
|---------|-----------------|----------|
| `rules get` | — | `--rule-id`, the shared get flags (see **The flags every type shares**) |
| `rules create` | `--name`, `--content` or `--content-file`, one of `--workspace-id`, `--organization-id`, `--personal` | — |
| `rules edit` | `--rule-id` | `--name`, `--content` or `--content-file` |
| `rules delete` | `--rule-id` | — |
| `rules get-platform` | — | — |
| `rules get-service` | `--service-id` | — |

```bash
ast rules get --workspace-id <WS_ID>                    # the rules its servers get
ast rules get --mode workspace --workspace-id <WS_ID>   # the workspace's own rules
ast rules get --organization-id <ORG_ID>
ast rules get --personal
ast rules get --rule-id <RULE_ID>
ast rules create --workspace-id <WS_ID> --name "Code review" --content-file rules.md
ast rules edit --rule-id <RULE_ID> --content-file rules.md
ast rules delete --rule-id <RULE_ID>
ast resources disable --type rule --ids <RULE_ID> --workspace-id <WS_ID>
ast rules get-platform
ast rules get-service --service-id <SERVICE_ID>
```

`--content` and `--content-file` send literal markdown, preserving file bytes and allowing an explicitly empty body. Edits replace that named rule's content; read it first when extending it. Never JSON-encode the markdown. Library rule writes and workspace default changes require an organization admin.


## schema — Schema introspection

| Command | Required Options |
|---------|-----------------|
| `schema types` | — |
| `schema fields` | `--type-name <TYPE_NAME>` |
| `schema commands` | — |
| `schema parse -- <argv>` | — |

## Connector reads and actions

The command manifest is the API: run `$CLI schema commands` for full help, fixed values, defaults,
repeatability, and the read/change/delete class. Visible aliases and hidden guess-catchers are separate.
Use the canonical names; renamed commands and options have no compatibility aliases.

- `$CLI agents get [--agent-id A] [--name N]` lists agents you may run and their capabilities.
- `$CLI agents run --agent-id A --prompt P [--session-name S]` returns runId, sessionId and duplicate.
  Answer a question by running again with the same session name and the answer as prompt.
- `$CLI agents run-status --run-id R [--cursor N] [--wait-seconds N]` reads status, error, text,
  events and questions. Wait is 0–120 seconds, default 0. Agent commands accept `--organization-id`.
- `$CLI volumes files create-folder --volume-id V --dir D` creates the empty folder idempotently.
- `$CLI skills download-url --skill-id S [--workspace-id W]` records one invocation and returns its URL, so it is a change; `skills files get` reads a skill's files without counting a use.
- `$CLI skills check --files '{"path":"SKILL.md","content":"..."}'` validates a complete package;
  repeat `--files` for each file. `--path DIR` reads local files and is unavailable through the connector.
- `$CLI skills unused [--organization-id O] [--days N]` reports enabled skills with no invocation.
- `$CLI skills usage (--skill-id S or --organization-id O) [--days N]` reads grouped usage counts.
  Both lookback periods accept 1–365 days and default to 30.
- `$CLI instance-types get [--instance-type T ...]` reads all instance types with CPU, RAM, GPU, supported and preferred fields.
- `$CLI skills copy-to-volume --skill-id S --volume-id V [--workspace-id W]` copies the published package onto a volume; the optional workspace attributes the invocation.
- `$CLI workspaces repos get --workspace-id W` lists repository records.

There are no idempotency-key options. Share links cannot be listed by GraphQL; keep the shareId
from `volumes files share`. Organization and account deletion are Studio-only.
