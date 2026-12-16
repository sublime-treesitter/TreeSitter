# Dependency management notes

Why `tree-sitter-language-pack` breaks this plugin without warning, what we considered, and what we decided.

## What happened

- `pyproject.toml` pinned `tree-sitter-language-pack==1.14.3`, but that pin only applies to dev and tests. Users get whatever Package Control installs.
- Package Control (PC) dependencies are named entries in a repository JSON. Each entry resolves its `asset` glob to the latest release. A package can name a dependency in `dependencies.json` but cannot give a version.
- 2.x removed the module-level `downloaded_languages` and `has_language` (they moved onto `Pack`). `TreeSitter: Install Language` failed with an `ImportError`.
- Fix (commit 50026a5): `get_pack`, `get_downloaded_language_names` and `has_language_name` in `src/core.py`. Pins bumped to `tree-sitter==0.27.0` and `tree-sitter-language-pack==2.2.0`. We assume 2.2.0 because that is what users get.

## Constraints

- All plugins share one embedded Python 3.14 and one `Lib/python314` directory. Python caches imports by name, so a process can hold one `tree_sitter_language_pack` (and one `tree_sitter`, both native extensions). Per-plugin versions in one interpreter are not possible without isolation or renaming tricks.
- PC has no version specifiers, no lockfile and no conflict detection. An upstream release changes what every dependent plugin runs.
- We cannot change PC. Getting changes accepted upstream is not realistic.
- Other plugin hosts avoid this. VS Code extensions bundle their own `node_modules`, and Node resolves modules by path, so versions coexist in one process.

## What PC should do (not happening)

Use `uv` to install dependencies. This supports pinning, plus an explicit error on conflicting pins. We'd add a user override to choose one version that works for both plugins. Small change, large improvement.

## Options for this repo

| Option | Fixes it for users? | Cost | Verdict |
|---|---|---|---|
| Do nothing, patch on each break | Only after users hit it | Lowest | Current approach |
| Vendor wheels in the repo | Yes, hard pin | Per-platform binaries in every release, build step | Fallback if a 3.x release breaks us the same way |
| Plugin bootstraps its own deps from `uv.lock` (hash-verified wheels into a private dir on `sys.path`) | Yes | About 100 lines of installer code in this repo | Rejected: installer code belongs in one shared place, not copied into each plugin |
| Publish that installer as a PC dependency | Yes, for any plugin that adopts it | One-time channel submission, then we maintain it | Possible. Keep its API tiny and never break it. |

## Why we probably will not do more

- Fixing it for everyone means either vendoring installer code here (refused) or getting a dependency approved that uses its own resolution mechanism. That mechanism can conflict with PC's, since both write to the same `Lib` directory.
- Anything we ship runs only if PC loads our plugin first, so we cannot replace PC's behavior for other users.
- Cost and benefit: the plugin has broken once from this. The fix was small.

## Local-only idea (unverified)

Goal: own the dependency experience on this machine, and leave everyone else on PC's default.

- Make `dependencies.json` invisible to PC in the local checkout only, without touching PC code. Candidate: `git update-index --skip-worktree dependencies.json`, then delete the file locally. This assumes PC reads `dependencies.json` from the installed package directory at install and update time. Not checked.
- Provide our own resolver outside this repo (for example a local package that reads `pyproject.toml` or `uv.lock`, installs into a private directory and prepends it to `sys.path`). The plugin imports `tree_sitter` and `tree_sitter_language_pack` lazily inside functions, so any `sys.path` change made at `plugin_loaded` time should be early enough. Not checked.
- Risks: PC may remove or reinstall shared libraries it thinks are orphaned or required by other packages. If another plugin imports its own copy first, `sys.modules` wins and ours is ignored. Both are order dependent.
