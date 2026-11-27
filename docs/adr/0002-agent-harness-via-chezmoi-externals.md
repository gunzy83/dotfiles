# 0002. Agent Harness Via Chezmoi Externals

- Status: Accepted
- Date: 2026-11-27
- Issue: recorded during the agent-harness planning session, 2026-11-27

## Context

The agent harness is three private GitHub repos (`agents-config`, `agents-local`, `agents-autonomous`) checked out side by side at `~/agents/{shared,local,autonomous}`. Until now they were cloned and symlinked by hand (or by the built-in build agent), and `~/agents/AGENTS.md` explicitly said not to add them to chezmoi. That made every new machine a manual, cross-repo assembly job.

Relevant facts:

- The dotfiles repo already manages `$HOME` assembly and carries a `data.local.is_work` flag (personal machines: `false`) used by 15 templates.
- All three repos are private. Machines provision their `github-<hostname>` SSH keys through 1Password as part of the normal install flow, and non-interactive SSH clones with those keys were verified working.
- Agents actively work in these checkouts and hold uncommitted changes and branches. A dotfile manager must never update them behind their backs.

## Decision

We will check out the harness repos with chezmoi and manage all harness symlinks in the dotfiles source state:

- `.chezmoiexternal.toml` defines `agents/shared`, `agents/local`, and `agents/autonomous` as `git-repo` externals with SSH URLs (`git@github.com:gunzy83/<repo>.git`).
- The externals are gated on `{{ if not .local.is_work }}` for `local` and `autonomous`; `shared` sits outside the gate and is checked out on every machine. The work-machine ignore list covers `.config/opencode`, `agents/local`, `agents/autonomous`, and `agents/AGENTS.md`, never the bare `agents/` directory.
- Harness symlinks become chezmoi symlink entries: `private_dot_config/symlink_opencode` (→ `../agents/local/config/opencode`) and `agents/symlink_AGENTS.md` (→ `local/workspace/AGENTS.md`), both gated the same way.
- The externals carry no `refreshPeriod`. chezmoi adopts existing checkouts in place and never pulls them; updates to the harness repos happen through their own git workflow. `--refresh-externals` is never run casually on a machine where agents work in these repos.

## Options Considered

- Git submodules/subtrees in the dotfiles repo: couples the repos' histories; the dotfiles checkout is not a development checkout of the harness.
- Extend `install.sh` with clone-and-symlink steps: a second assembly mechanism to maintain; chezmoi already owns `$HOME` assembly and adopts existing checkouts cleanly.
- HTTPS clone URLs: private clones would need a PAT or credential helper on every machine; SSH keys are already provisioned.
- `refreshPeriod` for auto-updates: would `git pull` live agent checkouts during refresh; risks uncommitted agent work.

## Consequences

A new machine gets the full harness from `install.sh` with no manual cloning or symlinking: one apply clones the externals and renders both symlinks. Either symlink can dangle mid-apply until the externals clone in the same run; run `chezmoi apply` until `chezmoi diff` is clean. Work machines correctly check out only `shared`. On other non-work machines the old AGENTS.md rule lingers until agents-local is pulled there; chezmoi does not pull the harness repos.

Out of scope, deliberately: installing harness tooling (opencode, Paseo, bun) and seeding `~/.config/cortexkit` on fresh machines. That needs its own decision because cortexkit config lives outside any repo by design.

Once this lands, the rule in `~/agents/AGENTS.md` against adding the harness to `~/.local/share/chezmoi` is obsolete. The repos are checked out by chezmoiexternals and must not be re-added by hand.
