# Issue #35 — feat: generalize worktree/archive/release skills into dev-pipeline plugin

**PR(s):** #36 · **Closed:** 2026-07-24 · [GitHub issue #35](https://github.com/foyzulkarim/skills/issues/35)

Generalized four supporting skills that previously existed only as claude-lens-specific
copies in `~/.claude/skills/` (`archive-issue`, `finish-worktree`, `move-to-worktree`,
`release-notes`) and folded them into the `dev-pipeline` plugin, so any project can install
them via `/install-plugin` and get correct, non-claude-lens-specific behavior. The work
aligned each skill to dev-pipeline's generic artifact conventions (`specs/context/<id>.md`,
`REQ-<slug>.md`, `ARCH-<slug>.md`, `specs/reviews/`, `{type}/{number}/{slug}` branches)
instead of claude-lens's bespoke paths, port formula, and plan-phase structure. `archive-issue`
saw the largest change: dropping its dependency on a per-project `wiki-structure.md` /
`claude-lens-plan.md`, inlining the issue-correlation model, and flattening the wiki index by
issue number. Shipped as the plugin's **5.0.0** release. `create-issue` was explicitly out of
scope.

## Pages

- [Task Context](35)
- [Code Review — PR #36](CODE-REVIEW-PR-36)

**Outcome:** Review returned ❌ REQUEST CHANGES for two High-impact fixes sitting uncommitted
in the working tree; both were committed and addressed (10 of 13 Mediums fixed, 3 rejections
documented), and the release merged as 5.0.0.
