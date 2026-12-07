# Ignore Patterns

Not everything in your working folder belongs in version control. Engine-generated cache files, build intermediates, IDE metadata, swap files, OS junk - they pollute history, bloat sync, and add noise. Clustta lets you tell it to **ignore** specific patterns, much like `.gitignore`.

## What gets ignored

When a path matches an ignore pattern, Clustta will:

- Not surface it as **Untracked** in the browser
- Skip it during change detection
- Never include it in checkpoints or sync

The file still exists on your disk - Clustta just pretends it isn't there.

## Managing the ignore list

Open **Project Settings → Ignore List**.

Add patterns one at a time:

1. Type the path, name, or extension to ignore.
2. Press `Enter`, `Space`, or `Comma` (`,`).

You can also paste a **comma- or newline-separated list** of patterns (e.g. `.tmp, .bak, Thumbs.db, __pycache__`). Clustta parses each entry and automatically strips comment lines starting with `#`, `//`, or `/*`.

Patterns can be:

- An **extension** - `.tmp`, `.bak`, `.swp`
- A **filename** - `Thumbs.db`, `.DS_Store`
- A **folder** - `__pycache__`, `Saved/`, `Intermediate/`
- A **path with wildcards** - `*.log`, `Build/*.pdb`

Order matters when using `!` negation patterns: rules are evaluated sequentially, so an earlier match can be overridden by a later `!` negation (or re-ignored by a subsequent rule).

<!-- TODO: screenshot of Ignore List in Project Settings -->

## Built-in and custom ignore lists

Clustta ships with 13 curated ignore presets for common engines and creative tools so you don't have to build them from scratch:

- **Game engines**: Unreal Engine, Unity, Godot
- **3D & animation**: Blender, Houdini, Maya, 3ds Max, Cinema 4D, Toon Boom Harmony
- **Compositing, video & texturing**: Nuke, DaVinci Resolve, After Effects, Substance

Applying a preset merges new entries without duplicating existing patterns. You can also save your current list as a reusable custom preset (**Save as Preset**), delete custom presets, or use **Clear All** to reset the list.

## When to ignore vs. when to track

✅ **Ignore:**

- Build artifacts (compile outputs, packaged binaries, derived caches)
- IDE/editor metadata (`.vscode/`, `.idea/`, `.vs/`)
- OS noise (`.DS_Store`, `Thumbs.db`, `desktop.ini`)
- Crash dumps, log files, temp files (`.tmp`, `.bak`, `.swp`, `.crash`)
- Engine-derived data (`DerivedDataCache/`, `Library/` in Unity, `Saved/` in Unreal)
- Renders that can be regenerated cheaply (debate-able - sometimes you want them)

❌ **Don't ignore:**

- Source files of any kind
- Configurations and project settings (`*.uproject`, `ProjectSettings/` in Unity, `Config/` in Unreal)
- Authored content (textures, models, scenes, scripts)
- Anything you'd be sad to lose

## How patterns interact with collections and assets

Ignore patterns are **path-based**. They don't depend on collection or asset metadata - Clustta just looks at the relative path of each detected file/folder against the working folder root.

- Patterns apply to the entire project. There's no per-collection ignore right now.
- Already-tracked files are **not retroactively ignored** by adding a new pattern. You'd need to delete them from the project first.

## Ignore vs. exclude vs. delete

| Operation | Result |
|-----------|--------|
| **Ignore** | File stays on disk, Clustta pretends it's invisible. |
| **Free Up Space** (`Delete` key) | Local file removed; asset record + history preserved. |
| **Delete** (`Shift+Delete`) | Asset record sent to trash; local file removed. |

Ignore is the right tool for files you never want Clustta to manage. Free Up Space is for files you've finished with locally but want to keep in history. Delete is for getting rid of something for good.
