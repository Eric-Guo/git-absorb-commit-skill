# Absorb Git submodule updates

Run the script against the **parent repository**. A gitlink is a tree entry with mode `160000` whose object ID names a commit in another repository. The script reads those IDs directly and works without a child checkout. It never fetches or changes child history. A successful parent rewrite does not prove the child commits are available on a remote.

## Choose the plan

- For one fix, including a mix of text and pointers, use the normal `plan` workflow. Assign each `gitlink` hunk to an earlier owner or explicitly retain it with `--keep-unassigned`. The normal `move` command also handles a HEAD pointer update.
- To eliminate several commits containing **only updates to existing gitlinks**, use `plan-links`. It also supports a single update that belongs in a later release. Only use later destinations when they fit the requested scope and dependencies.
- Submodule creation, deletion, renaming and conversion to or from ordinary files require separate review. Keep related `.gitmodules` changes with their configuration. A mixed commit is never selected by a batch scan.

## Review a batch

Set `REPO` to the parent checkout, `SCRIPT` to this skill's `scripts/absorb.py`, `BASE` to the reviewed merge base and `PLAN` to a fresh JSON path outside the checkout.

```sh
python3 "$SCRIPT" plan-links --repo "$REPO" --base "$BASE" --out "$PLAN"
```

Without filters, this discovers all pointer-only updates in `BASE..HEAD` by file mode, regardless of names or subjects. To restrict the rewrite, regenerate with one `--commit <sha>` per selected commit. An explicitly selected mixed commit fails. A batch requires every selected update to have a destination. It cannot retain residuals.

Inspect every entry's `commit`, `subject`, `file`, `old` and `new`. If a child checkout is available, inspect the referenced child changes there. Check version alignment and when required parent APIs first exist. Do not infer ownership from proximity alone. Edit only each `target`, using the full original SHA of a retained commit after the base.

For example, a dependency bump immediately before a matching release and a follow-up fix after it can both target that release if the release should carry the final pointer. Check that no intervening commit needs the earlier version. Multiple paths in one update can have separate destinations. Updates for each path must stay in order. Assigning two consecutive updates to one target leaves the last pointer at that target.

## Preview and apply

```sh
python3 "$SCRIPT" apply --repo "$REPO" --plan "$PLAN" --dry-run
```

The preview runs the rewrite in a temporary index and checks the resulting tree. It may write unreachable Git objects. It leaves refs, checkouts and the result file alone. Review the proposed mapping and inspect intermediate trees with `git ls-tree <proposed-sha> -- <path>`. If a pointer is missing or differs from the expected old ID, inspect intervening changes and revise the destinations. Never force a pointer over a conflict.

After authorization, run the same command without `--dry-run`. Keep the backup. The batch report lists original IDs in `absorbed` and maps retained rewritten commits in `mapping`. Verify that each absorbed ID is absent from the current branch, that protected refs and child checkouts are unchanged, and that these checks pass even when Git normally hides submodule differences.

```sh
git -C "$REPO" diff --exit-code --ignore-submodules=none <backup-ref> HEAD
git -C "$REPO" status --short --ignore-submodules=none
git -C "$REPO" rev-parse '<backup-ref>^{tree}' 'HEAD^{tree}'
```

The two tree IDs must match. Report any divergence from the tracking branch. Do not push without explicit authorization.
