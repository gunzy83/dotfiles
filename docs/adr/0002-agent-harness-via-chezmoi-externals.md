# 0002. Agent Harness Via Chezmoi Externals

- Status: Accepted
- Date: 2026-11-27
- Amended: 2026-12-07, adds the work environment (`agents-work` under the EMU account, gated to work machines), a two-phase work cutover, a templated `~/agents/AGENTS.md`, and a work-only cortexkit symlink
- Issue: recorded during the agent-harness planning session, 2026-11-27; amendment from the work-harness plan, 2026-12-07

## Context

The agent harness is a set of private GitHub repos checked out side by side under `~/agents`: `agents-config` at `shared`, `agents-local` at `local` and `agents-autonomous` at `autonomous`. Until now they were cloned and symlinked by hand (or by the built-in build agent), and `~/agents/AGENTS.md` explicitly said not to add them to chezmoi. That made every new machine a manual, cross-repo assembly job.

Relevant facts:

- The dotfiles repo already manages `$HOME` assembly and carries a `data.local.is_work` flag (personal machines: `false`) used by 15 templates.
- The `gunzy83` repos are private. Machines provision their `github-<hostname>` SSH keys through 1Password as part of the normal install flow, and non-interactive SSH clones with those keys were verified working.
- Agents actively work in these checkouts and hold uncommitted changes and branches. A dotfile manager must never update them behind their backs.

The amendment adds the work machine:

- The work machine needs the same OpenCode v2 and OpenChamber harness, kept aligned with `local`. Its environment repo, `agents-work`, is hosted under the operator's GitHub Enterprise Managed User (EMU) account. The work machine already reaches that account through the `github-work` SSH identity and a per-account gitconfig include.
- EMU access from personal devices is not allowed. The home machine can never clone or push `agents-work`.
- The work machine runs OpenCode v1 from a non-empty `~/.config/opencode` directory today. A symlink applied over it would break v1 mid-transition.
- `~/agents/AGENTS.md` is a symlink into `local`, which never lands on the work machine.

## Decision

We will check out the harness repos with chezmoi and manage all harness symlinks in the dotfiles source state:

- `.chezmoiexternal.toml` defines `agents/shared`, `agents/local` and `agents/autonomous` as `git-repo` externals with SSH URLs (`git@github.com:gunzy83/<repo>.git`).
- `local` and `autonomous` are gated on `{{ if not .local.is_work }}`; `shared` sits outside the gate and is checked out on every machine.
- `agents/work` is a `git-repo` external gated on `{{ if .local.is_work }}`, with the URL `git@github.com:<account>/agents-work.git`. The account name comes from 1Password and is never committed. The existing work gitconfig include for that account rewrites the URL to the `github-work` SSH alias and sets the EMU author. The `gunzy83` key never applies, and no new key or alias is needed.
- The work-machine ignore list covers `agents/local` and `agents/autonomous`, never the bare `agents/` directory.
- Harness symlinks are chezmoi symlink entries. On home machines, `private_dot_config/symlink_opencode.tmpl` points to `../agents/local/config/opencode`. On work machines it points to `../agents/work/config/opencode`, and a work-only `~/.config/cortexkit` symlink points into `agents-work/config/cortexkit`.
- `~/agents/AGENTS.md` becomes a chezmoi template with a shared core and `is_work` and not-`is_work` sections for layout, tracker and sensitivity. `local/workspace/AGENTS.md` is retired, and the workspace instructions are edited in dotfiles.
- The work cutover runs in two phases. In Phase 1 the work ignore list also holds back `.config/opencode`, `.config/cortexkit` and `agents/AGENTS.md`. The externals deploy while v1 keeps working. Phase 2 follows `docs/runbooks/work-harness.md`. The operator backs up v1 and flips `~/.config/opencode` by hand once, to exactly the target the template renders. A later dotfiles commit made at home removes those entries from the ignore list, and the work machine pulls and applies it. chezmoi never replaces the v1 directory.
- The externals carry no `refreshPeriod`. chezmoi adopts existing checkouts in place and never pulls them; updates to the harness repos happen through their own git workflow. `--refresh-externals` is never run casually on a machine where agents work in these repos.

## Options Considered

- Git submodules/subtrees in the dotfiles repo: couples the repos' histories; the dotfiles checkout is not a development checkout of the harness.
- Extend `install.sh` with clone-and-symlink steps: a second assembly mechanism to maintain; chezmoi already owns `$HOME` assembly and adopts existing checkouts cleanly.
- HTTPS clone URLs: private clones would need a PAT or credential helper on every machine; SSH keys are already provisioned.
- `refreshPeriod` for auto-updates: would `git pull` live agent checkouts during refresh; risks uncommitted agent work.
- Clone `agents-work` at home too: needs EMU access from a personal device, which is not allowed.
- Let chezmoi replace the v1 `~/.config/opencode` on the work machine: chezmoi would overwrite a live directory and break v1 before v2 is proven.
- Keep `~/agents/AGENTS.md` as a symlink per environment: the work copy would duplicate the shared core and drift from home.

## Consequences

A new home machine gets the full harness from `install.sh` with no manual cloning or symlinking: one apply clones the externals and renders the symlinks. Either symlink can dangle mid-apply until the externals clone in the same run; run `chezmoi apply` until `chezmoi diff` is clean. On other non-work machines the old AGENTS.md rule lingers until agents-local is pulled there; chezmoi does not pull the harness repos.

Work machines check out `shared` and `work` only. Nothing at home can verify `agents-work`. Its scaffold is built on the work machine from the runbook, and the alignment check between `local` and `work` runs there. The runbook sits in dotfiles for now because the work machine can read dotfiles before `agents-work` exists. `shared` holds config rather than machine procedures. Moving the runbook is a later cleanup. Phase 2 needs the operator present for the manual flip.

Out of scope, deliberately: installing harness tooling (opencode, Paseo, bun) and seeding `~/.config/cortexkit` on home machines. That needs its own decision because home cortexkit config lives outside any repo by design.

The rule in `~/agents/AGENTS.md` against adding the harness to `~/.local/share/chezmoi` stays obsolete. chezmoiexternals check out the repos, and nobody re-adds them by hand.
