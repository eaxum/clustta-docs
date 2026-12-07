# Sharing

Sometimes you need to send a file to someone outside the project - a client reviewing a render, a vendor receiving a deliverable, a collaborator who isn't on Clustta. **Shareable download links** make this safe and simple, without giving up any control.

Think of it as a WeTransfer link - but tied to a specific checkpoint, time-limited, and revocable.

## How it works

1. Pick a synced checkpoint of an asset in a Cloud-hosted (ClusttaCloud) studio.
2. Enter a required label, choose an expiry duration, and generate a download link.
3. Send the link to anyone - they download the file in their browser.
4. Once the expiry passes, the link stops working.

The recipient does **not** need a Clustta account, doesn't need to install anything, and never sees any other part of your project.

## Requirements

Shareable download links are supported on **Cloud-hosted (ClusttaCloud) studios** only (not self-hosted/private studio servers). Creating a link requires:

- A ClusttaCloud account and a studio plan that includes share links.
- **Manage Share Links** permission in the project.
- A checkpoint that has already been synced to the studio.

## Creating a share link

1. Select an asset.
2. Open the checkpoint history in the details pane.
3. Click the share icon on the synced checkpoint you want to share.
4. Enter a **Label** (required) and choose an expiry duration: **1 day**, **3 days**, **7 days** (default), or **30 days**.
5. Generate and copy the URL.

<!-- TODO: screenshot of Create Share Link dialog -->

The link points to `https://app.clustta.com/share/{token}`. When opened, the recipient sees a simple download page with the project name, label, file count, total size, expiry date, and a download button.

## What's on the other end

When someone opens the link they get:

- The project name and share label
- The file name(s), file count, and total size
- The expiry date
- A download button

That's it. No project tree, no other assets, and no way to navigate the rest of your studio.

## Managing share links

In-app management for listing active share links, viewing download stats, extending expiries, or revoking links from Project Settings is not available in the desktop UI yet. Choose an appropriate expiry (1 to 30 days) when creating each link.

## Security notes

- Links are **opaque, unguessable URLs** (long random tokens). They can't be brute-forced.
- Links carry **no authentication context** beyond the token - possession of the URL is access. Treat them like passwords; don't paste them in public channels.
- Set short expiries by default for sensitive client reviews or vendor handoffs.
- Share links are always served over **HTTPS**.

See [Architecture / Security](../architecture/security.md) for the full transport security picture.

## Use cases

- **Client review** - Drop a checkpoint of a render, share the link to the client, set 7-day expiry. They review, give notes, you revoke after.
- **Vendor handoff** - Outsourcing a piece of work to a non-Clustta vendor. Share the source files. They send finals back via your normal IO process.
- **Quick handoff to non-team-member** - A producer needs a file urgently for a meeting. Faster than onboarding them.
- **External reviewer who doesn't need an account** - Share each WFA checkpoint as it lands.

## What share links are not

- They are **not** a substitute for a project collaborator. If someone needs ongoing access or to upload back, add them to the project.
- They are **not** end-to-end encrypted. Treat them as you would any sensitive download URL.
- They **don't** support live updates. Each link is for one specific checkpoint of one specific asset. New work needs a new link.
