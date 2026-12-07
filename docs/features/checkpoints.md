# Checkpoints & Versioning

Checkpoints are the heart of Clustta. They're how you preserve every meaningful state of every file in your project, with descriptive history, almost zero storage overhead, and instant recovery.

## What a checkpoint is

A checkpoint is a saved snapshot of an asset at a point in time. Every checkpoint records:

- A **content hash** of the file
- A **comment** describing what changed
- Who made it (author)
- When it was made (timestamp)
- An optional **preview** attachment (image or file)
- The **chunks** that make up the file at that version
- An optional **source checkpoint** that records where the work came from

Think of it as a smart "Save As v2" that doesn't clutter your folder, costs almost nothing, and includes context.

## Why it's not just "save as v2"

Traditional versioning duplicates the entire file:

```
Project_v1.psd     500 MB
Project_v2.psd     510 MB
Project_v3.psd     530 MB
─────────────────────────
Total:           ~1.54 GB
```

Clustta uses **content-defined chunking**: files are split into variable-sized chunks based on their content, each chunk is hashed and stored once. When you create a checkpoint after small edits, only the changed chunks are added - the rest are referenced.

```
Project.psd  +  Δchunks_1  +  Δchunks_2
─────────────────────────────────────────
Total:                              ~550 MB
```

The savings compound across collaborators because the same chunks shared across the team are also deduplicated when transferred.

## Creating a checkpoint

Two ways:

1. **Click the Modified state** indicator on any modified asset.
2. Use the keyboard shortcut **`Ctrl+Shift+C`** (`Cmd+Shift+C` on macOS) with the asset selected.

(You can also choose **Create Checkpoints** from multi-selection or a collection action.)

In the dialog:

- Add a meaningful **comment** ("blocking pass complete", "revised character animation"). Leaving it blank generates the next asset version as the comment, starting at `v0001`.
- Optionally change the asset's **status**.
- Optionally attach an image or file preview, or paste an image directly from your clipboard.
- Optionally toggle **Use image as task cover** so the asset card shows it.
- Open **Advanced** to optionally assign a **checkpoint tag** (if the tag is already assigned to another checkpoint for this asset, it moves to the new checkpoint) or select a **source asset and checkpoint** to record provenance (**Latest** resolves the source asset's latest checkpoint at creation time).
- Toggle **Show existing checkpoints** to inspect recent history beside the form, and when linked to an external integration, optionally toggle **Send to integration** to push status and preview updates.

Click **Create**.

### Source checkpoints

A source checkpoint records that one checkpoint was derived from another. For example, a compositing render can identify the lighting checkpoint it used, or a converted file can identify the source artwork it came from.

The source is provenance only. It does not copy files, create a dependency, or make the new checkpoint update when the source changes. Use [Dependencies](./dependencies.md) when an asset must continue to follow another asset's files.

The latest checkpoint's source appears in the asset details pane. You can also add, change, or remove the source when editing checkpoint metadata. The source checkpoint must still be available and accessible in the same project.

### Creating multiple checkpoints

Select multiple modified or untracked items and choose **Create Checkpoints**, or use the checkpoint action on a collection. Review the candidate list before confirming. You can remove individual items and, when both kinds are present, filter between modified and new files or exclude untracked files.

The comment, source, and optional checkpoint tag apply to the created checkpoint group. A group tag is assigned to the newest checkpoint created for each asset in that operation.

<!-- TODO: screenshot of Create Checkpoint modal -->

## Browsing history

Select any asset and look at the details pane (right side). Checkpoints are grouped by date tier and searchable by comment, author, or date, showing any **Pinned by N dependencies** indicator badge. You can also inspect activity across the whole project in the **Project Checkpoints** timeline pane.

Click a checkpoint to expand its actions:

- **Open** - Open that exact version in your default app (a temp file is reconstructed from chunks)
- **Download** - Fetch checkpoint content when it is not yet cached locally
- **Edit** - Update checkpoint comment or source metadata
- **Revert** - Replace the working file with this version
- **Share** - Create a shareable download link for a synced checkpoint (Cloud studios)
- **Delete** - Send this checkpoint to trash (recoverable until purge)

<!-- TODO: screenshot of checkpoint history in details pane -->

Checkpoint tags identify versions for review and dependency selection. Use **Manage checkpoint tags** on a checkpoint to select an existing project tag or create one. A tag such as *approved* identifies at most one checkpoint in each asset's history. Assigning it to another checkpoint moves that asset's tag assignment; it does not create a second approved version.

Checkpoint tags also appear on the asset, making tagged work available through normal tag filters. They require permission to manage dependencies. A dependency can follow a tag as described in [Dependencies](./dependencies.md#choosing-a-dependency-version).

Checkpoints created together share an operation group. Group tag assignment applies the tag to the latest checkpoint for each asset in that group. A checkpoint carrying a tag cannot be trashed, and a tag assignment referenced by a dependency cannot be removed. Update the dependency or move the tag before removing protected history.

## Reverting

Reverting replaces the working file with a previous checkpoint. Create a checkpoint first if you need to preserve your current edits, and handle unsaved changes in your creative application before restoring the file.

A progress dialog shows the operation. Clustta uses local chunks where available and downloads missing content when the project has a remote copy.

## Best practices

- **Checkpoint at meaningful moments.** End of a session, before a risky experiment, after fixing a specific note. Not every two minutes.
- **Write descriptive comments.** "blocking pass + walk cycle pass 1" is far more useful than "wip" three months from now.
- **Set the status** when you checkpoint. It's free and your producers will love it.
- **Use preview images for review checkpoints.** A WFA checkpoint with a render is worth a thousand words to a supervisor.
- **Don't over-purge.** Checkpoints are cheap. Keep them.

## Quick reference

| Shortcut | Action |
|----------|--------|
| `Ctrl+Shift+C` | Create checkpoint on selected asset |
| Click Modified state | Same as above |
| Click historical checkpoint → Revert | Restore that version |
| Click historical checkpoint → Open | Open temp copy of that version |
