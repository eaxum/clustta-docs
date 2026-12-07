# Workflows

Workflows are reusable templates that define the structure of work in your project - which collections, assets, and nested sub-workflows to create. They let you scaffold structured pieces of a production in one operation instead of building them by hand every time.

If your studio produces many shots that all follow the same internal structure (for example, `Animation`, `FX`, `Lighting`, and `Comp`), a workflow encodes that hierarchy once so new shots start with the right collections and typed assets.

<!-- TODO: screenshot of workflow editor -->

## Why workflows?

Without workflows, scaffolding a new shot or asset means:

- Manually creating each collection
- Creating each child asset
- Setting types on each
- Wiring up dependencies one by one

For a studio doing dozens of shots, this is hours of clicking and a major source of inconsistency.

A workflow turns creating that collection and asset hierarchy into one operation. (If you also want starting file content, attach [Asset Templates](./asset-templates.md); asset dependencies are still configured separately on the resulting assets - see [Dependencies](./dependencies.md).)

## Anatomy of a workflow

A workflow is configured in a list-based modal editor and consists of:

- **Collections** - folder-like containers with a chosen collection type
- **Assets** - typed asset entries inside the workflow (or inside its collections)
- **Nested workflows** - links to other workflows that are instantiated recursively as child collections

When the workflow is instantiated for a real piece of work - say, a new shot - Clustta:

1. Creates the root collection and any nested collections
2. Creates the workflow's assets with their configured types and optional templates
3. Recursively instantiates any linked sub-workflows

The resulting shot is ready to be assigned to artists and wired with dependencies as needed.

## Creating a workflow

Workflows live in **Project Settings > Workflows**:

1. Click **Add Workflow**, give it a name (e.g. "Shot Standard").
2. Use **Add Item** in the workflow editor to add an **Asset**, **Collection**, or nested **Workflow**.
3. Set each item's name, type, and optional asset template.
4. Save.

## Using a workflow

From inside the project browser:

1. Click **New from Workflow** (or right-click in a collection > **Scaffold from Workflow**).
2. Pick the workflow and choose the root collection type.
3. Provide a name (e.g. "Shot 020"), or toggle **Generate multiple items** to scaffold a numbered batch at once.
4. Clustta builds the structure.

The result is a real sub-tree of collections and assets ready to assign and start working on.

## A typical workflow shape

A common animation studio shot workflow:

```text
Shot/
├── Animation
├── FX
├── Lighting
└── Comp
```

Once instantiated, you can assign each asset or collection and wire any required [Dependencies](./dependencies.md) (or apply a dependency preset).

## Editing existing workflows

Edit the workflow definition any time. **Existing instantiated structures are not modified retroactively** - workflows are scaffolds, not live links. New shots created after the edit will use the updated definition.

## Workflows + Asset Templates

Workflows define the **shape**. [Asset Templates](./asset-templates.md) define the **starting file content**. Combine them: a workflow's *Animation* asset slot can pull from a *blender-anim-template.blend* asset template, so the new asset opens with the studio's standard scene setup, render settings, and naming conventions.

## When to use a workflow

✅ You have a repeatable production unit (shot, sequence, asset of a kind) that always has the same internal structure.

✅ You want consistency across artists - everyone's shots look identical structurally.

✅ You want to onboard new artists faster - they just open the asset and start working.

❌ Each piece of work is bespoke and structurally different. Just create things by hand.

❌ Your structure is still evolving. Build a few by hand first, then encode it as a workflow once it stabilizes.
