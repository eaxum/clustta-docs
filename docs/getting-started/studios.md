# Studios & Collaboration

Personal projects live on your machine and can optionally sync via ClusttaCloud™ between your own computers or with a few collaborators. To work as a team, you'll want a **studio** - a team-level container with its own users, roles and project list - or a **remote project** hosted on a ClusttaCloud™ subscription.

## Studio modes

You can use Clustta in three different studio modes:

| Mode | Where it runs | Best for |
|------|---------------|----------|
| **Personal** | Your machine, with optional ClusttaCloud™ sync | Solo work, experiments, drafts |
| **Cloud** | Managed by Clustta | Studios and teams who don't want to run their own servers |
| **Dedicated** | Your own infrastructure | Studios with IP, compliance or air-gapped requirements |

Cloud and Dedicated studios both support the same features. Dedicated gives you full control of where data lives - including fully air-gapped deployments with no outbound dependency on Clustta.

## Create a studio

### Cloud studio

Cloud studios can be created from either the **desktop app** or the **web dashboard** at [app.clustta.com](https://app.clustta.com).

1. Click **Create Studio** at the top-left.
2. Enter a name and pick a ClusttaCloud™ plan.
3. Click **Create**.

The studio is provisioned on Clustta's infrastructure and ready to use immediately.

<!-- TODO: screenshot of Create Studio dialog -->

### Dedicated (self-hosted) studio

For a self-hosted ("private") studio:

1. Install and run the studio server on your own infrastructure - see [Self-hosting](./self-hosting.md) for the full deploy guide ([clustta-client](https://github.com/eaxum/clustta-client) + [clustta-studio](https://github.com/eaxum/clustta-studio)).
2. In the desktop app, choose **Studio Server** on the welcome screen (or **Add Account** in the account menu) and enter your studio server's URL.
3. Sign in with your configured local credentials or OIDC/SSO provider (fresh private servers create a default admin account `admin@email.com` / `password` - change it right away).

No ClusttaCloud™ account is required. The studio is fully self-contained and can run completely air-gapped.

## Choose project storage

When you create a project in a supported Dedicated studio, the desktop app offers three server storage modes:

- **Compact** - Keeps metadata and blobs together in the project's `.clst` archive. It is the default and a good fit when you want a self-contained project file.
- **Deflated** - Keeps metadata in `.clst` and blobs in the server's configured storage directory. Choose it when you want to separate large file data from the project database. It appears only when that directory is available.
- **Object Storage** - Will keep blobs in S3-compatible storage. This third option is coming soon, so you cannot select it yet.

Studio admins can convert an existing project between Compact and Deflated from **Studio Settings > Project Storage**. The project is unavailable during conversion, and the admin must type its name to confirm. See [Storage & Versioning](../architecture/storage.md#server-storage-modes) before choosing a mode or planning backups.

## Add collaborators to the studio

Adding someone to a studio gives them an account-level relationship with the studio (so they can be added to projects). It does **not** automatically grant access to any project.

This is done from **Studio Settings** - the small settings button at the top-left of the app, next to the studio name (works on both desktop and web).

1. Click **Studio Settings** and switch to the **Collaborators** tab.
2. Click **Add Collaborator** to open the input modal.
3. Type a user's email and press **Spacebar** or **Comma** to add it as a chip. Repeat for as many users as you want.
4. Pick a **studio role**:
   - **Admin** - Full administrative access. Can add/remove collaborators and create/delete projects.
   - **User** - Basic access. Can only see projects they've been explicitly added to.
5. Click **Add**. Users without a Clustta account will receive an invitation email.

<!-- TODO: short video of opening Studio Settings, switching to Collaborators tab, adding emails as chips, and assigning a role -->

## Add collaborators to a project

Once a user is in the studio, you can add them to specific projects (from either the desktop app or the web dashboard):

1. Open the project.
2. Click the **Settings** icon at the top-right of the browser.
3. Switch to the **Collaborators** tab > **Add Collaborator**.
4. Search by name or email and pick a **project role**.
5. Click **Add**.

You can add multiple collaborators at once by separating emails with commas.

Hosted personal projects and studios enforce the collaborator limits of their current plan. If adding collaborators exceeds the available allowance, review existing membership or choose a plan with sufficient capacity. Dedicated private servers do not use these cloud plan limits.

Each project has its own set of roles. Six defaults ship out of the box (Admin, Production Manager, Supervisor, Assistant Supervisor, Artist, Vendor). Collaborators with **Manage Roles** permission can add, remove, edit, or duplicate them, except for the fixed **Admin** role (and roles currently assigned to collaborators cannot be deleted). Granular project-management permissions require API v2, while Project-Wide Scope and Purge Trash require API v3 (project schema `2.3`). Read more in [Roles & Permissions](../features/roles-and-permissions.md).


## Switching studios

The studio switcher is the dropdown at the top-left (showing your current studio). Click it to switch between Personal, Cloud, and any Dedicated studios you have access to. Available on both the desktop app and the web dashboard.

## Working together - the day to day

Once you're set up:

1. Someone with **`create-project`** rights creates a project on the server and, where supported, chooses its storage mode.
2. Each collaborator opens the project from their app and clicks **Download Project** to clone it locally.
3. Work proceeds normally - assignments dictate who can checkpoint what; sync moves new checkpoints up and down.

For more on the collaboration mechanics, see:

- [Assignments & Statuses](../features/assignments-and-statuses.md)
- [Sync & Conflict Resolution](../features/sync-and-conflicts.md)
- [Sharing files with externals](../features/sharing.md)
