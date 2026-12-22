# Eclipse Agent Studio CLI

A fast, minimal-dependency CLI for managing services, workspaces, volumes, and more on the Eclipse Agent Studio platform.

[Claude Code](#claude-code) | [Gemini CLI](#google-gemini-cli) | [Codex](#openai-codex) | [CLI Only](#cli-only-linuxmacos) | [CLI Usage](#quick-start)

## AI Agent Integration

The `ast` skill uses the [Agent Skills open standard](https://agentskills.io/specification)
and works across Claude Code, Google Gemini CLI, and OpenAI Codex.

### Claude Code

**Plugin** (recommended — auto-installs binary + skill):

```bash
# 1. Add the marketplace (one time)
/plugin marketplace add https://github.com/Eclipse-Space/ast-cli

# 2. Install the plugin
/plugin install ast
```

Or use `/plugin` and follow the interactive menu.

This installs the `ast` plugin, which:
- Adds the `/ast:ast` skill to Claude Code
- Adds the `/ast:server` command, which signs you in and gets you a running server

After installing, reload plugins to activate the new commands (no restart needed):

```
/reload-plugins
```

Then run `/ast:server` to get started:

```
/ast:server
```

This will check if you're logged in, walk you through authentication (or registration), and help you create your first workspace and server.

**Standalone skill** (skill only):

```bash
curl -fsSL https://raw.githubusercontent.com/Eclipse-Space/ast-cli/main/install-claude-skill.sh | bash
```

Installs the binary and skill to `~/.claude/skills/ast/`.
Run `/reload-plugins` to activate `/ast` without restarting.

---

### Google Gemini CLI

**Extension** (recommended — includes context file + skill):

```bash
gemini extensions install https://github.com/Eclipse-Space/ast-cli
```

**Standalone skill** (skill only):

```bash
curl -fsSL https://raw.githubusercontent.com/Eclipse-Space/ast-cli/main/install-gemini-skill.sh | bash
```

Installs the binary and skill to `~/.gemini/skills/ast/`.
Restart Gemini CLI to activate.

---

### OpenAI Codex

```bash
curl -fsSL https://raw.githubusercontent.com/Eclipse-Space/ast-cli/main/install-codex-skill.sh | bash
```

Installs the binary and skill to `~/.codex/skills/ast/`.
Restart Codex to activate.

---

## CLI Only (Linux/macOS)

For terminal users who want the `ast` binary without AI agent integration.

### One-liner (recommended)

```bash
curl -fsSL https://raw.githubusercontent.com/Eclipse-Space/ast-cli/main/install.sh | bash
```

This downloads the pre-built binary for your platform, verifies its checksum, and installs it to `~/.local/bin/ast`.

To install to a custom location:

```bash
AST_INSTALL_DIR=/usr/local/bin curl -fsSL https://raw.githubusercontent.com/Eclipse-Space/ast-cli/main/install.sh | bash
```

### Build from source

If the one-liner doesn't work (e.g., restricted network, unsupported platform), you can build from source.

**Dependencies:**
- [git](https://git-scm.com/downloads)
- [Rust/cargo](https://rustup.rs) — install with: `curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh`

```bash
git clone https://github.com/Eclipse-Space/ast-cli.git
cd ast-cli
cargo build --release
cp target/release/ast ~/.local/bin/
```

## Local kit (for ast setup)

`ast setup` works from a local kit: a tarball of the launchers and tool-server code it needs. `ast` has it built in, so setup needs no download; `--kit <file>` uses a file instead. The current kit is version `2026.11.3`. It is attached to every `ast` release from that version on, next to the binaries, together with a `.sha256` file. You need only [uv](https://docs.astral.sh/uv/) on the machine; the kit brings the rest.

```bash
V=2026.12.1
curl -fLO "https://github.com/Eclipse-Space/ast-cli/releases/latest/download/ast-local-kit-$V.tar.gz"
curl -fLO "https://github.com/Eclipse-Space/ast-cli/releases/latest/download/ast-local-kit-$V.tar.gz.sha256"
sha256sum -c "ast-local-kit-$V.tar.gz.sha256"    # macOS: shasum -a 256 -c "ast-local-kit-$V.tar.gz.sha256"
mkdir -p <folder>/.ast/kit && tar -xzf "ast-local-kit-$V.tar.gz" -C <folder>/.ast/kit
```

`sha256sum -c` must print `ast-local-kit-2026.12.1.tar.gz: OK` before you unpack. `releases/latest` resolves only once a non-prerelease release carries the kit; to fetch it from a prerelease, replace `releases/latest/download` with `releases/download/<tag>`.

## Set up a folder (ast setup)

`ast setup` turns an empty folder into an Agent Studio workspace for Claude Code: the workspace's rules, skills, plugins, tool connections, services and secrets, under a key of its own. It needs your personal key (`AST_API_KEY`) or an `ast auth login`. The [local kit](#local-kit-for-ast-setup) is built into `ast`. Secrets go into `.env` and Claude Code's settings, except names starting with `ANTHROPIC_`, `CLAUDE_CODE_` or `OTEL_`, which stay in `.env` only.

```bash
ast setup                 # asks a few questions
ast setup --yes --dir ~/w # asks nothing
```

To refresh a folder after the workspace changed, run `ast setup --yes --dir <folder>` again; it keeps the folder's organization and workspace. A folder does not follow the workspace by itself. (`ast refresh` is for Agent Studio servers, not folders.)

With no questions and a personal key (a workspace key is refused, exit 2). If you belong to more than one organization, `--yes` exits 8 unless you also pass `--org`, because the organization is chosen before `--workspace` is looked up:

```bash
AST_API_KEY=<your personal key> ast setup --yes --dir ~/w --org "<organization>" --workspace "<name>"
```

Flags: `--dir`, `--org` and `--workspace` (id or exact name), `--kit`, `--yes`, `--only rules,skills,plugins,mcp,services,secrets,sources`, `--telemetry` / `--no-telemetry`, `--force` (moves what is in the way to `.ast/backup/`). Add `--env dev` for the dev platform. A folder holding only `.git/` counts as empty; re-running in a set-up folder replaces what setup wrote (secrets only when that run fetches them; otherwise the folder's stay if the organization and workspace are the same), keeps `.ast/setup.json`'s `installId`, makes a new 90-day folder key and removes the old one.

A re-run keeps the folder's organization and workspace. The wizard lists them first, marked `(current)`, and asks before switching to another (default no), since a switch replaces the folder's secrets, rules, skills and connectors and removes the old folder key. With `--yes` and no `--org` or `--workspace`, the folder's own are used. Naming another with `--org` or `--workspace` switches without asking and prints `Switching this folder from workspace A to B.`; if such a run then fails, the JSON error carries `switched_from` (the earlier organization and workspace). When the folder's workspace is no longer one you can use, the wizard says so and asks for another; with `--yes` setup exits 8.

Usage telemetry is on unless you pass `--no-telemetry` (or answer n in the wizard) or `AST_TELEMETRY_DISABLED` is `1` or `true` in the environment (an explicit `--telemetry` wins over the variable). Setup then creates a telemetry login with the folder's key, valid as long as the key, keeps it in `.env`, and writes `.ast/telemetry.json`. Start Claude Code with `.ast/kit/bin/ast-claude` and accept the folder trust prompt; plain `claude` and the VS Code extension send nothing. Only session and tool events are sent, never prompts or tool inputs. A re-run keeps the login while it has more than 7 days left and the organization and workspace are the same; with `--only secrets` and no kit in the folder, telemetry is skipped. `--no-telemetry` revokes the login, removes `.ast/telemetry.json` and the token cache, and sends no `ast` usage events for that run. `AST_OTEL_AUTH_URL` sets the collector URL; with `AST_API_URL` set to another platform, telemetry is skipped unless it is set.

`--yes` agrees to install Claude Code and uv if they are missing (git and Docker need admin rights: setup prints the steps and carries on). When the folder is not already inside a git repo, setup also runs `git init` there, so Claude Code started in a subfolder still uses the folder's settings. When the folder is inside another repo, setup leaves that repo alone and says so: start Claude Code in the folder itself, or from a subfolder with `.ast/kit/bin/ast-claude`, which passes the folder's settings itself. Outside the folder, setup changes only those programs, Docker images and Claude Code's plugin files (`~/.claude/plugins`).

| Exit | Meaning |
| --- | --- |
| 0 | done |
| 1 | unexpected error (also: the wizard without a terminal and without `--yes`) |
| 2 | no personal credential, or a workspace or organization key; also command-line usage errors |
| 3 | the folder is not empty (and has no `.ast/setup.json`) |
| 4 | platform unreachable or too old |
| 5 | kit file missing or not the kit this `ast` pins |
| 6 | one or more steps failed after the checks |
| 7 | everything else done, but secrets were skipped |
| 8 | organization or workspace not found, ambiguous with `--yes`, or (with `--yes`) the folder's own no longer usable |

Exits 2 to 5 and 8 happen before anything is written. Every failed run is also reported as an error in the usage data.

The end-to-end proof on fresh dev machines is `scripts/proof/ast-setup-dev-vm.sh` in the private source repo (ast-cli-src); it needs the dev AWS profile.

When a step fails at a terminal, setup says what failed, why and what to do in plain words (for a repo it could not copy: no GitHub login, no access, or GitHub not reachable), ends with `Setup finished with N problems: …` and the log's path, and prints no JSON error; the exit status is still 6. Piped, with `--format`, or with `AST_AGENT=1`, a failed step keeps the kit's own reason, the end of its output and the JSON error on stderr.

## Quick Start

### 1. Authenticate

Log in via browser (OAuth2 PKCE flow):

```bash
ast auth login
```

At a terminal this prints numbered steps with the sign-in link on a line of its own. There are three ways, chosen for you:

- **Link (default):** open the link in any browser, on this or any other device (so it works on a server reached over SSH). `ast` waits and carries on when you have signed in.
- **Paste back:** where there is no sign-in relay (a local stack, a per-PR preview), open the link, then copy the address the browser ends on (it starts with `http://localhost:9090` and shows an error page, which is expected) and paste it at the prompt.
- **`--interactive`:** opens a browser on this machine and listens for the answer; if no browser opens, it falls back to paste back.

`NO_COLOR` or `TERM=dumb` keeps the same steps without colour or symbols. Run by an agent (output not a terminal, `--format` given, or `AST_AGENT=1`) through a sign-in relay, it prints the `[AUTH_URL]`/`[INSTANCE_ID]`/`[WAIT_TOKEN]`/`[ACTION]` labels for `ast auth callback` and exits. With no relay, an agent gets `[AUTH_URL]` and `[WAITING]`, and the command reads the pasted redirect address from stdin; with `--interactive` it may instead wait for the browser callback.

To target a specific environment:

```bash
ast auth login --env dev
ast auth login --env test
```

### 2. Verify Your Identity

```bash
ast auth whoami
```

### 3. List Workspaces

```bash
# JSON output (default)
ast workspaces get

# Table output
ast workspaces get --format table

# Filter by organization
ast workspaces get --organization-id <ORG_ID>
```

### 4. Log Out

```bash
ast auth logout
```

## Publish with Git (version history)

Every service and skill is a Git repository on the platform's Git server, and
you publish one commit of your own branch. One sign-in sets everything up:

```bash
ast auth login                        # also sets up Git for the platform's Git server
ast services clone weather-service    # the published version, on your own branch
git commit -am "Retry the fetch tool" # change files and commit, as in any repository
ast services publish                  # refuses uncommitted changes; pushes; publishes
ast services rollback --version 20              # publishes v20's files as a new version (asks first; --yes skips the question)
ast services publish --test-build     # builds on this machine to test; never publishes
```

Skills work the same way: `ast skills clone`, `ast skills publish` (`--version`
to choose the version, or `patch`, `minor` or `major` to bump it, else the next patch), `ast skills rollback`.
`ast skills create` and `ast services create` create records only and print the
`ast skills clone <id>` or `ast services clone <id>` command to run next.
A skill's description lives in its package's `SKILL.md`; `skills create` does not
accept `--description`. Edit the package in its Git copy, commit, and publish it.
`ast skills edit --name/--description` publishes a patch version.

- **Your branch** is `<user>-<machine>-develop` (on an editor, for the editor's
  own platform, the editor's branch `editor-<editor id>-develop`). Publish pushes it, publishes its
  last commit and follows the publish job (`-m` sets the version message;
  `--no-poll` returns at once, and `ast services publish-status --job-id <job>` follows
  it later). If someone published since you started, the platform refuses and
  says what to do.
- **After a publish** (`publish` or rollback, when it follows the job) your branch starts
  again from the new main, keeping only the commits made after the published
  one, so a rollback stays rolled back; uncommitted files stay. If Git refuses,
  it says which command to run. After `--no-poll`, run `publish-status` in the same Git copy:
  when the job is one of that copy's own service or skill it does the same there.
  Anywhere else, or for another service's or skill's job, it only reports the job
  and leaves the folder as it is.
- **Rollback asks first.** Where there is no terminal to ask on, pass `--yes`;
  without it the rollback is a usage error (exit 2) and nothing is sent. `clone` starts from main when your branch on
  the server holds nothing unpublished.
- **The Git login** is a token for this machine, one per platform, kept in
  `~/.ast/gitea.json` (mode 0600). A Git command uses the login of the platform
  it targets (`--env`, `AST_ENVIRONMENT`, `AST_MANAGER_URL`), sets one up from
  your sign-in to that platform when there is none, and never uses another
  platform's. Git gets it from `ast auth git-credential`, which is set as the
  credential helper for each platform's Git server only and renews the token
  before it expires. It never appears in a remote, `.git/config` or a log.
  `ast auth logout` revokes the tokens and forgets them all. A `gitea.json`
  from an older ast, which held one login, is read as that platform's login.
- **On an editor**, Git commands for the editor's own platform use the editor's
  Git login (its owner's), which the editor keeps up; ast stores nothing for
  it and leaves Git config alone. Other platforms use their own logins.
- **Service settings** — name, description and instance — are edited with
  `ast services edit`; publish no longer reads them from `service.yaml` or
  writes `remotes:` into it.

`--test-build` needs no sign-in.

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

## Authentication Methods

The CLI supports multiple auth methods, resolved in this priority order:

| Priority | Method | Usage |
|----------|--------|-------|
| 1 | Bearer token | `--bearer-token <TOKEN>` or `AST_BEARER_TOKEN` env var |
| 2 | API key (CLI) | `--api-key <KEY>` or `AST_API_KEY` env var |
| 3 | API key (config) | Stored in `~/.ast/config.yaml` |
| 4 | Keychain token | Stored automatically after `auth login` |

Config, tokens, and upload checkpoints live under `~/.ast/` by default; set
`AST_CONFIG_DIR` to relocate all of them (see server mode below).

### Using an API Key

```bash
# Via flag
ast workspaces get --api-key <YOUR_KEY>

# Via environment variable
export AST_API_KEY=<YOUR_KEY>
ast workspaces get
```

### Server mode — running `ast` inside a service

Long-running services (the MCP gateway, the SimRunner server) subprocess `ast`
with injected credentials. Set this environment for every invocation so the
CLI touches nothing outside the service's own scratch space:

```bash
AST_BEARER_TOKEN=<token>      # or AST_API_KEY — the injected credential
AST_NO_DOTENV=1               # ignore any .env in/above the working directory
AST_CONFIG_DIR=/scratch/ast   # config, token, and upload checkpoints go here, not $HOME
AST_TELEMETRY_DISABLED=1      # no PostHog events, no ~2 s flush per invocation
                              # (ast setup writes it to a folder's .env when telemetry is off)
AST_ORGANIZATION_ID=<org>     # pin context explicitly
AST_WORKSPACE_ID=<ws>         # pin context explicitly
AST_CLIENT_NAME=<client>      # optional: the client you act for, sent as x-client-name
AST_CLIENT=<marker>           # optional: sent as x-client (the connector sets mcp-connector)
```

With this contract in place:

- A stray `.env` in the service working tree cannot override the injected
  credential (without `AST_NO_DOTENV`, `.env` values take precedence over
  inherited environment variables by design).
- No `~/.ast` is created or read — all state follows `AST_CONFIG_DIR`.
- An explicit `AST_BEARER_TOKEN`/`--bearer-token` or API key never triggers
  the OAuth refresh path, so an auth failure surfaces immediately instead of
  reading and rewriting the stored token file. Refresh still works for
  interactive `auth login` sessions.
- With `AST_CLIENT_NAME` set, every GraphQL request carries it as
  `x-client-name`, so the platform can record which client a change came
  from. Presigned storage uploads never carry it.
- `AST_CLIENT` is sent the same way, as `x-client`, with the same rules for
  what is dropped.

These behaviors are pinned by the `tests/server_mode.rs` and
`tests/client_name.rs` integration tests.

## Environments

| Name | Flag | API |
|------|------|-----|
| Production (default) | `--env prod` | `api.studio.eclipse.space` |
| Staging | `--env staging` | `api.studio.staging.eclipse.space` |
| Dev | `--env dev` | `api.studio.dev.eclipse.space` |

## Commands

```
ast auth login       Log in via browser (OAuth2 PKCE); also sets up Git
ast auth logout      Clear stored credentials and revoke this machine's Git tokens
ast auth claude-token setup   Store your long-lived Claude login as your own secret
ast auth claude-token status  Say whether your Claude login is stored
ast services clone   Clone a service and create your own branch (also skills clone)
ast services publish  Publish your branch's last commit (also skills publish)
ast services rollback  Publish an earlier version's files as a new version
ast auth whoami      Show current user info
ast workspaces get   List workspaces
ast workspaces members add|remove  Add or remove workspace members (--emails)
ast workspaces duplicate  Copy a workspace (--volume-ids copies a volume's files)
ast workspaces transfer   Give a workspace and its servers to another member
ast workspaces thumbnail-upload-url  Get a link to PUT a PNG to (1 h), for a workspace's thumbnail
ast workspaces edit-thumbnail    Set a workspace's thumbnail from an image inside its own files (--thumbnail is its key)
ast servers edit     Change a server's name, type, auto-stop/delete/update, SSH or visibility
ast servers members add|remove  Add or remove server members
ast web-apps register|edit|delete  Give a server port a web address; change or remove it
ast categories create|edit|delete  Change the organization's categories (admins only)
ast tags delete|strip-and-delete  Delete a tag, or strip it from every resource first (admins only)
ast license-access get|add|set-up|remove  Put a server on the license server allowlist (add is a paid start)
ast skill-sources get|add|remove  Load a Git repository's skills on every editor in a scope
ast users get|edit|set-preference  Your own account: name and preference (changes need your own sign-in or a user key)
ast ssh-keys get|create|delete  Your SSH public keys (the key text inline)
ast llm-models get|set-default  The model list and the organization's default model (admins set it)
ast skills files get  Read published files, or one file with --ref and --file-path
ast skills draft save|publish  Save and publish the server draft without a checkout
ast skills versions get  Read published releases
ast skills versions diff get  Read file changes between releases
ast skills draft get|combine|resolve|discard  Read your Git-flow draft branch, merge main into it, resolve conflicts, or delete it
ast base-images get List the organization's base images and their tags
ast base-images push Publish a local Docker image as a base image (--image name:tag)
ast base-images pull Copy a published base image into this machine's Docker
ast secrets get      List secrets (metadata only)
ast secrets create   Create a secret
ast secrets edit     Change a secret's value
ast secrets delete   Delete a secret
ast resources get       List resources with their status when a workspace is given
ast resources enable     Turn resources on in a workspace (or a personal one for you)
ast resources disable    Turn resources off in a workspace (or a personal one for you)
ast resources remove     Remove library resources whose default is Off from a workspace
ast resources set-default  Set a library resource's workspace default (off, on, required)
ast resources move-to-library  Move a workspace resource into the library
ast resources activity   Page through resource activity
ast rules get/create/edit/delete  Manage named rules
ast persistent-services get    List persistent services, or read one in detail (tools, inputs, gaps)
ast preauth status   Show per-name pre-auth enrollment status (on a server)
ast preauth seed     Store this server's gh, Claude and Codex logins on the platform
ast refresh          Re-sync skills, rules, MCP config and secrets (on a server)
ast refresh --check  Report drift without writing (exit 3 when drift is found)
ast schema commands  Every command with its class, options and marks, as JSON
ast schema parse -- <argv>  How `ast <argv>` would parse, without running it
```

Further command groups: `organizations`, `members`, `volumes`, `volumes files`,
`agents`, `instance-types`, `services`, `persistent-services`, `skills`,
`servers`, `mcp-servers`, `api-keys`, `base-images`, `tags`, `categories`, `license-access`, `skill-sources`, `users`, `ssh-keys`, `llm-models`, `web-apps`, `preauth`, `refresh`,
`rules`, `schema`.
Run `ast <group> --help` for details.

## Command manifest and request parsing

Two `ast schema` commands let a program that wraps `ast` ask what a command line means before it
runs anything. Neither needs a credential, a home folder or network access, and neither prints a
credential's value. Their output is always JSON, whatever `--format` says.

```
ast schema commands                      # the whole command tree
ast schema parse -- services get --limit 5   # what this argv would parse to
```

`schema commands` prints `manifest_version` (`"3"`), `cli_version`, `global_args` and `commands`.
Each command has its canonical `path`, full `about`, `class`, `confirm`, `target`, `hidden`, and `args`.
`aliases` lists visible aliases for each path part; `hidden_aliases` holds only the `list`, `orgs`
and `ws` guess-catchers. Old renamed commands and options are rejected.
Each argument carries `name`, `positional`, `index`, `short`, `aliases`, `hidden_aliases`,
`help`, `possible_values`, `default` (an array of default values), `repeatable`, `takes_value`,
`required`, `env` and `mark`. Fixed-value options reject unknown values and list the allowed ones.

- `class` is `local_only`, `read`, `change` or `delete`, independent of option values.
  `get`, `*-status`, `check` and `download-url` read, except `skills download-url`, which changes
  because it records one skill invocation; `delete`, `remove`, `revoke` and
  `discard` delete. Other actions change records. Info/report commands are reads.
  `volumes files download-url` reads and `volumes files upload-url` changes.
- `confirm` is `form` for deletes (except job records and share-link revocation), job-cancelling
  persistent-service changes, organization member adds/edits, workspace transfers, SSH key and
  API key creation and volume sharing; `none` for other changes. Reads and local-only commands have null.
  Organization and account deletion are available in Studio only.
- A `form` delete has a `target`: `path` names its read, `args` lists delete arguments to forward
  unchanged, and `matches` maps JSON record fields to delete arguments whose values select records
  from a list. Optional `fixed_args` supplies literal read options, such as a `--fields` selection.
  Keep the same organization/workspace context and follow list pagination. For example,
  volume deletion uses `{"path":["volumes","get"],"args":["--volume-id"],"matches":{}}`;
  server deletion uses `{"path":["servers","get"],"args":["--editor-id"],"matches":{}}`.
  Web apps use `web-apps get --app-id` to find the record across pages. Membership removal reads
  explicitly select `users` alongside the workspace/server id and name. Workspace repository
  removal takes only the repository id, while its read, `workspaces repos get`, needs the
  workspace id; skill-source removal likewise cannot infer workspace scope from its id;
  both have null `target`, so the connector shows the form using only the command arguments.
  Commands that do not require a delete lookup also have null `target`.
- `mark` is `local_path` for an option whose value is a local path, `fetched_url` for a URL ast
  contacts, `stored_url` for a URL it only saves, `secret_value` for inline secrets, credential-bearing MCP configs and wait tokens,
  and null otherwise. File arguments that supply secrets retain `local_path`.

Consumers use these marks to decide what to allow and when to request confirmation.
A command or option missing from the tables in `src/cli/manifest.rs` fails the tests.

`schema parse -- <argv>` takes the arguments after `--`, without the program name, and parses them
with the same command and environment a real run uses. It answers with `outcome` (`command`,
`help`, `version` or `usage_error`), `path`, `class`, `confirm`, `target`, `args` and `error`. Each arg reports its
`values` and `source` (`command_line`, `env` or `default`), and the variable's name as `env` when
it came from the environment. `--api-key`, `--bearer-token` and arguments marked `secret_value` report `"redacted": true` and no
value, from any source. Nested `schema parse` argv is also redacted. Parse diagnostics replace
candidate secret values with `<redacted>`, including values inside nested parses. A generic diagnostic is used when a candidate starts with `-` or cannot be redacted safely. A usage error has `error.kind` `usage`, or `unknown_command` for a verb
`ast` does not have, and clap's message in `error.message`. The exit code is 0 either way: the
answer is the result.

The output is a stable contract: additive within `manifest_version`; any removal or rename of a
field or value bumps it.

Where `AST_AUTH_DISABLED` is set, `ast` refuses every command the manifest classes `local_only`
(error code `AUTH_DISABLED`). `services create` and `skills create` always create only the record;
cloning is a separate command.

## Base Images

A base image is a Docker image an organization's services build on with their
own `FROM` line, for an image that exists only on one machine (one built from a
large installer, say): the platform builds services in the cloud and can't pull
it. Members of the organization only, on organizations that publish through Git.

```bash
ast base-images push --image ansys-edt-base:2025r2   # refused if the tag is published or the image isn't local
ast base-images get --format table
ast base-images pull --image ansys-edt-base:2025r2   # tags it ansys-edt-base:2025r2 locally
```

A service then keeps `FROM ansys-edt-base:2025r2` in `.devcontainer/Dockerfile`.
Tags are never overwritten: a new version of a base is a new tag. Push and pull
run until they finish, with Docker's progress on stderr, and log in with a
temporary Docker config that is removed afterwards, never your own.

## Volume Data

```bash
# Upload a file (multipart + resumable above 50 MiB; re-run after an
# interruption to resume from the last completed part)
ast volumes files upload --volume-id <VOL_ID> --file ./results.zip --key results/results.zip

# Download files — nested keys work, content is streamed to disk. Since
# 0.1.4 the key's directory structure is preserved under --output-dir
# (this example writes ./results/sim-runner/jobs/<SIM_ID>/results/out.bin);
# pass --flat for the pre-0.1.4 layout (./results/out.bin)
ast volumes files download --volume-id <VOL_ID> \
  --keys sim-runner/jobs/<SIM_ID>/results/out.bin --output-dir ./results

# Presign for external tools — bare URL(s) on stdout with --format table
# (URLs expire after 24 h; for multipart sizes the part URLs print one per
# line with uploadId/partSize on stderr); --format json returns the full
# contract, including multipart part URLs + uploadId for large presigned
# uploads
aria2c -x16 "$(ast volumes files download-url --volume-id <VOL_ID> --key results/out.bin --format table)"

# Register an object uploaded via presigned PUT (uploads via
# `ast volumes files upload` finalize automatically). Pass the s3Key from upload-url JSON.
ast volumes files finalize-upload --key <ORG_ID>/<VOL_ID>/results/out.bin

# Public link to one file, 1 h here (anyone holding it can download it); keep the shareId
ast volumes files share --volume-id <VOL_ID> --key results/out.bin --expires-in 3600
ast volumes files revoke-share --share-id <SHARE_ID>

# Zip a folder; repeat the same request until it answers the download link, or cancel
ast volumes files request-archive --volume-id <VOL_ID> --dir results/
ast volumes files cancel-archive --job-id <JOB_ID>

# Move or rename a file, or a folder (trailing '/'); refused, and nothing moves, if --source is missing or --key exists
ast volumes files move --volume-id <VOL_ID> --source results/out.bin --key archive/out.bin
ast volumes files move --volume-id <VOL_ID> --source results/ --key archive/

# Thumbnail upload link (valid 24 h, no finalize step)
curl -X PUT -T thumb.png "$(ast volumes files thumbnail-upload-url --volume-id <VOL_ID> --key results/out.bin --format table)"
```

The options of these commands, with defaults and bounds, are in `skills/ast/SKILL.md`.

## Skills

```bash
# Download a skill's package archive
ast skills download --skill-id <SKILL_ID>                    # → ./<name>.zip
ast skills download --skill-id <SKILL_ID> --output pkgs/     # → pkgs/<name>.zip
ast skills download --skill-id <SKILL_ID> --output my.zip    # exact path
```

**Package-fetch contract** (for consumers mirroring this operation, e.g. the
MCP gateway's `load_skill`):

- The operation is the `getSkillDownload(skillId)` GraphQL query, returning
  `{ skillId, name, url }`. The `url` is a presigned HTTPS GET valid for
  **24 hours** (`X-Amz-Expires=86400`), same TTL as volumes files download-urls.
- The `s3Url` field on `getAgentSkills` is an `s3://` storage locator and **cannot
  be fetched directly** — always go through `getSkillDownload`.
- The archive is a **zip** with `SKILL.md` at the root (the Agent Skills
  package layout).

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

### Old command forms

The old forms are gone: ast refuses them as usage errors (exit 2). Their new forms:

| Old form | New form |
|---|---|
| `resources switch --enabled true` / `false` | `resources enable` / `resources disable` |
| `resources set-reach --reach off-by-default\|on-by-default\|required` | `resources set-default --default off\|on\|required` |
| `resources get`, `resources activity` with `--first`, `--after` | `--limit`, `--cursor` |
| `resources activity --action DISABLED`, `REACH_CHANGED`, … | `--action disabled`, `default-changed`, … |
| `skills overrides`, `mcp-servers overrides` | `resources get --type skill\|mcp-server --workspace-id <WS>` |
| `skills toggle-override`, `mcp-servers toggle-override`, `plugins attach` / `detach` | `resources enable` / `disable --type skill\|mcp-server\|plugin --ids <ID> --workspace-id <WS>` |
| `services add-to-workspace` / `remove-from-workspace` | `resources enable` / `disable --type service --ids <ID> --workspace-id <WS>`; for persistent services, `persistent-services add-to-workspace` / `remove-from-workspace` |
| `volumes add-to-workspace` / `remove-from-workspace` | Same with `--type volume` |
| `--enabled` on `skills edit`, `mcp-servers create`/`edit`, `plugins add`/`upload`/`edit` | A workspace's or personal resource: `resources enable` / `disable`; a library resource: `resources set-default` |
| The JSON key `enabled` in `skills get`, `mcp-servers get`, `plugins get`, `mcp-servers create`/`edit` and `plugins add`/`upload`/`edit` | `statusInWorkspace.isOn` (on in a workspace), `ownerEnabled` (a personal resource, for you) or `reach` (a library resource's workspace default) |
| `skills get`, `mcp-servers get`, `plugins get` with `--mode aggregated` | `resources get --workspace-id <WS> --type <TYPE> --is-delivered-to-servers true` |
| `skills get --scope-type` | `skills get --mode` |
| `--scope-type organization\|workspace\|user` on `skills create`, `mcp-servers create`, `plugins add`/`upload` | `--organization-id <ORG>`, `--workspace-id <WS>` or `--personal`, as every create takes them; one is required |
| `mcp-servers create`/`edit --tag` | `--tags`, as every create and edit names it |
| `--organization-id` on `secrets delete` and `volumes delete` (it did nothing) | — |
| `skills get`, `mcp-servers get`, `plugins get`, `secrets get`, `rules get` printing every page | One page: `--limit` (50; 1–500) and `--cursor`, like `services get` and `volumes get`; `rules get` prints `getRules` |
| `rules get-organization`, `get-workspace`, `get-user` | `rules get --organization-id <ORG>`, `rules get --mode workspace --workspace-id <WS>`, `rules get --personal` |
| `volume-data get`, `upload`, `download`, `delete` | `volumes files get`, `upload`, `download`, `delete` |
| `volume-data presign --method get` / `put` | `volumes files download-url` / `volumes files upload-url` |
| `volume-data finalize` | `volumes files finalize-upload` |
| `auth status` | `auth poll` |
| `services instance-types` | `instance-types get` |
| `processes get` | `persistent-services get` |
| `service-jobs get`, `create`, `delete` | No replacement |
| `persistent-services jobs status` | `persistent-services jobs get --ps-job-id <ID>` |
| `persistent-services jobs create --volumes` | `--volume-ids` |
| `persistent-services update` | `persistent-services edit` |
| `persistent-services restart-instance` / `remove-instance` | `persistent-services instances restart` / `persistent-services instances delete` |
| `web-apps update` | `web-apps edit` |
| `servers update` (it only set the server's updated time) | No replacement; `servers edit` changes a server's settings |
| `services deploy`, `skills deploy` | `services publish`, `skills publish` |
| `rules edit-organization`, `edit-workspace`, `edit-user` | `rules create --name <NAME> --content-file rules.md` with `--organization-id <ORG>`, `--workspace-id <WS>` or `--personal`, or `rules edit --rule-id <ID> --content-file rules.md`; for every workspace, then `resources set-default --type rule --id <ID> --default required` |

`services get` and `volumes get` keep `--fields`; use the repeatable `--text`, `--tag` and `--category` filters. `volumes get --workspace-id` lists what the workspace's servers get: volumes on there, or used by a service that is on there.

Parameters the new model has no meaning for are gone too, and refused the same way: `secrets create --all-workspaces` and a second `--workspace-id`, `secrets edit --workspace-id` and `--all-workspaces` (change where a secret is available with `resources enable`/`disable --type secret` and `resources set-default --type secret`), and `volumes create`/`edit --permission` (volumes are always writable; `volumes get` still shows `permission`).

## Plugins

Claude Code plugins, from a supported marketplace (`claude-plugins-official`,
`claude-community`) or uploaded as a custom directory/.zip (max 10 MB) containing
`.claude-plugin/plugin.json` with a `name` of letters, digits, `-` or `_`.
`get` (alias `list`), `edit` and `delete` work on both kinds. A plugin in the organization's library starts with
workspace default Off: off until a workspace turns it on or its workspace default is raised.

```bash
ast plugins add --name commit-commands --organization-id <ORG_ID>   # = commit-commands@claude-plugins-official
ast plugins upload --file ./my-plugin --organization-id <ORG_ID>     # or --workspace-id, --personal
ast plugins get --mode organization --organization-id <ORG_ID>       # the library, on in workspaces or not
ast plugins get --workspace-id <WS_ID>                               # what the workspace's servers get
ast plugins edit --plugin-id <PLUGIN_ID> --description "..."          # "" clears
ast plugins delete --plugin-id <PLUGIN_ID>                           # also removes its workspace choices
ast resources enable --type plugin --ids <PLUGIN_ID> --workspace-id <WS_ID>
ast resources disable --type plugin --ids <PLUGIN_ID> --workspace-id <WS_ID>
```

## Persistent Services

Persistent services are long-running solver/tool instances that cache state
between jobs. Jobs queue even when the service is stopped — the platform
auto-starts a stopped service that has queued jobs.

```bash
# List the organization's services: ids, status, description, tool names, default volume, workspace
ast persistent-services get --organization-id <ORG_ID>
ast persistent-services get --workspace-id <WS_ID> --format table   # narrow to one workspace
# One service in detail, by id or exact name: tools, inputs, gaps
ast persistent-services get --name fab-package-automation
# Read raw selected fields
ast persistent-services get --organization-id <ORG_ID> --fields name,persistentServiceId,status
# list a service's servers; instances restart and instances delete take the instanceId printed here
ast persistent-services get --persistent-service-id <PS_ID> --format table

# Submit a job — the payload is {"tool": ..., "inputs": {...}}; volume paths
# use the volume UUID and each volume is declared with --volume-ids
ast persistent-services jobs create \
  --persistent-service-id <PS_ID> \
  --volume-ids <VOLUME_UUID> \
  --payload '{"tool": "no_solve", "inputs": {"project_file": "/workspace/volumes/<VOLUME_UUID>/in.aedt"}}'

# Follow until finalizedAt is set; reports final or timed_out
ast persistent-services jobs get --ps-job-id <PS_JOB_ID> --wait 120
ast persistent-services jobs results --ps-job-id <PS_JOB_ID>

# Create a persistent service (starts its first server) and change it later
ast persistent-services create --service-id <SERVICE_ID> --workspace-id <WS_ID> --name my-ps --idle-minutes 30
ast persistent-services edit --persistent-service-id <PS_ID> --no-idle-minutes

# Lifecycle + queue management
ast persistent-services start --persistent-service-id <PS_ID>
# stop is refused while jobs are active unless --confirmed-job-ids names every one, and cancels them;
# restart needs only the starting or running ones named (it cancels those; queued jobs wait)
ast persistent-services stop --persistent-service-id <PS_ID> --confirmed-job-ids <PS_JOB_ID>
ast persistent-services jobs cancel --ps-job-id <PS_JOB_ID>
ast persistent-services jobs cancel-all --persistent-service-id <PS_ID>
ast persistent-services delete --persistent-service-id <PS_ID>

# Link to / unlink from a workspace
ast persistent-services add-to-workspace --workspace-id <WS_ID> --persistent-service-ids <PS_ID>
```

Every option of `create`, `update` and the other commands is in the table under `persistent-services` in
[skills/ast/SKILL.md](skills/ast/SKILL.md).

### Running a job

1. Find the service with `ast persistent-services get --organization-id <org>`.
   `--organization-id` defaults to `AST_ORGANIZATION_ID`, then the configured
   organization. Page with `--limit` and `--cursor`. `--workspace-id` only narrows
   and is not read from `AST_WORKSPACE_ID`. Read ids from here, never from a document.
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

## Workspaces, servers and web apps

```bash
# Share a workspace, copy one, hand it over
ast workspaces members add --workspace-id <WS_ID> --emails a@example.com --emails b@example.com
ast workspaces duplicate --workspace-id <WS_ID> --name copy --volume-ids <SOURCE_WORKSPACE_VOLUME_ID>  # copies its files in the background
ast workspaces transfer --workspace-id <WS_ID> --email a@example.com   # also gives them its servers; to yourself it is not a no-op
curl --fail -X PUT -T thumb.png "$(ast workspaces thumbnail-upload-url --workspace-id <WS_ID> --format table)" && ast workspaces edit-thumbnail --workspace-id <WS_ID> --thumbnail <WS_ID>/.ana/thumbnail-upload.png

# Change a server (--instance-type needs it stopped); --no-... returns a setting to its default
ast servers edit --editor-id <EDITOR_ID> --auto-stop-timeout-minutes 60
ast servers edit --editor-id <EDITOR_ID> --no-auto-stop-cpu-threshold

# Give a port on a running server a stable address, then remove it
ast web-apps register --editor-id <EDITOR_ID> --port 8642 --name my-app
ast web-apps delete --app-id <APP_ID>
```

Every option, with its default, unit and bounds, is in the tables under `workspaces`, `servers` and `web-apps` in
[skills/ast/SKILL.md](skills/ast/SKILL.md).

## Claude login for agent runs

When you start an agent run, Agent Studio looks for your long-lived Claude login. If it finds one, the run uses your Claude account.

```bash
ast auth claude-token setup    # sign in to Claude once, in the browser
ast auth claude-token status   # "stored" or "not stored"
```

`setup` runs `claude setup-token` for you in your terminal (press Ctrl-C to cancel; nothing is stored) and stores the token as your own secret `CLAUDE_CODE_OAUTH_TOKEN`. It is a personal secret, not an organization secret. The token is never shown. Running `setup` again replaces the stored login.

- It needs a terminal, because you sign in to Claude in a browser.
- If the command cannot read the token from Claude's screen, it shows that screen (with the token, on your own terminal) and asks you to paste the token at a hidden prompt, so the sign-in is not lost. `AST_CLAUDE_TOKEN_TRACE=<file>` writes what Claude printed to that file (mode 0600) with every token character replaced by `X`, plus why the screen was refused.
- It needs your own sign-in (`ast auth login`). A key that belongs to one organization or workspace cannot store a personal secret. Run `ast --api-key= auth claude-token setup`: the empty `--api-key=` ignores a key from `AST_API_KEY` or from an `ast setup` folder's `.env`. If your `config.yaml` holds an `apikey`, remove that entry first. If you chose a platform with `--env` or `AST_API_URL`, repeat it on both commands. The refusal message says the same.
- On a server with no browser, `claude` shows a link. Open it on your own computer, sign in, and paste the code it gives you into the terminal.
- If `claude` is not installed or no token can be read from it, `setup` asks you to paste the token from `claude setup-token`. The input is hidden.
- If the token cannot be read, set `AST_CLAUDE_TOKEN_TRACE=<file>` and run `setup` again: it writes the hidden part of Claude's screen to that file with every long run of letters and digits replaced by its length, so the file never holds the token.

## Secrets

Secrets are environment variables injected into your servers — the place to put
API keys and tokens rather than committing them to a repo.

**Values are write-only.** The platform never returns a secret's value, so
`ast secrets get` lists names and places only. There is no command to read a
value back; if you lose it, replace it with `ast secrets edit`.

### Creating a secret

Pass the value on stdin, from a file, or let the CLI prompt you:

```bash
# From stdin (recommended — keeps the value out of shell history)
echo -n 'sk-abc123' | ast secrets create --name OPENAI_API_KEY \
  --value-stdin --workspace-id <WORKSPACE_ID>

# From a file — use this for multi-line values such as a PEM key
ast secrets create --name GITHUB_APP_PRIVATE_KEY \
  --value-file ./private-key.pem --workspace-id <WORKSPACE_ID>

# Prompt for the value (hidden input)
ast secrets create --name OPENAI_API_KEY --workspace-id <WORKSPACE_ID>
```

`--value <VALUE>` also works, but the value is then visible in your shell
history and in the process list on shared machines. Prefer the options above.

A trailing newline is stripped from `--value-stdin` and `--value-file`, so
`echo` without `-n` behaves as expected.

### Where a secret is visible

A secret lives in one place, made with one request. One of them is required: `--personal` creates in Only you; `--workspace-id` places it in that workspace; `--organization-id` creates a library secret whose workspace default is Off. Change where a secret is available with `ast resources enable|disable --type secret …` (on or off in a workspace) and `ast resources set-default --type secret …` (a library secret's workspace default); `secrets create` takes at most one `--workspace-id` and no `--all-workspaces`, and `secrets edit` changes the value only. Values remain write-only. Names are unique within each place.

`ast secrets get` prints each secret as a resource object, sorted by name: `place`, `ownerId`, `reach` and, with a workspace, `statusInWorkspace`. The old keys `scope`, `userId`, `workspaceIds` and `includeInAllWorkspaces` are gone.

```bash
ast secrets create --personal --name MY_TOKEN --value-stdin
ast secrets create --organization-id <ORG_ID> --name TEAM_TOKEN --value-stdin
ast secrets get --personal
ast resources enable --type secret --ids <ID> --workspace-id <WS_ID>
```

### Bulk import

```bash
ast secrets create --env-file .env --workspace-id <WORKSPACE_ID>
```

One secret per `KEY=VALUE` line. Blank lines, `#` comments, a leading `export `,
and quoted values are handled; for unquoted values a trailing ` # comment` is
stripped, and if a key repeats the last occurrence wins.

**Multi-line values are not supported here** — a PEM key spanning several lines
is rejected rather than truncated. Create those individually with `--value-file`.

### Editing and deleting

```bash
# Replace the value
echo -n 'sk-new' | ast secrets edit --secret-id <SECRET_ID> --value-stdin

# Turn it on in a workspace without touching the value
ast resources enable --type secret --ids <SECRET_ID> --workspace-id <WORKSPACE_ID>

# Delete (prompts for confirmation in an interactive terminal)
ast secrets delete --secret-id <SECRET_ID>
ast secrets delete --secret-id <SECRET_ID> --yes   # skip the prompt
```

Editing cannot rename a secret — delete it and create it again under the new
name.

## Pre-auth

Pre-auth starts a new Agent Studio server already logged in to `gh` and
`claude`. It works by holding your logins as user-scoped `PREAUTH_*` secrets on
the platform and materializing them onto eligible new servers that have pre-auth enabled.

That only happens once you are **enrolled** — once the platform actually holds
those secrets. Enrollment is an upload from a server where you are already
logged in, and it never happens automatically: nothing is uploaded without you
asking for it.

**Enrollment is per name, not all-or-nothing.** There are six `PREAUTH_*`
names (the `gh` hosts file, the Claude credentials, the Claude onboarding keys, the Codex login,
`git config --global user.name` and `user.email`), and each one is either held
by the platform, available on this box, or simply not there. A box that seeded
`gh` and `claude` and then gained a git identity has something left to
contribute, and `status` says so.

Pre-auth is off by default for a new server. To create one that starts signed
in (a Linux server), pass `--preauth`; `ast servers get --format table`
shows a `Pre-auth` column (`on` / `off`). The column is the configured
preference. Pre-auth also works on a shared server (workspace-visible or with
members); anyone who can use the server can then act as its creator with the stored
logins, so turn it on only where you accept that. The CLI cannot turn it on for an existing
server yet; use Edit server in the web app.

```bash
ast servers create --name <name> --storage-size small --workspace-id <WORKSPACE_ID> --preauth
```

```bash
# Where is each name? (says NOT ENROLLED when the platform holds nothing)
ast preauth status

# Enrollment, from a server where `gh` and `claude` are logged in
ast preauth seed

# Store only these names — `status` prints the exact line to paste
ast preauth seed --only PREAUTH_GIT_USER_NAME,PREAUTH_GIT_USER_EMAIL

# Re-upload names this box has already seeded
ast preauth seed --overwrite

# Debugging wrappers — the reconcile loop does both every 5 minutes
ast preauth push          # push locally-rotated credentials back to the platform
ast preauth materialize   # pull platform credentials and write them to disk
```

`status` prints the three name lists whenever the API sends them, and then the
invocation that closes the gap (not when pre-auth is off or the server has no
platform credential):

```
  ENROLLED — the platform holds 2 pre-auth secret(s) for this server's owner.
  on platform:                 PREAUTH_CLAUDE_CREDENTIALS_JSON_B64, PREAUTH_GH_HOSTS_YML_B64
  can be stored from this box: PREAUTH_GIT_USER_EMAIL, PREAUTH_GIT_USER_NAME
  not on this box:             PREAUTH_CLAUDE_ONBOARDING_JSON_B64

  2 more can be stored from this box. Run:
    ast preauth seed --only PREAUTH_GIT_USER_EMAIL,PREAUTH_GIT_USER_NAME
```

`--only` is comma-separated and repeatable, and it changes what a missing input
means: with `--only` the caller has already established that those inputs exist,
so one that has gone missing by the time the server reads it is a **skip** and
the command still exits 0. A plain `ast preauth seed` attempts every name, and a
name whose input is missing is a per-name **error** that exits non-zero, except
a missing Codex login, which is skipped (an invalid Codex `auth.json` is still
an error). A name outside the known names is rejected locally, before any request is made.

`--only` also establishes that the server honours it before uploading anything.
An anasync that does not advertise `enrolment.candidates` on `/preauth/status`
ignores a `names` list and seeds every name, so a selection there would upload
credentials the user never chose. The CLI checks with that read-only request
first and, if the support is not there, refuses ("this server's anasync does not
support per-name seeding; run `ast preauth seed` without --only, or update the
server") without sending the mutation.

`health` follows the same per-name view:

| `health` | Meaning | Enrolled? |
|---|---|---|
| `unenrolled` | the platform holds nothing for this server's owner | no |
| `partial` | the platform holds some names, and this box can still contribute others | **yes** |
| `healthy` | the platform holds everything this box has | yes |
| `degraded` | the last pull was incomplete or has not run | unchanged by this |
| `error` | the last pull failed | unchanged by this |
| `disabled` | pre-auth is off for this server (`ast preauth status` says PRE-AUTH OFF) | — |

**These commands must run on the server itself.** They talk to the local
anasync API at `http://localhost:8051` (override with `AST_ANASYNC_URL`), not to
the platform API — no platform credential is used and nothing under `~/.ast` is
read or written. Off a server you get:

```
cannot reach anasync API at http://localhost:8051 — this command must run on
the Agent Studio server itself (…)
```

plus the equivalent `curl`, so you can run the request by hand on the right box:

```bash
curl -s http://localhost:8051/preauth/status
curl -s -X POST http://localhost:8051/preauth/seed \
  -H 'Content-Type: application/json' -d '{"overwrite":false}'
curl -s -X POST http://localhost:8051/preauth/push
curl -s -X POST http://localhost:8051/preauth/materialize
```

### Output and exit codes

`ast preauth` is a human diagnostic, so it defaults to a readable summary and
takes its own `--json` flag (the global `--format json` default cannot tell
"asked for JSON" from "said nothing"). On **all four** commands `--json` is a
**projection of the known fields** — the same allow-list the summary prints,
rebuilt from the parsed response rather than passed through. No command echoes
the response body in JSON mode: asking for machine-readable output must not
disable the protection against a field the API adds later.

| Command | What `--json` carries |
|---|---|
| `status` | the parsed status fields, including `enrolment.{candidates,held,missing}`, plus a derived `enrolled` boolean so scripts do not have to re-implement the rule |
| `seed` | `status`, `reason`, `selection` (`requested` with `--only`, else `all`), `attempted` (names), and `seeded` / `skipped` / `errors` as `{name, reason?, fix?}` records |
| `push` | `status`, `reason`, `exit`, and `pushed` / `skipped` as the same records |
| `materialize` | `status`, `message`, `operation_id`, `log_file` |

A body the CLI cannot parse projects to a restricted fallback instead — key
*names*, never values: `{"shapeRecognised": false, "enrolled": null, "known":
{…}, "topLevelKeys": […]}` for `status`, and `{"shapeRecognised": false,
"status": …, "reason": …, "topLevelKeys": […]}` for a mutation. The exit code is
decided from the raw body in either case, so what the projection can read never
changes the verdict. Fields whose type the API may
still change (`platformExpiresAt`, `backoffUntil`, `backoffSeconds`,
`pushedExpiresAt`) are restricted to scalars in both modes — an object or a list
there shows as `(unprintable)` rather than being read into — and a
`state.push.terminal` entry contributes its `reason` string and nothing else. An
HTTP error from anasync is reported as its status code plus, at most, FastAPI's
short `detail` message; the response body is never echoed. A **name list** —
`enrolment.candidates`, `enrolment.held`, `enrolment.missing` and
`state.push.seeded` — is printed one entry at a time through an identifier
guard: a `PREAUTH_*` name starts with `PREAUTH_`, is `[A-Za-z0-9_]` throughout
and is at most 64 characters, so an entry that is not — a token-shaped string
included — shows as `(unprintable)`. That holds in both modes and on the
fallback path, so a field the API repurposes cannot echo through a list this CLI
calls names.

`status` exits 0 whenever the API answered — "not enrolled" is a report, not a
failure. `seed`, `push` and `materialize` decide their exit code from the body
(the endpoints answer HTTP 200 either way) and they read it structurally, not
through the typed parse: a per-name error, an overall status of `error`, a
missing status, or a status this CLI does not recognise all exit non-zero. A
result whose success cannot be established is a failure, never a silent
`unknown` and exit 0. Per-name errors are printed on stderr with the API's own fix
text, e.g.:

```
  error    PREAUTH_GIT_USER_NAME — git config --global user.name is unset
```

Failures print the usual structured envelope on stderr, with
`ANASYNC_UNREACHABLE` for a transport failure and `PREAUTH_FAILED` for
everything else.

### No credential value is ever printed

The anasync state file holds sha256 markers, byte counts and timestamps only —
never a value — and the seed/push endpoints return secret *names* only. The CLI
does not rely on that: **every** output path of **every** `preauth` command is
an allow-list, so a field the API starts returning is never echoed by accident.

| Path | What it prints |
|---|---|
| `status` summary | the fields it knows about: health, enabled, state path, target names, status, sha256 prefix, byte count, `platformExpiresAt`, gitconfig key names, push bookkeeping |
| `status --json` | a projection of those same parsed fields plus `enrolled` — not the response body |
| `status` on an unparseable body | the known keys only (health, enabled, `enabledSource`, `statePath`, `enrolment.{enrolled,promptDue,reason,candidates,held,missing}`, `state.push.{seeded,lastAttempt,lastExit,lastError}`) where they hold a scalar, plus the top-level key *names* — with the name-list paths passed through the identifier guard |
| `seed` / `push` / `materialize` summary | the status, the reason, and per-name records: the name, the API's reason and its fix text |
| `seed` / `push` / `materialize` `--json` | a projection of those same parsed fields (see the table above) — not the response body |
| a mutation on an unparseable body | the `status` and `reason` strings plus the top-level key *names*, with `shapeRecognised: false` |

`preauth` also never resolves a platform credential, including in telemetry:
`ast preauth …` skips the auth-derived identity lookup entirely, so no config
file, token file or keyring is read for it.

## Refresh

`ast refresh` re-syncs the platform-managed resources on an Agent Studio server
— skills, the compiled rules, MCP server configuration and secrets — without
sudo and without restarting the editor. It is the manual equivalent of what
anasync does at startup and whenever the platform says something changed.

Like `preauth`, it talks to the local anasync API on the server itself
(`http://localhost:8051`, override with `AST_ANASYNC_URL`), **not** to the
platform API: no platform credential is used, and nothing under `~/.ast` is
read or written.

```bash
# Everything, in the fixed order below
ast refresh

# One group at a time
ast refresh --skills
ast refresh --rules --mcp-servers

# What would change? Writes nothing, exits 3 when there is drift
ast refresh --check
```

| Flag | What it does |
|---|---|
| `--skills` | re-sync platform skills into `/workspace/skills` |
| `--rules` | re-sync the compiled agent rules and reference docs |
| `--mcp-servers` | re-sync MCP server configuration for every editor |
| `--secrets` | re-sync secrets into `$AST_PATH/.secrets.env` |
| `--all` | all four groups — the default when no group flag is given |
| `--check` | report drift, write nothing (needs anasync-api 0.0.14+) |
| `--url <URL>` | base URL of the local anasync API (env `AST_ANASYNC_URL`) |
| `--timeout <SECS>` | seconds to wait for **one** group (default 120) |
| `--json` | one JSON document instead of the human summary |

**The group order is fixed**, whatever order the flags are given in: `secrets`
→ `mcp-servers` → `rules` → `skills`. MCP server configs resolve
`${secrets.NAME}` at generation time, so stale secrets would otherwise be baked
into `~/.claude.json`, `~/.codex/config.toml` and `~/.gemini/settings.json`;
skills goes last because it downloads and extracts zip packages and is by far
the slowest, so the three cheap groups have already printed before the wait
begins.

```
secrets: success
  OPENAI_API_KEY                 updated
  AWS_ACCESS_KEY_ID              unchanged
  summary: 1 unchanged, 1 updated, 0 added, 0 removed, 0 failed
  NOTE: $AST_PATH/.secrets.env is sourced at shell startup — open a NEW SHELL for these values to be visible. Existing shells and running agents keep the old environment.

mcp-servers: success
  github                         unchanged       ~/.claude.json
  summary: 1 unchanged, 0 updated, 0 added, 0 removed, 0 failed

rules: success
  CLAUDE.md                      unchanged
  summary: 1 unchanged, 0 updated, 0 added, 0 removed, 0 failed

skills: success
  sim-runner                     updated
  job-runner                     unchanged
  summary: 1 unchanged, 1 updated, 0 added, 0 removed, 0 failed

Refreshed 4 of 4 groups — 4 unchanged, 2 updated, 0 added, 0 removed, 0 failed.
```

`--check` computes the same comparison and writes nothing:

```
$ ast refresh --check
skills: success (check)
  sim-runner                     would-update
  job-runner                     unchanged
  summary: 1 unchanged, 1 updated, 0 added, 0 removed, 0 failed

Checked 4 groups — drift in 1 (skills). Nothing was written.
$ echo $?
3
```

**Secrets need a new shell.** `$AST_PATH/.secrets.env` is sourced at shell
startup, so a refreshed value is invisible in the shell that ran the command —
and to every agent already running. `ast refresh` says so whenever the secrets
group ran; open a new shell rather than re-running the refresh.

**Secrets print names and counts, nothing else.** For that group every string
that reaches the output is fixed text, a validated environment variable name, a
count, or a word from a closed vocabulary — never a string anasync sent. An
item `detail`, the group `message`, an HTTP error body, an unrecognised accept
status, the operation id and the log path are all replaced by fixed text
pointing at the anasync operation log, because none of those fields is
established to be value-free. That extends to the request URL — a failing poll
reports `…/operations/<operation id>/status` rather than the id anasync chose,
in the error envelope as well as on stdout. A secret that failed to sync is named, and the
reason is in the log (`/var/log/anasync/`). Every other group keeps its full
detail, including the operation id and the log path — which is why they are
`null` for `secrets` in the `--json` sample above.

**Exit codes**

| Situation | Code |
|---|---|
| every selected group succeeded (in check mode: no drift) | 0 |
| anasync unreachable, any group failed, or `--check` unsupported | 1 |
| check mode, drift found, nothing failed | 3 |

Drift is a report, not a failure: exit 3 prints no error envelope. Script it
with `ast refresh --check; [ $? -eq 3 ]`.

A check summary only says `no drift. Nothing was written.` when every group
completed and confirmed check mode. If a group failed, could not compute the
comparison, or ignored `--check`, the last line says so instead — `Checked 4
groups — 1 could not be checked (skills); drift unknown.` — and the exit code
is 1: an unchecked group is neither clean nor safe to describe as unwritten.

`--timeout` is **per group**, not per command, so the worst case is four times
the value. The default of 120 s is comfortably above the slowest group; a very
large skill set may want `ast refresh --skills --timeout 300`.

`--json` prints one document, rebuilt field by field from what this version
understands — never the response body:

```json
{
  "check": false,
  "exit_code": 0,
  "groups": {
    "secrets": {
      "ok": true, "supported": true, "drift": false, "truncated": false,
      "status": "success",
      "message": "2 secret name(s) reported, 0 failed — diagnostics withheld; see the anasync operation log",
      "operation_id": null, "log_file": null,
      "new_shell_required": true,
      "notice": "NOTE: $AST_PATH/.secrets.env is sourced at shell startup — …",
      "items": [{ "name": "OPENAI_API_KEY", "outcome": "updated", "detail": null }],
      "summary": { "unchanged": 1, "updated": 1, "added": 0, "removed": 0, "failed": 0 },
      "error": null
    }
  },
  "totals": { "unchanged": 1, "updated": 1, "added": 0, "removed": 0, "failed": 0 }
}
```

Group keys use the URL spelling, so the MCP group is hyphenated:
`ast refresh --json | jq '.groups["mcp-servers"].summary'`.

**anasync-api 0.0.14 or newer** is required for `--check` and for per-item
detail. An older server reports the aggregate message per group and says that
per-item detail needs a newer anasync; `--check` against one is refused *before
any request is sent*, because the older API silently ignores the `check`
parameter and would write. The CLI decides this from the `refresh.check` entry
in `capabilities` on `GET /info/version`, never from the version number:
anasync-api 0.0.12 and 0.0.13 shipped without check mode.

**This command only works from a shell on an Agent Studio server.** Anywhere
else it fails with `ANASYNC_UNREACHABLE` and prints the equivalent curl. By
hand, the same thing is:

```bash
curl -s -X POST http://localhost:8051/skills/refresh
curl -s -X POST 'http://localhost:8051/skills/refresh?check=true'
curl -s http://localhost:8051/operations/<operation_id>/status
```

A refresh that anasync is already running is not cancelled: `ast refresh`
starts its own operation and reports what that operation says.

## Rules

Rules are named markdown resources in Only you, a workspace or the library. Every rule that is on is delivered in full; no rule takes precedence over another. Platform and service rules stay separate.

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

`--content` and `--content-file` send literal markdown, preserving file bytes and allowing an explicitly empty body. Edits replace that named rule's content; read it first when extending it. Never JSON-encode the markdown. Library rule writes and workspace default changes require an organization admin. The old `get-*` / `edit-*` forms are gone; their replacements are listed under **Old command forms** above.


## Global Options

| Flag | Description | Default |
|------|-------------|---------|
| `--format <json\|table>` | Output format | `json` |
| `--env <ENV>` | Target environment | `prod` |
| `--api-key <KEY>` | API key | — |
| `--bearer-token <TOKEN>` | Bearer token | — |
| `-v, --verbose` | Enable verbose logging | off |

`preauth` and `refresh` are the exceptions to `--format`: both default to a
human summary and take their own `--json` flag (see [Pre-auth](#pre-auth) and
[Refresh](#refresh)).

A failed command normally exits 1 and prints one JSON object on stderr: `error` (ast's
own code), `message` and, when there is one, `hint`. When the platform
answered with GraphQL errors it adds `platform_code` (the first error's
`extensions.code`), `extensions` (that error's whole object, such as `reason`
and `activeJobs`), `errors` (every error as `{message, extensions}`, only when
there are two or more) and `data` (when the answer carried data beside its
errors). A refused publish or rollback (`PUBLISH_REFUSED`) adds `refusal_code`.
`completed_mutations` lists, in order, the GraphQL mutations that had already
succeeded when the command failed; it is left out when there are none.
`volumes files delete` sends one mutation per key and names the key each one deleted, as
`deleteVolumeData(key: "a.txt")`; an entry with no key is a delete whose answer could not be confirmed; on success it prints one document,
`{"deleteVolumeData": [], "deleted": ["a.txt", ...]}`.
`outcome` is always present: `not_run` means no mutation remains potentially executed: none was
sent, or every attempted mutation was refused with every error carrying `extensions.notRun: true`.
The `skills download-url` request counts as a mutation here, since it records an invocation.
Otherwise it is `unknown`; inspect current state before retrying. Commands classified `local_only`
always report `unknown`, since they may write through Git, Docker or other APIs.
Errors remain JSON even with `--format table`. Already-displayed setup failures retain text and
add `outcome` and any `completed_mutations`. Usage errors retain clap's text and exit status and
add `outcome: not_run` because parsing failed before command execution; a command line that
parses but cannot run as given (a rollback without `--yes` and without a terminal) is reported the same way.
`TOKEN_EXPIRED` means the platform answered `UNAUTHENTICATED`, or HTTP 401
without a GraphQL body. Under `--format json`, progress lines of publish and
rollback go to stderr, so stdout holds only the answer.

## Configuration

Config is stored at `~/.ast/config.yaml`:

```yaml
apikey: <your-api-key>
environment: <last-used-auth-url>
```

| Environment variable | Description | Default |
|---|---|---|
| `AST_ANASYNC_URL` | Base URL of the local anasync API used by `ast preauth` and `ast refresh` (server-only; the request never goes through an egress proxy) | `http://localhost:8051` |
| `AST_CLIENT` | A marker for the kind of client (the connector sets `mcp-connector`), sent on every GraphQL request as the `x-client` header. Blank, longer than 128 characters or not visible ASCII sends no header | unset (no header) |
| `AST_CLIENT_NAME` | The client a service runs `ast` for (the MCP gateway sets its connector's client), sent on every GraphQL request as the `x-client-name` header. A telemetry label, never used for permissions. Blank, longer than 128 characters or not visible ASCII sends no header | unset (no header) |

## License

MIT

## Connector commands

The connector chooses `ast_read`, `ast_write` or `ast_delete` from the manifest class.
Use `ast schema commands` for each option's full help, allowed values and defaults.

| Command | Class | Purpose |
|---|---|---|
| `volumes files create-folder --volume-id V --dir D` | change | Create an empty folder; a trailing slash is optional |
| `agents get [--agent-id A] [--name N]` | read | List runnable agents and their capabilities |
| `agents run --agent-id A --prompt P [--session-name S]` | change | Start a run; reuse the session name to answer a question |
| `agents run-status --run-id R [--cursor N] [--wait-seconds N]` | read | Read status, text, events and questions; wait 0–120 seconds, default 0 |
| `skills download-url --skill-id S [--workspace-id W]` | change | Get a package URL, recording one invocation; `skills files get` reads the files without counting a use |
| `skills check --path DIR` or `skills check --files JSON ...` | read | Validate package files; their contents are sent to the platform. `--path` sends every UTF-8 file under DIR except hidden files and folders (names starting with `.`) and symlinks; each JSON object has `path` and `content` |
| `skills unused [--organization-id O] [--days N]` | read | Enabled skills with no invocation in 1–365 days, default 30 |
| `skills usage (--skill-id S or --organization-id O) [--days N]` | read | Usage grouped by surface, workspace, day and user; 1–365 days, default 30 |
| `instance-types get [--instance-type T ...]` | read | all instance types with CPU, RAM, GPU, supported and preferred fields |
| `skills copy-to-volume --skill-id S --volume-id V [--workspace-id W]` | change | Copy the published package onto a volume |
| `workspaces repos get --workspace-id W` | read | List workspace repository records |

Agent commands accept `--organization-id`, defaulting to `AST_ORGANIZATION_ID` then the saved
organization. There are no idempotency-key options. GraphQL has no volume-share listing query;
keep the `shareId` returned by `volumes files share` to revoke it later.
