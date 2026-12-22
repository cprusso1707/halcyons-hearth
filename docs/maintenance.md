# Maintaining the Hearth

Keep maintenance simple: Markdown recipes are canonical, printable cards are companions, and cooking notes distinguish experiments from confirmed keepers.

## Repository protection

In GitHub Settings > Rules > Rulesets, create an active branch ruleset targeting the default branch. Enable Restrict deletions and Block force pushes. Leave ordinary fast-forward updates available. Avoid mandatory CI or review requirements unless the project grows enough to need them.

Verify the ruleset is active after saving. This document is guidance, not evidence that protection has been enabled.

## Independent backup

On a personal computer, create a mirror in a dedicated backup directory:

```sh
git clone --mirror https://github.com/cprusso1707/halcyons-hearth.git halcyons-hearth.git
git -C halcyons-hearth.git bundle create ../halcyons-hearth-backup.bundle --all
git -C halcyons-hearth.git bundle verify ../halcyons-hearth-backup.bundle
```

For later snapshots, fetch the mirror and create a new dated bundle rather than overwriting the only previous snapshot. Store a copy on separate storage. A normal working clone is useful too, but is not a substitute for independent snapshots.

Restore test: clone a bundle into a new temporary directory and inspect its recipes and history. Never restore over the live repository without reviewing the differences.

## Privacy

Keep private family material outside the public repository, including its Git history. Removing a file from the latest commit does not erase earlier public copies.
