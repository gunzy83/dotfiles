# Work harness runbook

This runbook moves the operator's work Mac from OpenCode v1 to OpenCode v2 and OpenChamber, with the private repo `agents-work` at `$HOME/agents/work`. A work-side OpenCode agent runs the steps with the operator present. The work machine reaches the home repos only through the dotfiles checkout, `$HOME/agents/shared` and the cache clone of `agents-local`.

Decision record: `docs/adr/0002-agent-harness-via-chezmoi-externals.md`.

chezmoi ignores `docs/`, so this file stays in the dotfiles checkout and is not deployed to `$HOME`. Read it from `$(chezmoi source-path)/docs/runbooks/work-harness.md`.

## Purpose and prerequisites

The runbook ends with a working v2 harness, an OpenChamber schedule that reports drift, and a documented path back to v1.

Prerequisites:

- macOS 13 or newer with Homebrew.
- The operator present for every apply.
- 1Password unlocked, with the CLI integration and the `github-work` key.
- The dotfiles checkout at `$(chezmoi source-path)` on the branch that carries this file.
- Network access to GitHub and the package registries.
- Node.js, with `node` on `PATH`.
- ripgrep and jq, with `rg` and `jq` on `PATH`, from `brew install ripgrep jq`.
- The v1 `$HOME/.config/opencode` directory in place.
- A GitHub EMU account that can create a private repository. The account name comes from `op://Private/gitconfig-work/agents-work-account`.

## Phase overview

Phase 1 applies the dotfiles while the ignore list holds back `.config/opencode`, `.config/cortexkit` and `agents/AGENTS.md`. The externals deploy, v1 keeps working, and the operator backs up v1. The work agent then scaffolds `agents-work`, installs v2, configures Bedrock and proves the plain v2 CLI. The operator flips the two config symlinks by hand.

Phase 2 is a dotfiles commit made at home that removes the Phase 1 holds. The work machine pulls it and applies it. OpenChamber and the weekly alignment task come last.

## 1. Pre-flight

### 1.1 Unlock 1Password

Run:

```sh
op whoami
```

Check: the command prints the 1Password account.

If it fails: unlock the 1Password app, enable the CLI integration in its settings, then run `eval "$(op signin)"` and repeat.

### 1.2 Prove the EMU SSH identity

Read the alias from 1Password and test it:

```sh
ALIAS="$(op read 'op://Private/gitconfig-work/github-host-override')"
ssh -T "$ALIAS"
```

Check: the output starts with `Hi <emu-user>! You've successfully authenticated`. The `<emu-user>` value is the EMU account name from 1Password, not from a file.

If it fails: run `test -S "$HOME/Library/Group Containers/2BUA8C4S2C.com.1password/t/agent.sock"` and `ssh -G "$ALIAS" | rg '^hostname github.com$'`. If the host block is missing, section 2 deploys it. If the key is missing, add the `github-work` key to the 1Password item that holds it, then repeat.

### 1.3 Pull the dotfiles

Run:

```sh
git -C "$(chezmoi source-path)" pull --ff-only
git -C "$(chezmoi source-path)" branch --show-current
test -f "$(chezmoi source-path)/docs/runbooks/work-harness.md"
```

Check: the pull is up to date or fast-forwards. The branch is the one the operator names, the branch that carries this file. The file exists.

If it fails: run `git -C "$(chezmoi source-path)" fetch --prune`, switch to the branch the operator names with `git -C "$(chezmoi source-path)" switch <branch>`, and repeat. Do not continue on another branch.

### 1.4 Confirm the Phase 1 holds

Run:

```sh
chezmoi ignored | rg '^(\.config/opencode|\.config/cortexkit|agents/AGENTS\.md)$'
```

Check: three lines, one for each held path.

If it fails: the checkout is on the wrong branch or an old commit. Return to section 1.3 and stop until the three lines appear.

## 2. Phase 1 apply

### 2.1 Create the `agents-work` repository

Run:

```sh
ACCOUNT="$(op read 'op://Private/gitconfig-work/agents-work-account')"
git ls-remote "git@${ALIAS}:${ACCOUNT}/agents-work.git"
```

Check: the command exits 0. An empty repository prints no refs, which is correct.

If it fails with `Repository not found`: sign in to GitHub in a browser as the EMU account. Create a private repository named `agents-work`. Add no README, licence or `.gitignore`. Repeat the command.

### 2.2 Apply the dotfiles

Run from the home directory:

```sh
cd "$HOME"
chezmoi apply
```

The apply renders `dot_gitconfig.tmpl` and the gitconfig script. Expect 1Password prompts and a wait of about 60 seconds. It can also run `brew bundle`.

Check: `ls "$HOME/agents"` shows `shared` and `work` only. `git -C "$HOME/agents/work" remote get-url origin` shows `git@github.com:<account>/agents-work.git`. `git -C "$HOME/agents/work" config user.email` shows the EMU address. `test ! -L "$HOME/.config/opencode"` exits 0. `chezmoi diff` prints nothing.

v1 still answers one prompt: `opencode run "Reply with the single word ready."`.

If it fails: when `agents/work` is missing or empty, the first clone skipped the gitconfig include. Clone by hand and re-apply:

```sh
git clone "git@${ALIAS}:${ACCOUNT}/agents-work.git" "$HOME/agents/work"
git -C "$HOME/agents/work" remote set-url origin "git@github.com:${ACCOUNT}/agents-work.git"
chezmoi apply
```

chezmoi adopts the existing checkout. Then repeat the check. If 1Password times out, unlock it and re-apply. If `brew bundle` fails, install the named package and re-apply. Do not continue until `chezmoi diff` is clean.

## 3. Create the v1 backup

### 3.1 Copy the v1 config and binary

Run:

```sh
BACKUP="$HOME/opencode-v1-backup-$(date +%Y%m%d)"
mkdir -p "$BACKUP"
cp -a "$HOME/.config/opencode" "$BACKUP/opencode"
cp "$(command -v opencode)" "$BACKUP/opencode-v1"
```

Check: `diff -r "$HOME/.config/opencode" "$BACKUP/opencode"` prints nothing. `"$BACKUP/opencode-v1" --version` prints the v1 version. `realpath "$BACKUP"` starts with `$HOME` and not with `$HOME/agents`.

If it fails: check free space with `df -h "$HOME"` and check that `$HOME/.config/opencode` is a real directory. Do not continue without a verified backup.

The backup holds secrets, for example `service.json`. Never copy it into a repo, and never commit it. Keep the path for rollback.

Later sections reuse `$BACKUP`. Set it again in a new shell:

```sh
BACKUP="$HOME/opencode-v1-backup-$(date +%Y%m%d)"
```

## 4. Create the cache clone at the pin

### 4.1 Clone at the pinned commit

Run:

```sh
mkdir -p "$HOME/.cache/agents-align"
git clone git@github.com:gunzy83/agents-local.git "$HOME/.cache/agents-align/local"
git -C "$HOME/.cache/agents-align/local" checkout --detach d834a27
```

`d834a27` is the pinned `agents-local` commit for this runbook.

Check: `git -C "$HOME/.cache/agents-align/local" rev-parse --short HEAD` prints `d834a27`. `git -C "$HOME/.cache/agents-align/local" status -sb` is clean.

If it fails: run `ssh -T git@github.com`. It must print `Hi gunzy83!`. If it does not, check the 1Password agent and the default `github.com` host block. If the clone exists but the pin is missing, run `git -C "$HOME/.cache/agents-align/local" fetch origin` and repeat the checkout. If the directory exists from an earlier run, fetch and select the pin again. Do not reuse the home clone.

The pin is the scaffold reference. The weekly task fetches this clone and reads its `origin/main`, so later commits do not change the scaffold.

## 5. Scaffold `agents-work`

### 5.1 Create the directories and copy the real files

Run:

```sh
CACHE="$HOME/.cache/agents-align/local"
WORK="$HOME/agents/work/config/opencode"
mkdir -p "$WORK"/{agents,commands,skills,plugins} "$HOME/agents/work/config/cortexkit"
cp -R "$CACHE/config/opencode/skills/plan-file" "$WORK/skills/plan-file"
for f in agents/architect.md agents/assistant.md commands/handoff.md commands/pickup.md commands/signoff.md opencode.jsonc cli.json tui-preferences.jsonc; do
  cp "$CACHE/config/opencode/$f" "$WORK/$f"
done
cp "$CACHE/.gitignore" "$HOME/agents/work/.gitignore"
```

Set `CACHE` and `WORK` again in a new shell.

Check: `test -f "$WORK/opencode.jsonc"` exits 0 and `test -d "$WORK/skills/plan-file"` exits 0.

If it fails: check that the cache clone is at the pin and that `$HOME/agents/work` exists. Repeat the copy.

The pinned tree has no `package.json` or `bun.lock` in `config/opencode`. They are local build files for plugin types. Do not copy them. The work scaffold has no local TypeScript plugin.

### 5.2 Add the links into `shared`

Run:

```sh
for name in coder-local coder-pro explorer-local explorer-pro researcher-local researcher-pro reviewer-local reviewer-pro; do
  ln -s "../../../../shared/agents/$name.md" "$WORK/agents/$name.md"
done
for name in agents-md budget plain sensitivity; do
  ln -s "../../../../shared/commands/$name.md" "$WORK/commands/$name.md"
done
for name in adr agents-md bdd gherkin grilling issue-spec nono-sandbox opencode-agents ste80-humanizer style-review writing-for-agents; do
  ln -s "../../../../shared/skills/$name" "$WORK/skills/$name"
done
ln -s ../../../shared/bin "$WORK/bin"
ln -s ../../../shared/instructions "$WORK/instructions"
```

Check: `find "$HOME/agents/work/config/opencode" -type l ! -exec test -e {} \; -print` prints nothing. `readlink "$WORK/bin"` prints `../../../shared/bin`.

If it fails: a printed path is a dangling link. Check that `$HOME/agents/shared` holds the named file or directory, then recreate that one link.

`skills/plan-file` is a real directory in `local`, not a link into `shared`. Work copies it because the work tracker is plan files only. Keep `skills/nono-sandbox` linked so the skill list matches `local`. Section 5.1 omits the sandbox plugin and its marker.

### 5.3 Edit the work `opencode.jsonc`

The `plugins` list and the `graft` MCP entry come from the cache copy at the pin. The wrapper is `shared/bin/graft-mcp-quiet.mjs`, reached through the `bin` link. Open `$WORK/opencode.jsonc` and apply this drop list:

- Remove the MCP servers `browse`, `linear` and `capacities`, and the comment blocks that describe them. Keep `graft`.
- Set the graft command to `node {env:HOME}/agents/work/config/opencode/bin/graft-mcp-quiet.mjs`. Keep `DO_NOT_TRACK=1` and `GRAFT_NO_STATUSLINE=1`.
- Remove the providers `omlx-local`, `omlx-remote`, `llamacpp-remote` and `strata`, plus every other non-Bedrock provider.
- Remove the `websearch` block unless the work machine has that provider's credentials.
- Remove any GitHub App block in the copy.
- Do not copy `plugins/nono-sandbox.ts` or `.nono-opencode-pack-marker`. If the work machine has `nono`, copy the two files from the cache. Point the plugin link at the work nono install.
- Keep `permissions`, `default_agent`, `instructions`, `compaction` and `plugins` equal to the cache copy. The weekly check compares these keys. The Linear and browse permission rules stay inert because the work config has no such servers. If the operator wants them removed, change `local` first, or the weekly check reports `opencode.jsonc: permissions differs`. `opencode.jsonc#permissions` is not the right tool here: it will hide all future permission drift, and the rules are inert without their servers. The `change local first` rule stays.
- Keep `theme` and `server`.
- Set `agents.title.model` and add `agents.<name>.model` for each of the eight shared subagents. Use Bedrock model IDs from the v1 backup. The `agents` key is outside the weekly comparison, so these overrides do not drift.

Check: `rg -n 'omlx|llamacpp|strata|linear|capacities|browse' "$WORK/opencode.jsonc"` prints only the `browse_*` and `linear_*` permission rules. It also prints the comments that mention browse and Linear, for example `// browse drives the user's real browser`. Any provider name, URL, `capacities` entry or `omlx`/`llamacpp`/`strata` match is a failure. Section 8 proves the file loads.

If it fails: restore the file from the cache with `cp "$CACHE/config/opencode/opencode.jsonc" "$WORK/opencode.jsonc"` and repeat. Do not guess at keys.

Model IDs come from the v1 backup. Never record them in this runbook, dotfiles or `shared`. If an ID contains an account number or a full ARN, choose a public Bedrock model ID instead. Keep the account-specific value out of the committed file.

### 5.4 Map the tiers and remove Linear wording

The eight shared subagents are symlinks and carry no model; each environment sets their models in its own `opencode.jsonc`. The `agents.<name>.model` entries from section 5.3 map the `-local` and `-pro` tiers onto Bedrock models. Keep the tier names. The `-local` agents point at a cheaper Bedrock model. The `-pro` agents point at a stronger one. The operator picks the two IDs from the v1 backup.

Edit the two real agent files:

- `$WORK/agents/architect.md`: replace the `model:` value with a Bedrock model ID. Remove the Linear and Capacities workflow text. The tracker is `.plans/` files in `agents-work`.
- `$WORK/agents/assistant.md`: replace the `model:` value with a Bedrock model ID. Replace the Linear queue and tracker steps with `.plans/` files. Remove the Linear permission actions.

`commands/pickup.md` and `commands/signoff.md` hold no procedure of their own, so leave them unchanged. `commands/handoff.md` is host-neutral and needs no change.

Check: `rg -n -i 'linear|capacities' "$WORK/agents" "$WORK/commands"` prints nothing.

If it fails: edit the remaining line in the work copy. Do not edit the symlinked files in `shared`.

### 5.5 Write the cortexkit config

Create `$HOME/agents/work/config/cortexkit/aft.jsonc` with these keys:

- `$schema`, from the AFT schema URL.
- `disabled_tools`, with `aft_delete` and `aft_move` disabled.
- `indexes.trigram`, `indexes.semantic`, `indexes.callgraph`, all true. Set `indexes.semantic` to false if the work machine must not download the ONNX runtime and model.
- `bash.compress`, `bash.rewrite`, `bash.background`, all true.
- `github.read` and `github.write`, the two set to false. Work uses the EMU account through git, not the AFT GitHub integration.

Create `$HOME/agents/work/config/cortexkit/magic-context.jsonc` with these keys:

- `$schema`, from the Magic Context schema URL.
- `historian.opencode.model`, a Bedrock model ID.
- `dreamer.opencode.model`, a Bedrock model ID.

The two Magic Context models must be Bedrock models. The work store starts empty. Do not copy the home database or home config values.

If the operator decides not to run Magic Context at work, remove `@cortexkit/opencode-magic-context@latest` from `plugins`. Add `opencode.jsonc#plugins:@cortexkit/opencode-magic-context # <reason>` to `$HOME/agents/work/.agents-align-ignore`. Replace `<reason>` with one short phrase. Section 5.6 gives the entry forms.

Check: `rg -n 'model' "$HOME/agents/work/config/cortexkit/magic-context.jsonc"` shows only Bedrock model IDs. `rg -n 'baseURL|apiKey|opencode-go' "$HOME/agents/work/config/cortexkit"` prints nothing.

If it fails: replace the personal value with a Bedrock model ID. If that is not possible, remove the field and set it with the operator.

### 5.6 Record the intended differences

Create `$HOME/agents/work/.agents-align-ignore` with one entry per line. An entry is one of these forms:

- A config-relative path, for example `agents/assistant.md`. The script skips that file's content check.
- `opencode.jsonc#<key>`. The script skips one allowlisted key: `default_agent`, `instructions`, `permissions`, `compaction` or `plugins`. An unknown key stops the script with exit 2. The whole-key form `opencode.jsonc#plugins` also exists, but prefer `plugins:<name>`: it hides every plugin difference.
- `opencode.jsonc#plugins:<name>`. The script declares that a plugin can be on one side only. It compares plugins as a set by package name, so versions, options and order do not count. Use the package name without its version, for example `@cortexkit/opencode-magic-context`.

End every entry with ` # <reason>`, a short phrase. The file accepts whole-line `#` comments. Never skip a whole key when a narrower declaration fits. A whole-key skip hides all future drift in that key.

If a declared plugin is present on the two sides, the script reports stale drift. Remove the declaration when the operator re-enables the plugin. The script also reports `skipped key <key> absent on both sides` when a skipped key is absent in the two configs.

```text
# Bodies that intentionally differ from local.
agents/architect.md # work copy removes the Linear workflow
agents/assistant.md # work copy uses plan files instead of Linear
# Add the next line only if section 5.5 dropped Magic Context.
opencode.jsonc#plugins:@cortexkit/opencode-magic-context # no Bedrock model for the historian
# Add the next line only if the work OpenChamber plugin path differs from local's.
opencode.jsonc#plugins:/Users/rossco/.config/openchamber/plugins/openchamber # local plugin path; work loads its own
```

Local loads the OpenChamber plugin by absolute path, and the script compares path plugins by the full string. If the work `plugins` entry for OpenChamber uses a different path, declare local's path as above and the work path as a second `plugins:` entry.

Add another entry only when another work file or key intentionally differs.

Check: `rg -n -v '^(#|$)| # ' "$HOME/agents/work/.agents-align-ignore"` prints nothing. `cat` shows the entries.

If it fails: create the file at the work repo root, not inside `config/opencode`.

### 5.7 Commit, check links and run the alignment

Run:

```sh
git -C "$HOME/agents/work" add -A
git -C "$HOME/agents/work" commit -m "feat: scaffold the work harness"
git -C "$HOME/agents/work" status -sb
node "$HOME/agents/shared/bin/agents-align.mjs" --local "$HOME/.cache/agents-align/local" --work "$HOME/agents/work" --ref d834a27
```

The first run compares against `d834a27`, the pin the scaffold was built from. Weekly runs use the default fetched ref.

Check: the commit succeeds. `git status -sb` is clean. The alignment prints `agents-align: clean` and exits 0.

If it fails: each `DRIFT <path>: <reason>` line names the fix. Correct the work copy, or add an intentional `.md` body difference to `.agents-align-ignore`. Do not continue with unaccepted drift.

Then build the graft graph per repo:

```sh
cd "$HOME/agents/work" && DO_NOT_TRACK=1 graft build .
cd "$HOME/agents/shared" && DO_NOT_TRACK=1 graft build .
```

Check: the two builds exit 0 and create `graft/` in each repo. `git -C "$HOME/agents/work" status -sb` shows `graft/` as untracked. Expect this.

If it fails: check `command -v graft` and `graft --version` (0.21.1 or newer). Install or upgrade graft, then repeat. Never run `graft init`. Never run `graft build --deep`.

## 6. Install OpenCode v2

### 6.1 Check the package conflict

Run:

```sh
brew list --versions opencode opencode-v2
brew info anomalyco/tap/opencode | head -3
brew info opencode-v2 | rg 'Conflicts with'
```

Check: `brew info anomalyco/tap/opencode` reports the v1 formula. `brew info opencode-v2 | rg 'Conflicts with'` names `opencode`, because the two formulas install an `opencode` binary. `brew list --versions opencode` prints a v1 version if Homebrew installed it.

If it fails: run `brew update` when `brew info` cannot find the formula. Run `brew tap anomalyco/tap` if the tap is missing. If `brew list --versions` does not list `opencode`, skip section 6.2.

### 6.2 Remove the v1 formula

If `brew list --versions opencode` prints a version, run the fully qualified uninstall:

```sh
brew uninstall anomalyco/tap/opencode
```

If v1 came from another installer, run `which -a opencode` and move the v1 binary into `$BACKUP`.

Check: `command -v opencode` prints nothing, or prints a path outside the Homebrew prefix.

If it fails: if Homebrew reports multiple formulae named `opencode`, repeat with the fully qualified name from `brew info`. If the v1 binary is still on `PATH`, rename it or remove its directory from `PATH`. The v1 binary is in `$BACKUP/opencode-v1`, so rollback does not depend on the formula.

### 6.3 Install v2

Run:

```sh
brew install anomalyco/tap/opencode-v2
opencode --version
```

Check: the version is 2.4.3 or newer. `command -v opencode` prints `/opt/homebrew/bin/opencode`.

If it fails: `brew update`, then repeat. If Homebrew still reports the conflict, `brew uninstall anomalyco/tap/opencode` again and repeat. To roll back, run `brew uninstall anomalyco/tap/opencode-v2`. Restore `$BACKUP/opencode-v1` to a directory on `PATH`. Remove the two config links, and move `$BACKUP/opencode-live` and `$BACKUP/cortexkit-live` back into `$HOME/.config`.

## 7. Configure the Bedrock provider and auth

### 7.1 Read the v1 provider values

Run:

```sh
rg -n 'bedrock|provider|model|region|profile' "$BACKUP/opencode/opencode.jsonc"
```

Check: the output names the v1 provider, its model IDs and its auth method. Keep these values out of this runbook, dotfiles and `shared`.

If it fails: read the backup with `sed -n '1,200p' "$BACKUP/opencode/opencode.jsonc"` and find the provider block by hand.

### 7.2 Authenticate v2

Run:

```sh
opencode auth login
opencode auth list
```

Check: the list shows the Bedrock or AWS integration.

If it fails: if v2 offers no Bedrock integration, export the AWS profile and region from 1Password. Add the exports to the shell profile. Then add a provider block to `$WORK/opencode.jsonc` using the v2 `providers` shape. Use the v1 backup for the values and the home `local` config for the shape.

### 7.3 Check the model list

Run:

```sh
XDG_CONFIG_HOME="$HOME/agents/work/config" \
OPENCODE_CONFIG_DIR="$HOME/agents/work/config/opencode" \
opencode models | rg -i bedrock
```

Check: the list shows one or more Bedrock models.

If it fails: check `opencode auth list`, the AWS profile, the region and the provider entry. Repeat `opencode auth login`. If `opencode models` already lists Bedrock after login, do not add a provider block.

Never put company names, account names, account IDs, endpoints, region-specific endpoints or account-specific model ARNs in the committed file. If an ID contains an account number, choose a public model ID instead.

## 8. Run the plain v2 CLI smoke test

Set the two variables. `OPENCODE_CONFIG_DIR` is additive in v2, so v2 still reads the v1 `~/.config/opencode`. `XDG_CONFIG_HOME` hides that layer and points cortexkit at `$HOME/agents/work/config/cortexkit` before the Phase 2 symlink exists.

Before the flip, the allowlisted `instructions` path `{env:HOME}/.config/opencode/instructions/writing.md` resolves inside the still-live v1 directory. Check the file before the test. If it is missing, link or copy it for the test only, and remove the link or copy after. Section 9.3 is the real check.

Run from `$HOME/agents`:

```sh
cd "$HOME/agents"
XDG_CONFIG_HOME="$HOME/agents/work/config" \
OPENCODE_CONFIG_DIR="$HOME/agents/work/config/opencode" \
opencode run --agent assistant "Reply with the single word ready."
```

Check: the command prints `ready` and the response names a Bedrock model. `test -f "$HOME/.config/opencode/instructions/writing.md"` exits 0.

Then check the plugin wiring:

```sh
XDG_CONFIG_HOME="$HOME/agents/work/config" \
OPENCODE_CONFIG_DIR="$HOME/agents/work/config/opencode" \
opencode mcp list
XDG_CONFIG_HOME="$HOME/agents/work/config" \
OPENCODE_CONFIG_DIR="$HOME/agents/work/config/opencode" \
opencode plugin list
```

Check: the list shows `graft` with a connected status. It also shows Magic Context and AFT. Start one TUI session with the same two variables. Open the tool list and confirm the AFT tools, the graft tools and the Magic Context tools. The Magic Context store is empty on the first run.

If it fails: `opencode debug config` must list `$HOME/agents/work/config/opencode/opencode.jsonc`. If the run reports a missing instructions file, create a temporary link.

Point `$HOME/.config/opencode/instructions` at `$HOME/agents/work/config/opencode/instructions`. Or copy `writing.md` into the v1 directory. Remove it after the test. Section 9.3 checks the flipped path.

If graft fails, run `graft --version` and repeat the graft build in section 5.7. If Magic Context reports a missing model, set the two model keys to Bedrock models and repeat.

Then check that one `-local` and one `-pro` subagent resolve to their Bedrock override. Start a private server with the smoke-test variables, query its agent list, and stop it:

```sh
XDG_CONFIG_HOME="$HOME/agents/work/config" \
OPENCODE_CONFIG_DIR="$HOME/agents/work/config/opencode" \
opencode serve --port 4199 > "$HOME/.cache/agents-align/opencode-smoke.log" 2>&1 &
SERVE_PID=$!
for i in 1 2 3 4 5 6 7 8 9 10; do
  curl -sf http://127.0.0.1:4199/ >/dev/null && break
  sleep 1
done
opencode debug agents --server http://127.0.0.1:4199 | jq -r '.[] | select(.id=="coder-local" or .id=="coder-pro") | [.id, .model.providerID, .model.id] | @tsv'
kill "$SERVE_PID" 2>/dev/null
for pid in $(lsof -ti :4199); do case "$(ps -p "$pid" -o comm=)" in *opencode) kill "$pid" ;; esac; done
```

The server inherits the two variables, so it loads the work config. `debug agents --server` queries that server instead of the background service.

Check: two lines appear, `coder-local` and `coder-pro`, each with the Bedrock provider and a Bedrock model ID. `lsof -i :4199` prints nothing.

If it fails: read `$HOME/.cache/agents-align/opencode-smoke.log`. If it does not show `server listening`, the port is busy or the config did not load. Change `4199` everywhere it appears and repeat.

If a line shows an `omlx` or `opencode-go` model, `~/agents/shared` predates the model-neutral subagents: run `git -C ~/agents/shared pull` and repeat. If a subagent shows no model, its `agents.<name>.model` entry is missing or misspelled in `$WORK/opencode.jsonc`. Add it from section 5.3 and repeat. If the server process remains, `lsof -ti :4199` names it. Kill that PID.

Do not start OpenChamber yet.

## 9. Flip `~/.config/opencode` and `~/.config/cortexkit`

The flip is manual. chezmoi must never replace the v1 directory.

### 9.1 Move the live directories

Run:

```sh
test ! -L "$HOME/.config/opencode"
mv "$HOME/.config/opencode" "$BACKUP/opencode-live"
if [ -e "$HOME/.config/cortexkit" ] || [ -L "$HOME/.config/cortexkit" ]; then
  mv "$HOME/.config/cortexkit" "$BACKUP/cortexkit-live"
fi
```

Check: `test ! -e "$HOME/.config/opencode"` exits 0.

If it fails: `$HOME/.config/opencode` is already a link. Remove the link and repeat, or read it with `ls -l` before you act. If `$BACKUP/opencode-live` exists from an earlier try, remove it before the move.

### 9.2 Create the two links

Run:

```sh
ln -s ../agents/work/config/opencode "$HOME/.config/opencode"
ln -s ../agents/work/config/cortexkit "$HOME/.config/cortexkit"
```

Check: `readlink "$HOME/.config/opencode"` prints exactly `../agents/work/config/opencode`. `readlink "$HOME/.config/cortexkit"` prints exactly `../agents/work/config/cortexkit`.

If it fails: a target already exists. Move it into `$BACKUP` and repeat. Never create a link inside an existing directory.

### 9.3 Prove the flipped config

Run:

```sh
cd "$HOME/agents"
opencode run --agent assistant "Reply with the single word ready."
opencode mcp list
```

Check: the prompt answers through Bedrock. The MCP list shows `graft` with a connected status. `opencode plugin list` shows Magic Context and AFT.

If it fails: `ls -l "$HOME/.config/opencode"` must show the link target. If the target is wrong, remove the link and repeat section 9.2 with the exact target. If a real directory reappeared, move it into `$BACKUP` and repeat.

## 10. Phase 2: pull and apply the dotfiles

### 10.1 Ask home for the Phase 2 commit

Tell the home operator that the work machine has the new links. Home commits the removal of the three Phase 1 holds from `.chezmoiignore`: `.config/opencode`, `.config/cortexkit` and `agents/AGENTS.md`.

Check: home reports the commit hash.

If it fails: do not edit `.chezmoiignore` on the work machine. Wait for the home commit.

### 10.2 Pull and apply

Run:

```sh
git -C "$(chezmoi source-path)" pull --ff-only
cd "$HOME"
chezmoi apply
```

Check: `chezmoi diff` prints nothing. `chezmoi ignored` no longer lists `.config/opencode` or `.config/cortexkit`. `readlink "$HOME/.config/opencode"` still prints `../agents/work/config/opencode`. `test -f "$HOME/agents/AGENTS.md"` exits 0 and `test ! -L "$HOME/agents/AGENTS.md"` exits 0. `ls "$HOME/agents"` shows `shared` and `work` only.

If it fails: the apply prompts 1Password and can run `brew bundle`. Solve those prompts and repeat. If `chezmoi diff` shows a link target mismatch, compare `readlink` with `private_dot_config/symlink_opencode.tmpl`, fix the link by hand, and re-apply. If the pull conflicts, stop and report to home.

A rollback after Phase 2 also needs a home-side dotfiles commit that re-adds the three Phase 1 ignore entries.

## 11. Install OpenChamber

Run:

```sh
brew install --cask openchamber
open -a OpenChamber
```

Check: the app starts. Its OpenCode server uses `$HOME/.config/opencode`, which is the work config. A new session lists the work agents, skills and commands.

If it fails: the cask requires macOS 13 or newer. Run `brew update`, then repeat. If Gatekeeper blocks the app, open it from Finder. If OpenChamber connects to an old v1 server, quit it, confirm `opencode --version` is v2, and start it again.

## 12. Schedule the weekly alignment task

### 12.1 Prepare the log directory

Run:

```sh
mkdir -p "$HOME/.cache/agents-align"
```

Check: `test -d "$HOME/.cache/agents-align"` exits 0.

If it fails: check the permissions on `$HOME/.cache`.

### 12.2 Create the weekly task

In OpenChamber, open Scheduled Tasks from the session sidebar. Add one task named `Harness alignment`. Set it to run weekly on one weekday. Pick a time when the Mac is awake. Set the agent to `assistant` and the model to a Bedrock model. Enable the task.

The weekly session only writes the proposal. It never edits the ignore file and never re-runs the command to get a clean result. Only the operator or an attended session applies an accepted ignore entry. Section 5.6 is the attended-time instruction.

Use this prompt. Replace `<YYYY-MM-DD>` with the run date and `<ISO date>` with an ISO 8601 timestamp when you write a file.

```text
Run this command and use its exit code:

node ~/agents/shared/bin/agents-align.mjs --local ~/.cache/agents-align/local --work ~/agents/work

Exit 0: end this session now. Do not write any file.
Exit 1: write one proposal to ~/agents/work/.plans/align-<YYYY-MM-DD>.md in the format below. Do not edit ~/agents/work/.agents-align-ignore. Do not re-run the command. Do not commit. Do not push.
Any other exit code: append one line to ~/.cache/agents-align/failures.log in this form and stop:
<ISO date> agents-align failed: <first stderr line>

Proposal format:

# Alignment drift <YYYY-MM-DD>

Ref: none

## Findings

- <each DRIFT line>

## Proposed changes

- <each DRIFT line>: a work change, or an ignore entry (a config-relative path, opencode.jsonc#<key>, or opencode.jsonc#plugins:<name>, each with " # <reason>"), or a change needed in local
```

Check: the task shows Enabled. `Run now` shows Success. A clean run creates no plan file. `ls "$HOME/agents/work/.plans"` shows no new file. `tail "$HOME/.cache/agents-align/failures.log"` shows no new line.

If it fails: OpenChamber's server must stay running for the schedule to fire, and the Mac must be awake at the scheduled time. If the run reports exit 2, read the log line. Expect a locked 1Password or no network as the cause. If the cache clone is missing, repeat section 4. If the prompt cannot write the plan, run `mkdir -p "$HOME/agents/work/.plans"` and repeat.

### 12.3 Tell the operator how to check a run

The operator can see every run in OpenChamber's Scheduled Tasks history, with Success, Skipped or Failed. A drift proposal appears in `$HOME/agents/work/.plans`. A failure appears as one line at the end of `$HOME/.cache/agents-align/failures.log`. The weekly session does not edit `.agents-align-ignore`. Only the operator or an attended session applies accepted entries.

Check: after the first scheduled run, the history shows Success. A drift run leaves a plan file with every DRIFT line. A failure leaves one log line.

If it fails: use the history entry and the log line together. A run that never appears means the OpenChamber server did not run at that time.
