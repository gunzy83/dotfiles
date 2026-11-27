# dotfiles: chezmoi source for the operator's Mac
Sensitivity: private

- This repo is the source. Targets (`~/.gitconfig`, `~/.zshrc`, ...) are rendered by `chezmoi apply`; never edit a rendered target directly.
- Templates read secrets from 1Password (`onepasswordRead`). `chezmoi diff` and `chezmoi apply` open a 1Password authorization: run them with the operator at the machine. Unattended runs fail with an authorization timeout after about a minute.
- `*.md` files are in `.chezmoiignore`, so notes like this one stay in the repo and never render to `$HOME`.
- The agent harness repos (`~/agents/{shared,local,autonomous}`) are checked out by `.chezmoiexternal.toml` as git-repo externals. chezmoi never pulls them: harness updates happen in each repo's own git workflow.
- Commits: plain lowercase message, one purpose per commit. Work on `agent/<slug>` branches (unsigned via `~/.gitconfig-agent`); squash to one commit and sign before push (`git reset --soft <merge-base>` then `git commit -S`). The signing exemption is recorded in agents-local `docs/adr/0002-local-agent-roles-and-operator-presence.md`.
- Stage explicit paths only. Pending edits that are not yours (for example `.chezmoidata/apps.yml`) stay out of the commit.
