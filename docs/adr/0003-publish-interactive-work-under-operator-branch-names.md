# 0003. Review Interactive Publication and Operator Branch Names

- Status: Accepted
- Date: 2026-12-10

- Issue: REC-77

## Context

The global git configuration signs commits outside `agent/**` through 1Password. Interactive agents therefore iterate on `agent/` branches without signing prompts. At work, the operator also needs each published branch to carry their name and a linked Jira key when one exists.

The earlier whole-branch squash rule assumes one publication. Applying it after feedback would rewrite published history and require a forbidden force-push. Separate plan approvals, PR previews and tracker-completion questions also interrupt clear work. OpenChamber local diffs support inline comments that return to the same delivery session.

Work excludes Linear and the home-local checkout. This dotfiles record must therefore carry the interactive publication protocol as well as work branch identity. Local ADR 0002 keeps home-local role and permission rules.

## Decision

### Immediate Execution and Review

A clear original request or approved issue/plan permits implementation after a one-line approach. `/pickup` requires no second confirmation. Ambiguous acceptance, unresolved decisions, unrelated working-tree changes, permissions, credentials and concrete blockers can pause delivery.

After verification, the assistant commits all intended work on the private iteration branch. Before squash, signing, push or Git-host publication, it presents one OpenChamber checkpoint containing:

- The complete branch diff and candidate `HEAD`/tree identifiers.
- Verification evidence and remaining coverage gaps.
- The proposed commit message and applicable PR title and body.
- The target branch and proposed tracker action.

The operator approves that exact tree and those actions in the review conversation, which preserves them independently of a temporary plan file. Automated reviewer approval and a CLI diff are not substitutes. Signing, push and host-write permission prompts remain active.

Inline comments return to the same delivery session. Any content or target change requires another full checkpoint. A squash, branch-name transition or fast-forward ref update that preserves the reviewed tree needs no additional content approval. An unavailable OpenChamber review leaves the work unpublished; an empty change set ends without review or publication.

### Signing and Revision History

Squash and signing finish while the iteration branch retains `agent/**`. The first publication combines task commits into one signed commit containing the reviewed tree. Each later publication combines only new work into one signed revision, based on the actual published tip and containing its newly reviewed tree.

Every push is fast-forward. Integration updates use unsigned merges on the private iteration branch to avoid rewriting published commits. `git commit --no-gpg-sign` and git-config command-line switches that disable commit signing stay denied. Conflict resolution and further edits receive another review. Publication never bypasses hooks.

The assistant compares the signed publication tree with the approved tree before pushing. It applies approved tracker updates once after successful publication and asks no separate completion question. Failed operations produce no success claim and no completion-tracker transition. Finer-grained history remains an operator-requested exception, with the same review and signing gates.

### Branch Identity and Resume

Local public branches keep `agent/<slug>`, matching their private iteration names. Work uses these forms:

- Unsigned iteration: `agent/ross/PROJ-123-short-slug`.
- Published PR branch: `ross/PROJ-123-short-slug`.

For the first work publication, rename the signed local branch from `agent/ross/` to `ross/` before pushing. Immediately after every successful work push, rename the local branch back to its `agent/ross/` form. Branch renames preserve the same commit and tree. Interim work therefore continues on the signing-exempt branch at the published tip.

Reviewer feedback resumes that private branch, or recreates it at the actual published tip if local state was opened from the public PR branch. Remote branches retain their names and PRs. Revisions repeat the same private squash/sign, public rename, push and private rename-back sequence. Public-named work branches never accumulate interim commits.

Both forms omit `PROJ-123-` when no Jira key is linked. The key comes from the explicit task issue or the session's single linked Jira issue. A missing key causes no question. Multiple linked keys with no primary require one choice before branching. No key is invented or fetched only for naming. The signing exemption remains `agent/**`, so its chezmoi configuration stays unchanged.

Resuming a PR preserves dirty work and unrelated local commits. Conflicting state requires operator clarification.

## Options Considered

- Separate plan, PR-text and tracker approvals: repeated prompts spread approval across incomplete candidates.
- A separate human-review session: local-diff comments already return to the implementation session.
- Publish the agent-prefixed name at work: the remote branch exposes an internal implementation detail instead of the operator's chosen identity.
- Use the public work branch from the start: interim commits invoke the signing path and interrupt implementation.
- Keep one commit across all PR revisions: later whole-branch squashes require force-push.
- Rebase integration updates: rebasing published commits breaks fast-forward publication.
- Require a Jira key for every work task: exploratory and untracked fixes stall for metadata.

## Consequences

Clear work reaches one review without redundant approvals. The checkpoint records exactly what publication will contain, while existing permission prompts retain their technical safeguards.

Work PRs have stable operator-owned branch names, and unsigned iterations keep their signing exemption. Revisions contain one signed commit per publication; their host merge can still squash the PR.

This dotfiles checkout delivers the complete protocol and naming convention to work without Linear. Shared ADR 0005 owns repository command discovery and instruction bootstrap. Home ADR 0002 owns local role, permission and handoff distinctions, including `needs-hands` evidence.
