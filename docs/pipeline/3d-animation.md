# 3D Animation

3D animation productions move large files through design, modeling, texturing, rigging, animation, lighting, rendering, and compositing. Clustta gives each stage a clear owner and keeps its source files connected to the approved work produced earlier.

## Compatible software

- **3D:** Blender, Maya, Cinema 4D, Houdini, ZBrush, and Substance 3D tools
- **Design and paint:** Photoshop, Krita, Illustrator, and Affinity
- **Comp:** After Effects, Nuke, and Natron

A typical production might move through the following stages:

<div class="pipeline-chart">
  <div class="pipeline-stage"><strong>Asset Design(Char, Env & Props)</strong><span>Photoshop, Krita, Illustrator, Affinity</span></div>
  <div class="pipeline-arrow" aria-hidden="true">&darr;</div>
  <div class="pipeline-stage"><strong>Modeling/Sculpting</strong><span>Blender, Maya, Cinema 4D, ZBrush</span></div>
  <div class="pipeline-arrow" aria-hidden="true">&darr;</div>
  <div class="pipeline-stage"><strong>Texturing/Surfacing</strong><span>Substance 3D, Blender, Maya, Photoshop</span></div>
  <div class="pipeline-arrow" aria-hidden="true">&darr;</div>
  <div class="pipeline-stage"><strong>Rigging</strong><span>Blender, Maya, Cinema 4D</span></div>
  <div class="pipeline-arrow" aria-hidden="true">&darr;</div>
  <div class="pipeline-stage"><strong>Animation</strong><span>Blender, Maya, Cinema 4D</span></div>
  <div class="pipeline-arrow" aria-hidden="true">&darr;</div>
  <div class="pipeline-stage"><strong>Lighting, FX, and Render</strong><span>Blender, Maya, Cinema 4D, Houdini</span></div>
  <div class="pipeline-arrow" aria-hidden="true">&darr;</div>
  <div class="pipeline-stage"><strong>Comp</strong><span>After Effects, Nuke, Natron</span></div>
</div>

Not every production needs every stage, but dependencies preserve whichever path the team chooses. Review renders and approved outputs can then move into central collections where the wider team knows to find them.

This works without a plugin. Blender has a first-party Clustta extension for checkpoints, Update, Sync, status changes, and optional dependency workflows. Nuke provides a menu and dockable panel, while Houdini provides a menu with focused dialogs. Both use the same current-file Bridge contract and complete Update from Clustta Desktop. Maya and Substance 3D Painter are planned. [Creative Application Plugins](../features/plugins.md) tracks current availability.

## Example Workflow

The **Maya 3D Animation Production** template provides a starting structure for shared assets, episodes, sequences, and shots. It includes a workspace configuration and a launch hook that prepares Maya when you open a scene, helping collaborators work with consistent project paths.

The template includes a tracked `workspace.mel` and a script that opens and validates the project workspace before loading a scene. Keep that configuration available to collaborators, and review the script when Clustta asks for launch permission. You can adjust the hook in **Project Settings > Hooks**. See [DCC launch configuration](../features/integrations.md#dcc-launch-configuration) for scripts, application versions, and environments.

A team might begin with Clustta's **3D Animation** project template and a studio `.blend` or `.ma` asset template. A concept artist is assigned the character design, a model/rig artist receives that approved design as a dependency, and an animator receives the approved rig. The animator's checkpoint becomes an input for lighting and comp, with review renders and final shots collected under `Outputs`.

The Blender or Maya ignore preset can keep backup files, incremental saves, caches, and temporary renders out of the project. Approved renders should live in `Outputs` rather than the ignored cache folder.

For review handoffs, use a checkpoint tag such as *approved* and let downstream assets follow that tag. Pin a specific checkpoint when a shot needs to stay on a fixed rig or animation version. Review **Build with dependencies** before replacing local files.

Suggested collection layout; labels in brackets are asset or collection types:

```text
3D Animation/
|-- Assets/
|   \-- Hero [Character]
|       |-- concept.psd [Design]
|       |-- model.blend [Modeling]
|       |-- textures.spp [Texturing]
|       \-- rig.blend [Rigging]
|-- Shots/
|   \-- Shot-010 [Shot]
|       |-- animation.blend [Animation]
|       |-- lighting.blend [Lighting]
|       \-- composite.nk [Comp]
\-- Outputs/
    \-- Shot-010-final.mp4 [Delivery]
```

## Share Your Workflow

This example is a suggestion, not a rule. Improvements, additions, and new workflow examples are welcome in the [Clustta Discord community](https://discord.gg/NuR4uAuTZd).
