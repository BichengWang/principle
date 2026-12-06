# Workstation setup

This runbook records a portable subset of a working macOS setup: OMP 19.4.4, Claude Code 2.1.337, and Codex CLI 0.174.0 were observed. These are reference versions, not pins. Commands use a POSIX shell on macOS or Linux. On native Windows use each vendor’s install route or WSL; put tools and config in the environment where the agent actually runs. A headless machine can skip VS Code and desktop integrations.

## 1. Inspect before installing

```sh
for tool in git gh omp claude codex code node bun uv; do
  command -v "$tool" || printf 'missing: %s\n' "$tool"
done
```

Work from the repository root. Pick the hosts and optional tools the user requested. Check existing settings by key before editing; preserve unrelated values and leave conflicts in place unless the user wants to replace them. Keep a local backup of any config you edit. Use vendor sign-in, SSH, or the OS credential store on the target machine; never transfer a credential cache from the source machine. Stop for user sign-in or new permissions, not just a missing executable.

## 2. Install the tools

| Tool | macOS with [Homebrew](https://brew.sh/) | Other routes / first run |
| --- | --- | --- |
| Git and GitHub CLI | `brew install git gh` | [Git](https://git-scm.com/install), [GitHub CLI](https://cli.github.com/). Have the user run `gh auth login`. |
| OMP | `brew install can1357/tap/omp` | [Official installer and other options](https://github.com/can1357/oh-my-pi#install). Use `omp login` to pick a provider, then `omp models` to list models. |
| Claude Code | `brew install --cask claude-code` | [Official installer](https://code.claude.com/docs/en/setup). Start `claude` and let the user sign in. |
| Codex CLI | `brew install --cask codex` | [Official installer](https://learn.chatgpt.com/docs/codex/cli). Start `codex` and let the user sign in. |
| VS Code | `brew install --cask visual-studio-code` | [VS Code downloads](https://code.visualstudio.com/Download). On macOS, run **Shell Command: Install 'code' command in PATH** from the Command Palette if `code` is missing. |
| Optional runtimes | `brew install node uv`, `brew install oven-sh/bun/bun` | Install [Node.js](https://nodejs.org/en/download), [uv](https://docs.astral.sh/uv/getting-started/installation/), or [Bun](https://bun.sh/docs/installation) only when a selected skill or project needs them. |

Use one install method per tool. If the CLI is missing after install, reopen the terminal and check `PATH` before reinstalling. Review vendor installers before executing them. Don't use `sudo` to fix user-level config or PATH issues.

## 3. Configure Git and GitHub CLI

The local baseline uses short aliases for status, branches, commits, and logs. To adopt [the alias file](git-aliases.gitconfig), keep this repo in a stable location. Check for conflicting keys first; if any differ, merge only the aliases you want with `git config --global --edit` instead of including the whole file.

```sh
# Show alias names only; other aliases may contain private shell commands.
git config --global --includes --name-only --get-regexp '^alias\.'

# Include once, only if there are no conflicting aliases.
alias_file="$(pwd -P)/setup/git-aliases.gitconfig"
if ! git config --global --fixed-value --get-all include.path "$alias_file" >/dev/null; then
  git config --global --add include.path "$alias_file"
fi

git st --short
git lg -3
```

To detach it, use `git config --global --fixed-value --unset-all include.path "$alias_file"`. Set commit identity separately for each account or repository; don't copy another machine's identity, signing config, or hooks. The local `push.default=current` is optional; leave the existing policy alone unless the user wants `git push` to target the same-named remote branch. Skip force-push and amend-and-push shortcuts.

For GitHub PRs, the local shortcut is `gh co <number>`. If `co` is free, add it with `gh alias set co 'pr checkout'`; verify with `gh alias list`. Prefer `gh auth status --hostname github.com` to prove sign-in; don't read or print the stored token.

### Optional: sign recent commits with `git sign`

The [`git sign` alias from ai-decision-system](https://github.com/BichengWang/ai-decision-system/blob/2665be461958000e42f34aa8c4c0075cb2327b4c/README.md#git) is not part of the shared alias file. Set up [commit signing](https://docs.github.com/en/authentication/managing-commit-signature-verification/signing-commits) with your own key, then add the alias from the repository where you need it:

```sh
git config --local alias.sign '!f() { git rebase --exec "git commit --amend --no-edit -S" HEAD~"$1"; }; f'
```

`git sign 3` rewrites the last three commits with signatures. Always pass the count, and use it only on unpublished, linear history with a commit before the range. Review the result with `git log --show-signature -3`.

## 4. Configure agent hosts, plugins, and skills

A **skill** is a directory with `SKILL.md` and its supporting files. A **plugin** can install skills, hooks, or MCP servers. Choose a source per capability instead of installing the same skill from several sources. Read the source and review any executable scripts, hooks, and permissions before installing.

| Host | User config | Skill locations (default paths) |
| --- | --- | --- |
| OMP | `config.yml` in the directory printed by `omp config path` | `skills/` under that directory; it can also discover `~/.agents/skills/` and [compatible project skill roots](https://github.com/can1357/oh-my-pi/blob/main/docs/skills.md). |
| Claude Code | `~/.claude/settings.json` | `~/.claude/skills/` or `.claude/skills/` in a project. See [Claude skill discovery](https://code.claude.com/docs/en/skills). |
| Codex | `$CODEX_HOME/config.toml` (defaults to `~/.codex/config.toml`) | `~/.agents/skills/` or `.agents/skills/` in a project. See [Codex skill discovery](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills). |

### OMP

- Configure account-specific models after sign-in. `omp config get modelRoles --json` and `omp config get retry.fallbackChains --json` inspect the selected keys; rebuild choices for the destination instead of copying provider credentials or assuming the same models are available.
- Use `omp plugin list` to see installed extension packages. For a reviewed package, run `omp plugin install --dry-run <package>` before installing it. User-level TypeScript extensions in `extensions/` are executable. The source machine's Orca integration is specific to that app; don't migrate it by copying the directory.
- Use `/skill:<name>` or `skill://<name>` to confirm the expected skill is discoverable. Enable browser relay or desktop integration only if the user wants the agent to access that machine's signed-in browser.

### Claude Code

Use `/plugin` to review and install plugins in a signed-in session. The local baseline includes Superpowers for development workflows and Anthropic’s document skills; Slack is optional and needs the user's own workspace authorization. Equivalent terminal commands, for selected plugins not already installed:

```sh
claude plugin install superpowers@claude-plugins-official
claude plugin marketplace add anthropics/skills
claude plugin install document-skills@anthropic-agent-skills
claude plugin install slack@claude-plugins-official
```

The official marketplace is registered on first interactive start. Verify enabled plugins with `claude plugin list`, then open a fresh session. The settings file may contain permission exceptions and machine-local hooks; merge individual non-secret preferences via `/config` or the [settings reference](https://code.claude.com/docs/en/settings), not the entire file.

### Codex

The observed user settings include `model_reasoning_effort = "high"` and `approval_policy = "on-request"`. Use `/status` and `/permissions` to confirm the effective settings and keep sandboxing enabled. Choose a model available to the signed-in account.

Use `/plugins` or `codex plugin list` to check the actual catalog. The local setup includes `superpowers@openai-curated` (`codex plugin add superpowers@openai-curated` if offered by the catalog). Browser and document plugins depend on the host and account; use the catalog rather than copying their cache, generated MCP paths, or desktop permissions. Codex CLI and the Codex VS Code extension can share direct MCP configuration; [the extension does not run Codex plugins](https://learn.chatgpt.com/docs/plugins).

### Shared skill sources

| Capability | Source | Installation choice |
| --- | --- | --- |
| Engineering workflows | [Superpowers](https://github.com/obra/superpowers) | Prefer the supported Claude Code or Codex plugin above. For OMP, follow upstream's skill-install instructions or link selected skill directories. |
| Software engineering skills | [Addy Osmani's Agent Skills](https://github.com/addyosmani/agent-skills) | Select individual skills such as `using-agent-skills`. |
| Browser automation | [agent-browser](https://github.com/vercel-labs/agent-browser) | Install the upstream CLI/browser as needed and add its `agent-browser` skill. Use a separate browser context unless the user approves their signed-in session. |
| Ship and review workflows | [gstack](https://github.com/garrytan/gstack) | From a reviewed checkout, run `./setup --host claude` or `./setup --host codex` as needed; use `./setup --status` to verify. For OMP, consult [supported hosts](https://github.com/garrytan/gstack/blob/main/docs/hosts.md) before adding shared skills. |

For manual installs, keep a reviewed checkout at a stable path and link the **whole** `<skill-name>` directory into the host's skill root. On this setup, shared sources live under `~/.local/share/agent-skill-sources/`. Use `~/.agents/skills/` for OMP and Codex when discovered, and link selected skills into `~/.claude/skills/` for Claude Code if not already supplied by a plugin. Don't overwrite a directory or a symlink. If the agent sees duplicates, check each source and keep the intended one. Verify one chosen skill by name in a fresh session.

## 5. Connect MCP only where needed

Register each server once per host and choose the narrowest scope that works. Before adding it, verify the URL or executable against its official docs. A remote HTTP server receives the data you send to it; a stdio server runs a local command. Treat both as code or services you are granting access to. Use vendor OAuth or the host's supported secret reference. Don't put secret values on command lines or in tracked config. Leave account-specific Slack and Google connectors disconnected until the user authorizes the correct workspace. Don't add a second MCP server for an integration already supplied by a plugin or account connector.

[Altair’s public setup page](https://altairworld.com/mcp) documents `/mcp/free`, a read-only, no-auth endpoint that excludes its paid signals tool. It is a safe example for connection verification:

| Host | Add if missing | Verify |
| --- | --- | --- |
| OMP | Merge the `altair` entry from [`omp-mcp.example.json`](omp-mcp.example.json) into `mcp.json` in the active agent directory, or use `/mcp add`. | `/mcp list` in a new session |
| Claude Code | `claude mcp add --transport http --scope user altair https://altairworld.com/mcp/free` | `claude mcp list` or `/mcp` |
| Codex | `codex mcp add altair --url https://altairworld.com/mcp/free` | `codex mcp list` or `/mcp` |

If enabled, invoke only `list_pages` as the first check; it should return public pages. The source machine also has a SkillsMP connection in OMP. Restore it only if needed and after obtaining its auth instructions from the provider; this repo does not export its headers or credentials. See the [OMP](https://github.com/can1357/oh-my-pi/blob/main/docs/mcp-config.md), [Claude Code](https://code.claude.com/docs/en/mcp), and [Codex](https://learn.chatgpt.com/codex/extend/mcp) references when the target needs a different transport, login, or project scope.

## 6. Set up VS Code

Review [the core extension list](vscode-extensions.txt). It includes Claude Code, Codex, GitHub Actions, and Markdown/YAML/TOML tooling. Run the following if the user wants that full set in the active VS Code profile; otherwise install individual IDs using `code --install-extension <publisher.extension>`.

```sh
xargs -n 1 code --install-extension < setup/vscode-extensions.txt
code --list-extensions --show-versions
```

Add language tools only where the work needs them. Observed examples: `ms-python.python`, `ms-python.vscode-pylance`, and `charliermarsh.ruff` for Python; `ms-toolsai.jupyter` for notebooks; `golang.go` for Go; `rust-lang.rust-analyzer` for Rust; `ms-azuretools.vscode-containers` for containers. Sign in from the relevant extension and confirm its panel works in a trusted repo. If using [VS Code Settings Sync](https://code.visualstudio.com/docs/configure/settings-sync), inspect the synced list before installing more. Cursor had overlapping extensions on the source machine; use its own catalog and verify separately instead of copying VS Code extensions or settings into Cursor.

## 7. Verify and hand off

- For every requested CLI, record the `--version` output and verify that it launches from the user's normal shell.
- In each requested agent, open a fresh session in a trusted repo. Confirm the intended account and model, then run a small read-only prompt against the repo. Check one installed skill and, if requested, one read-only MCP tool. A registered connector isn't necessarily connected or authorized.
- Verify Git aliases with `git st --short` and, on a repo with commits, `git lg -3`. Check that `gh auth status` succeeds under the intended account.
- For VS Code, compare `code --list-extensions` against the selected IDs. Open each requested agent extension and confirm it is usable.
- Report **verified**, **skipped**, and **waiting for sign-in/approval** separately. Don't claim a clean-machine install was verified just because local settings parsed. To update this repo from another machine, revise only the non-secret sources and defaults that changed; never commit raw dotfiles, private paths, hook scripts, account metadata, or session state.
