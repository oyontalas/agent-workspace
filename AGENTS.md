# Workspace and Repository Guidelines

The outer directory is the local development workspace. Its direct child with the same name is the project root and active Git checkout. Implement and test the project in this inner directory. Confirm your working directory and the Git root before editing files or running commands. Follow the user's explicit instructions for the current task.

## Required workspace layout

The following tree defines the minimum workspace structure. Replace both occurrences of `<project>` with the same project name. Keep every listed directory at the indicated level, even when empty.

```text
<project>/
├── AGENTS.md        Workspace conventions
├── README.md        Local navigation and setup notes
├── docs/            Research notes, plans, decisions, and validation reports
├── papers/          Reference papers, source materials, and appendices
├── projects/        Third-party repositories and reference implementations
├── data/            Datasets, splits, preprocessing outputs, and feature caches
├── logs/            Run configurations, logs, metrics, and predictions
├── checkpoints/     Model weights, adapters, and training state
├── archives/        Versioned snapshots, checksums, and recovery instructions
├── .venv/           Primary local development environment
└── <project>/       Project implementation, tests, and Git root
```

Add top-level directories and subdirectories as the project evolves. For example, a project may add a second environment beside `.venv/`, organize `docs/` by research topic, or group outputs by run ID. Keep the required directories in place when adding these extensions.

Use the outer `README.md` to explain project-specific additions and where to find related resources. When moving files, update affected links, commands, configuration, and verification steps.

## Decouple algorithms from tasks and data

These design rules apply to the implementation in `<project>/<project>/`, including the code that loads data and records results. Local datasets and run outputs stay in the outer workspace.

Use a shared algorithm across tasks and benchmarks. When work on one task reveals a generally useful improvement, integrate it into the existing algorithm so every task benefits. Avoid maintaining separate copies of the algorithm or branching on benchmark names.

Define a common interface for task inputs, algorithm outputs, and evaluation feedback. Let benchmark adapters handle dataset loading, task setup, format conversion, and scoring. As long as the interface holds, adding a benchmark should leave the algorithm unchanged, and improving the algorithm should leave existing adapters unchanged.

Manage algorithm inputs such as initial prompts and settings separately from evaluation datasets and algorithm code. Pass these inputs explicitly to the algorithm. Centralize how the system records run state, logs, and final results so that changes to file paths, storage formats, or reporting leave algorithm behavior unchanged.

## Curate the public repository

Include files that a new user or contributor needs to understand, build, test, or use the project. Keep the repository's established modules and extend them as needed. The inner `docs/` contains polished documentation for users and contributors. The outer `docs/` holds development history, working notes, and experiment records.

- Turn development findings into self-contained explanations of the design, interfaces, and usage. Keep drafts and detailed working records in the workspace.
- Make public documentation readable from a clean checkout. Link to repository files or public resources. Describe any additional inputs, permissions, or hardware needed for a full run.
- Keep large artifacts, private configuration, credentials, tokens, personal records, and machine-specific paths out of tracked files and Git history. Check examples, screenshots, and generated reports as well as source code.
- Record the source, version, license, and purpose of reference materials. When distributing third-party code, verify redistribution rights and retain the required notices, attribution, and modification history.

## Connect local resources

Use the Git root as the base for project resource paths. Code, scripts, tests, and default configuration should access local inputs and outputs through stable paths inside the checkout. Avoid machine-specific absolute paths, traversal into the parent workspace, and assumptions about the names or locations of sibling projects.

When resources live outside the checkout, map them into it with relative symlinks during local setup. Keep these links untracked and covered by `.gitignore`. Moving a resource should require updating only its mapping, with no changes to project code or commands.

Preserve these four relative symlinks in the local checkout.

| Repository link | Workspace target |
| --- | --- |
| `data` | `../data` |
| `logs` | `../logs` |
| `checkpoints` | `../checkpoints` |
| `.venv` | `../.venv` |

For additional resources, reuse an existing mapped directory where possible. Use local configuration or environment variables to select paths within the checkout when needed. Document how to prepare the resources and recreate the mappings from a clean checkout.

Keep research notes, papers, reference projects, archives, and this `AGENTS.md` outside the repository. Do not create repository symlinks to them. Development tools may consult these materials directly. If the project needs code or data from a reference project at runtime, install the dependency or prepare the required assets under a mapped resource directory.

Before creating or changing a link, inspect the existing entry and resolve its target. Preserve unrelated files and directories. When removing a link, remove only the link itself. Keep shared resources and historical snapshots safe from temporary writes.

## Develop and verify

1. Read the relevant repository documentation, tests, and workspace notes. Keep implementation changes and development records in their respective locations.
2. Record the environment, input versions, commands, configuration, results, and limitations needed to reproduce meaningful runs. Use separate output locations to preserve previous results. When creating a snapshot, include the workspace guidelines, version information, checksums, and recovery instructions.
3. Review the staged changes from the Git root with `git status --short`, `git diff --cached --stat`, and `git diff --cached --check`. Use `git ls-files -ci --exclude-standard` to find tracked files covered by ignore rules. Preserve local copies when correcting accidental tracking.
4. Before release, check for sensitive information, large files, external symlinks, and licensing issues. Verify documentation links and basic tests from a clean checkout. Identify any checks that require additional resources.
5. Summarize the changes, verification results, remaining limitations, and relevant entry points.

## Git commits

- Do not create or amend a Git commit without explicit user authorization. A request to prepare changes for commit or draft a commit message does not authorize a commit.
- Before an authorized commit, review the staged diff and include only the intended changes. Obtain separate authorization before pushing or publishing.
- Write the entire commit message in English. Use a concise, specific subject line, followed by a blank line and a short body explaining what changed, why it changed, and how it was verified. Mention any important compatibility changes, migration steps, or checks that remain outstanding.
