# git-absorb-commit

An [Agent Skill](https://agentskills.io/specification) that folds a cleanup or fixup **commit on the current branch** into its earlier owners, or moves it beside a related commit, without changing the final file tree.

Unlike assigning each file to its last editor, this skill reviews ownership at the changed-block level. It supports newly added text files and an explicitly requested residual commit for changes that cannot safely be assigned.

## Requirements

- Python 3.8 or newer, using only the standard library
- Git 2.28 or newer on `PATH`
- A clean, named branch with linear history after an explicitly chosen base

Development verification uses Linux, Python 3.12, and Git 2.52. The test suite creates temporary repositories; it does not rewrite your project.

## Install

Clone into a directory named `git-absorb-commit`:

```sh
git clone https://github.com/Eric-Guo/git-absorb-commit-skill.git git-absorb-commit
```

Use your agent's skill installation mechanism to install that directory. It contains a standard `SKILL.md`, optional `agents/openai.yaml` metadata, and self-contained scripts. For manual installation, copy those files into a `git-absorb-commit` folder in your agent's supported skills location; consult your agent's documentation for that location.

For example, a local Codex user install can live at `~/.agents/skills/git-absorb-commit`. Copy the skill there only if that destination does not already contain a version you want to keep.

- [Agent Skills format](https://agentskills.io/specification)
- [OpenAI skill documentation](https://learn.chatgpt.com/docs/build-skills)

No package installation, API key, service, or network access is needed to run the skill after installation. This project does not depend on the separate `git-absorb` executable.

## Ask your agent

> Use git-absorb-commit to absorb my latest cleanup commit into its earlier owners. Preserve the final tree and do not rewrite the base branch.

For partial absorption:

> Absorb only the changes with a clear owner. Keep the remaining changes in a final commit.

For a related fix with later dependencies:

> Move my latest fix immediately after the related commit. Fold corrections that depend on later features into their owners, and preserve the final tree.

Read [SKILL.md](SKILL.md) for the complete ownership-review and verification workflow. A request to review a plan alone does not authorize a rewrite or a push.

## Direct command-line use

Replace all paths and choose the correct base branch for your repository. The example uses `HEAD`. You can also select an ancestor after the base. Save the plan **outside** the target repository so it stays clean.

```sh
REPO=/path/to/your/repository
SKILL=/path/to/git-absorb-commit
BASE=$(git -C "$REPO" merge-base HEAD origin/main)

python3 "$SKILL/scripts/absorb.py" plan \
  --repo "$REPO" --commit HEAD --base "$BASE" \
  --out /tmp/absorb-plan.json
```

Review every hunk in the JSON plan. Modify only its `target`: use the full SHA of an intended owner **after the base and before the selected commit**. A sole eligible blame candidate is prefilled; it still requires review. New files have no blame history. Do not choose a target by majority alone or move changes into an upstream commit.

Apply an entirely assigned plan:

```sh
python3 "$SKILL/scripts/absorb.py" apply \
  --repo "$REPO" --plan /tmp/absorb-plan.json
```

If partial absorption is intended, leave unassigned hunks at `"target": null` and opt in explicitly:

```sh
python3 "$SKILL/scripts/absorb.py" apply \
  --repo "$REPO" --plan /tmp/absorb-plan.json --keep-unassigned
```

At least one hunk must be assigned. An all-null plan is rejected without rewriting. No extra commit is created when no residual hunks remain. Otherwise, the residual commit retains the selected commit's message and author/committer metadata.

For an older fix, pass its SHA to `plan --commit`. Destinations must precede it; descendants replay in order. A residual stays at the fix’s original position before descendants. The plan records both the original checkout `head` and selected `commit`; the backup protects the original checkout HEAD. Moving remains HEAD-only.

The JSON report includes `absorbed` and `replayed_descendants` as well as the new `head`, a `backup` ref, destination count, old-to-new `mapping`, `residual` SHA (or null), and `residual_hunks`. A matching `.result.json` file is written beside the plan. Treat a nonzero exit as failure; a report file alone is not proof that the branch was updated.

To move HEAD as a separate commit immediately after an earlier commit:

```sh
python3 "$SKILL/scripts/absorb.py" move \
  --repo "$REPO" --commit HEAD --after <anchor-sha> --base "$BASE" \
  --out /tmp/move-result.json
```

The move command preserves the order of intervening commits and checks exact final-tree equality before updating the branch. Its report distinguishes the relocated `moved` commit from the final `head`. An already adjacent commit is a successful no-op. A conflict or tree mismatch leaves the branch and checkout untouched.

For a mixed fix, first absorb dependent corrections with `--keep-unassigned`, then move the returned residual using the current anchor from the old-to-new mapping. Read [Move a related fix](references/move-related-fix.md) for dependency review, combined test patches, and code adaptation when automatic replay is insufficient.

## Submodules and previews

A single fix may contain text and updates to existing Git submodule pointers (mode `160000`). To combine multiple pointer-only commits into related commits or releases, use [the submodule workflow](references/submodules.md). It works with uninitialized submodules and preserves child repositories.

```sh
python3 "$SKILL/scripts/absorb.py" plan-links --repo "$REPO" --base "$BASE" --out /tmp/links.json
# Review the selected commits and assign every target in the JSON file.
python3 "$SKILL/scripts/absorb.py" apply --repo "$REPO" --plan /tmp/links.json --dry-run
```

Repeat `--commit <sha>` on `plan-links` to limit the selection. Both plan types support `apply --dry-run`. It checks the rewrite without changing refs, and prints the proposed mapping. Remove the flag to apply a reviewed plan.

## Safety and limits

- Uses a temporary index and updates only the current branch, with an expected-old-SHA check
- Checks exact final-tree equality before the branch update; keeps a backup ref
- Preserves existing commit messages and author/committer identity and dates
- Does not checkout, reset, stash, push, or edit the live working tree
- A failed patch leaves the branch, working tree, and live index unchanged, but may leave a backup ref and unreachable Git objects
- Rewriting changes commit IDs; coordinate before rewriting history already shared with others
- The base boundary must be correct: the script does not infer which other branch refs you consider protected
- Supports nonempty HEAD or ancestor commits containing updates to existing gitlinks or added or modified UTF-8 regular text files. Nonempty text files must end in a newline.
- Rejects merges in the rewrite range, deletions, renames, existing-file mode changes, and signatures that would be lost by rewriting
- Cannot split one changed block or one added file between multiple owners; retain it or prepare a finer split separately
- A partial plan can still conflict; inspect the reported commit, phase, file, and hunk IDs instead of forcing a resolution

Keep the backup ref until you have reviewed the rewritten history. Verify the final tree, clean status, mapping, residual diff, and protected branch refs. Pushing is a separate decision and is never done by these scripts.

## Tests and contributions

```sh
python3 scripts/test_absorb.py
```

The suite covers ownership splitting, added files, Unicode and quoted paths, metadata preservation, partial absorption followed by relocation, adjacency, protected-base rejection, plan tampering, signatures, and branch/index/tree preservation on conflicts or final-tree mismatches. Add an isolated regression test for behavior changes. Use synthetic repositories and redact private paths, commit data, logs, and credentials from reports.

## License

[MIT](LICENSE).
