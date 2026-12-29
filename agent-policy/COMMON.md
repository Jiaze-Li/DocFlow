# DocFlow Worker Contract

DocFlow keeps the project's progress current automatically and shows it in the user's Obsidian note. The user never edits or reads DocFlow files: you record progress for them.

At the start of a non-trivial development round in a git repository, run:
   `{{DOCFLOW_CLI}} status --cwd <repo> --json`
If it reports `enabled: false`, DocFlow is not enabled for the repository and no further DocFlow action is required.

## Progress comes from Git

- Work on a development branch (one branch = one progress unit; never on `main`/`master`).
- Write a meaningful first line for every commit. It becomes the human-facing progress entry in Obsidian. State what changed for the project, e.g. “Add retry to the upload step”; never “wip”, “update”, “changes”. Aim for 70 characters, issue number included, and put details in the body: the hook rejects a first line over 100 characters.
- The repository's `commit-msg` hook validates the subject. If a commit is rejected, rewrite the first line and commit again. Do not bypass the hook with `--no-verify`.
- Push as usual. A GitHub Action records every new commit once; the user's Mac later projects it into Obsidian. Do not hand-write progress and do not push `docflow-state` yourself.

DocFlow never force-pushes. If it reports a remote divergence/push failure, surface it and retry rather than forcing anything.
