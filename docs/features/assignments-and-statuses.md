# Assignments & Statuses

Assignments tell Clustta who owns a task. Statuses tell everyone where each task stands. Together they make production tracking visual, contention-free, and easy to manage.

## Assignments

### How they work

- **Task assets** have **at most one assignee** at any time. Assigning a Resource asset automatically converts it to a Task.
- **Collections** on remote projects also support **multiple assignees**, granting scoped access over the collection and its nested items for roles without project-wide scope.
- When an asset is assigned, **only the assignee** can create checkpoints on it. We call this a **soft lock**. Unassigned tasks can be checkpointed by any collaborator with Create Checkpoint permission and access to that scope.
- Single task ownership eliminates the entire category of "two artists worked on the same file in parallel" merge conflicts.

When you assign a task to a user, they get:

- The task itself, downloadable to their machine
- Every asset and collection the task **depends on**, recursively (see [Dependencies](./dependencies.md))
- Permission to checkpoint the task

### Assigning

Three ways:

- **From the asset itself** - Click the assignee avatar or assignment quick action on an asset row or card.
- **From the details pane** - Pick the assignee from the dropdown.
- **From the Kanban board** - Click the assignee slot on the card.

You'll see suggestions of project collaborators as you type.

### Reassigning

Just pick a different person. The previous assignee loses checkpoint rights but keeps the local files (no destructive cleanup happens behind their back).

### Unassigning

Click the assignee > **Unassign**. The task becomes unowned again, so any collaborator with Create Checkpoint permission and access to its scope can checkpoint it (or it can be assigned to another artist).

## Statuses

Each Task has a status that reflects where it is in the production pipeline.

### Built-in statuses

Clustta ships with six statuses:

| Status | Meaning | Typical next step |
|--------|---------|-------------------|
| **Todo** | Identified but not started | Move to Ready or WIP |
| **Ready** | Prepared and ready to pick up | Pick it up, set to WIP |
| **WIP** | Work in progress | Checkpoint regularly; set to WFA when ready for review |
| **WFA** | Waiting for approval (review) | Supervisor reviews; sets to Done or Retake |
| **Retake** | Sent back with notes | Address notes, set back to WIP |
| **Done** | Approved and complete | - |

Custom status names, colors, and short labels are on the roadmap.

### Setting status

- **From the asset row** - Click the status pill.
- **From the Kanban board** - Drag the card between columns.
- **At checkpoint time** - The Create Checkpoint dialog includes a status picker that updates the asset's current status alongside creating the checkpoint (for example, checkpointing and moving from WIP to WFA in one step).

<!-- TODO: screenshot of status pill / Kanban drag -->

## Kanban view

Switch the browser to **Kanban view** to see assets grouped into status columns. This is the producer's view:

- See at a glance how much work is in WIP, WFA, etc.
- Drag cards between columns to update status.
- Filter by assignee to see one artist's queue, or by tag/type to focus on a part of the project.

<!-- TODO: screenshot of Kanban board -->

## Filtering & queues

Useful built-in workspace tabs and filters:

- **Project** - everything visible to you in the project
- **My Tasks** - tasks assigned to you
- **Assignee filter** - filter by specific collaborators, **Is Assigned**, or **Is Not Assigned**

Combine with type/tag filters to slice however you need.

## Checkpoint comments and status updates

Checkpoints record their author, timestamp, comment, tags, and optional preview attachments, while status lives on the asset itself. Setting a status in the Create Checkpoint dialog updates the asset's current status, so pairing descriptive checkpoint comments (such as "Submitted for WFA review" or "Addressed retake notes") with status updates gives your team a clear production trail.

## Quick reference

| Action | How |
|--------|-----|
| Assign | Click avatar slot on asset, pick user |
| Unassign | Click assignee → Unassign |
| Change status | Click status pill or drag on Kanban |
| See your tasks | Switch to **My Tasks** tab |
| See unassigned work | Filter assignee → Unassigned |
