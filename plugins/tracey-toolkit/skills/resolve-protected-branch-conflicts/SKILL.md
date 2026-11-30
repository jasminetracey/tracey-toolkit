---
name: resolve-protected-branch-conflicts
description: Resolve merge conflicts on a protected branch by merging into a detached repo state and pushing a new "-with-conflicts-resolved" branch for a fresh PR. Use when a PR can't merge due to conflicts on a protected destination branch, or the user mentions resolving conflicts between two branches.
---

# Resolving Protected Branch Conflicts

When a destination branch is protected and a PR has conflicts, you can't merge or push directly to it. Resolve the conflict against the **repo's** branch state (origin/), then push the result as a new branch and open a fresh PR. The new branch's parent is the merged state — not the source or destination branch.

Ask for / confirm three values before starting:
- **DESTINATION** — the protected branch the PR targets (e.g. `integration`, `develop`, `qa`).
- **SOURCE** — the feature branch with the changes (e.g. `feature/RCOMM-6102-...`).
- **TICKET** — the ticket ID for the commit message (e.g. `RCOMM-6607`).

## Steps

1. **Fetch latest refs**
   ```
   git fetch
   ```

2. **Check out the repo's destination branch (detached — NOT your local branch)**
   ```
   git checkout origin/DESTINATION
   ```
   This intentionally puts you in a detached HEAD at the repo's current destination state, so the resolution is based on what's actually on the remote, not a stale local copy.

3. **Merge the repo's source branch**
   ```
   git merge origin/SOURCE
   ```

4. **Resolve the conflicts** in each conflicted file. Show the user the conflicting hunks and the proposed resolution; do not guess silently on non-trivial conflicts.

4a. **If anything under `config/project/` conflicted (Craft projects), follow "Craft project config conflicts" below before committing.** Editing project config is allowed while resolving merge conflicts, even though the global rule says never to edit it otherwise.

5. **Stage the resolved files** (stage intentionally, by path — not `git add .`)
   ```
   git add PATH/TO/FILE.EXT
   ```

6. **Commit** with the ticket-scoped message (no AI attribution)
   ```
   git commit -m "RCOMM-[XXXX] Resolving conflict between DESTINATION and SOURCE"
   ```

7. **Push the merged state as a NEW branch** — this sets the new branch's parent to the merged state, which is neither the destination nor the source branch
   ```
   git push origin HEAD:refs/heads/SOURCE-with-conflicts-resolved
   ```

8. **Open a new PR** (create only — do not merge it):
   - Source: `SOURCE-with-conflicts-resolved`
   - Destination: `DESTINATION`

   `gh pr create --base DESTINATION --head SOURCE-with-conflicts-resolved`

9. **Get off the repo branch** — check out a normal local branch so you don't keep working in detached HEAD or accidentally on the repo branch
   ```
   git checkout DESTINATION   # or your next working branch
   ```

## Craft project config conflicts

Never resolve `config/project/project.yaml` by taking the whole file from either side. It holds system config plus `meta.__names__` metadata that must stay consistent with the YAML files under `config/project/`; the rebuild below reconciles it. Run all commands through DDEV.

1. Resolve every conflict under `config/project/`, keeping the intended changes from both branches. Deleted-on-one-side files follow the ticket's intent.
2. Resolve `project.yaml` keeping the intended system config from both sides (for a bare `dateModified` conflict, keep the newer value). Leave metadata to the rebuild.
3. Confirm the local DB is current and matches the merged branch's Craft version. If unsure, ask the user to import a fresh QA DB. Back it up first: `ddev export-db --file=/tmp/craft-before-conflict-resolution.sql.gz`
4. `ddev composer install`
5. `ddev php craft project-config/touch`
6. `ddev php craft up`. If it fails, stop and fix before continuing. A failure like `Setting unknown property` on a field class usually means the DB is on a different Craft version than the branch (e.g. DB on 5.12, branch on 5.11): stop and ask the user for a matching DB instead of working around it.
7. `ddev php craft project-config/rebuild`
8. Review `git diff -- config/project/`: both branches' changes kept, missing metadata restored, obsolete metadata removed, generated YAML comment updates kept, unrelated rebuild changes excluded. If the DB was out of step, the diff will show unrelated scope or permission rewrites; discard those.
9. Run `ddev php craft up` twice. The second run must report no errors or pending project config changes.
10. Stage the intended config files by path and continue with step 5 above. If the rebuild only bumped `dateModified`, commit that as its own commit after the conflict commit.

## Notes
- Steps 2–3 operate on `origin/` refs on purpose; the whole point is resolving against the remote's current state.
- The new `-with-conflicts-resolved` branch is the deliverable — don't force-push the resolution onto SOURCE or DESTINATION.
- Per global CLAUDE.md: review before committing, no `Co-authored-by`/AI attribution in the commit message, and don't `git add .` blindly.
