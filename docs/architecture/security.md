# Security

Protecting your intellectual property is one of the most important responsibilities Clustta takes on. This page lays out the controls and design choices that protect your data - at rest, on the wire, and in collaboration.

## How Clustta protects your work

Clustta's security model rests on three pillars:

1. **Architecture choices** that minimize trust required of any single component.
2. **Access controls** that gate operations and visibility to exactly who needs them.
3. **Operational practices** for the Clustta-managed cloud and self-host deployments.

## Architecture choices

### Local-first, no cloud requirement

Clustta is **fully functional offline**. Personal mode and Dedicated self-hosted studios don't require any outbound connection to Clustta's services.

- **Personal projects** never leave your machine.
- **Self-hosted studios in Private mode** have zero outbound dependency on Clustta. Air-gapped, behind a firewall, on a private LAN - all supported.
- **Cloud and cloud-connected modes** opt in to using Clustta's services. For ClusttaCloud™ studios, file *contents* live in Clustta's managed Cloudflare R2 infrastructure; Clustta's global server handles identity, billing and routing. Cloud-connected self-hosted studios authenticate via Clustta but keep project data on their own server. A selectable Object Storage mode for S3-compatible storage is coming soon.

If Clustta vanished tomorrow, every collaborator would still have a complete working copy of every project they've cloned.

### Open source, auditable

Both the [client](https://github.com/eaxum/clustta-client) and [studio server](https://github.com/eaxum/clustta-studio) are AGPL v3. You can read every line of code that touches your data. For studios with compliance or contractual review requirements, this is decisive.

### Portable project databases

Every project has a portable `.clst` SQLite metadata database. In Compact mode, that archive also contains all file chunks. In Deflated mode, chunks live in the studio's configured storage directory; the database and blobs must be managed together. Object Storage will be the third mode and is coming soon.

- **Easy to back up and verify** - Compact projects are one-file backups; Deflated projects use a well-defined database-and-blob set.
- **Easy to inspect** - open in any SQLite browser to confirm what's actually stored.
- **Easy to manage** - the selected storage mode makes the location of metadata and blobs explicit.

### Content-addressed storage

Every chunk is identified by SHA-256 hash. This gives you:

- **Tamper detection** - A corrupted or modified chunk fails its hash check on read.
- **Integrity guarantees** - Reconstructed files are verified against the recorded hash before being returned to the user.
- **Predictable identity** - The same content always produces the same chunk; no hidden mutations.

### Extension sandboxing

Installed `.clx` integration extensions run inside an isolated `--extension-host` subprocess with a 128 MiB memory limit and an embedded Goja JavaScript runtime rather than the main Clustta Desktop process:

- **Core-owned credentials** - Authentication (`token`, `password`, `oidc`) and OIDC token refresh execute natively in Clustta Desktop; raw credentials and access tokens are never passed to extension JavaScript.
- **Brokered network access** - Outbound requests and redirects pass through a native HTTP broker that injects auth headers and enforces manifest-declared `networkHosts`.
- **Capability and file gating** - Handlers require matching declared `capabilities`, and file uploads are restricted to explicitly authorized `allowedFiles` paths.

See [Extensions](../features/extensions.md) for the extension model and manifest contract.

## Access controls

### Authentication

Two supported modes:

- **Cloud-connected** - Users sign in with their Clustta account (email/password or Google, Microsoft, or Apple SSO). The global server issues a session token; the studio server validates it. Sessions are scoped per studio.
- **Private mode** - The studio server holds its own user database and optional OIDC/SSO configuration. No outbound auth dependency on Clustta. Suitable for air-gapped deployments.

Sessions are stored client-side in the **OS keyring** (Windows Credential Manager, macOS Keychain, Linux Secret Service) - not in plaintext config files.

### Per-project authorization

Adding a user to a studio does *not* grant access to any project. Each project explicitly lists its collaborators with per-project roles. Studio admins can create/delete projects; project membership is separate.

### Roles & permissions

Project access uses a granular, customizable role system. Permissions are independently toggle-able for:

- Viewing, creating, updating, deleting collections and assets
- Creating, deleting, reverting checkpoints
- Assigning and unassigning tasks
- Changing statuses
- Managing dependencies, templates, workflows
- Managing users and roles

The Admin role is fixed and cannot be deleted (always at least one Admin per project).

See [Roles & Permissions](../features/roles-and-permissions.md) for the full breakdown.

### Visibility ≠ permissions

Clustta separates *what you can see* from *what you can do*:

- **What you can see** is gated by **assignment**, **Shared collections**, and the **Project-Wide Scope** role permission. Unless a role has Project-Wide Scope enabled (default for Admin and Production Manager), you only see content assigned to you (recursively, through dependencies) or in collections marked as Shared. (Shared collections are still labelled `Library` in the underlying database.)
- **What you can do** with what you can see is gated by **role permissions**.

- **What you can do** with what you can see is gated by **role permissions**. For roles without Project-Wide Scope, selective sync enforces visibility rules at the bandwidth level too.

### Single ownership for tasks

Only one user is assigned to a Task at a time, and only the assignee can create checkpoints on it. This eliminates concurrent-edit races and produces a clean audit trail (every checkpoint has exactly one author).

## Transport security

### TLS everywhere in production

All client ↔ server communication should run over **HTTPS / TLS**. The self-host Traefik Compose template provides Let's Encrypt directives you can uncomment and configure for your domain.

For self-hosted standalone deployments without Traefik, run a TLS-terminating reverse proxy (nginx, Caddy) in front. Production studio servers should never accept plaintext HTTP from the public internet.

### Object storage transport

For Cloud studios, chunk uploads and downloads use **presigned URLs** to Cloudflare R2. Properties:

- URLs are scoped to one operation (upload or download) and one chunk.
- URLs have short expiry windows (typically minutes).
- Direct client ↔ R2 transfer means the studio server never proxies file contents - reducing both attack surface and bandwidth bottlenecks.

### Share links

Shareable download links use **opaque, unguessable tokens** (long random strings). They:

- Cannot be brute-forced.
- Are revocable at any time from the project shares panel.
- Can be configured with an expiry window.
- Are gated by the studio server, not exposed directly from object storage.

Treat share links as you would treat passwords: don't post them in public channels.

## Data at rest

### Local

- The local `.clst` SQLite file lives in your user data directory.
- Working files live in the user-chosen working folder - these are regular files Clustta tracks but doesn't encrypt (your DCC tool needs to read them).
- Sessions and credentials live in the OS keyring.

If your local disk is encrypted (FileVault, BitLocker, LUKS), all of this is encrypted at rest. We strongly recommend full-disk encryption for any device storing studio work.

### Server (self-hosted)

- Project `.clst` files live in the configured projects directory on the host.
- Deflated project blobs live in the configured storage directory. Back up that directory with the project databases.
- Compact projects keep their blobs inside their `.clst` files.
- The third mode, Object Storage, is coming soon.
- Backup is **your responsibility** - `rsync`, `restic`, snapshots, etc.
- Encryption at rest depends on the host's disk configuration. For client work, encrypted volumes are recommended.

### Server (cloud)

- Project metadata lives in databases managed by Clustta. Access is gated by the application layer and infrastructure controls.
- Project chunks live in Cloudflare R2 buckets, encrypted at rest by R2.
- Identity and billing data is keyed by UUIDs to minimize information leakage in any individual record.

## Operational practices (ClusttaCloud™)

For studios using Clustta's managed cloud:

- **Internal access is restricted.** Clustta employees don't routinely access customer data. Operational access is limited to incident response and explicitly logged.
- **Authentication is via the global server only.** Studio admins manage their own user roster; Clustta doesn't add or remove users without authorization.
- **Backups** of studio projects are run on a regular schedule. Exact retention can be confirmed for studio-tier customers under DPA.
- **Incidents** are responded to per a documented incident response process. Customers are notified directly when their data is affected.

For full, contractually-binding terms, refer to your studio's customer agreement.

## What you should do

Recommendations for studios using Clustta:

1. **Enable full-disk encryption** on every device with project files. This is the single biggest improvement to your data-at-rest posture.
2. **Run TLS** on any self-hosted studio server reachable from outside your LAN. With the Traefik Compose template, uncomment the Let's Encrypt / TLS directives for your domain and disable the insecure Traefik dashboard before exposing it publicly.
3. **Review project roles** periodically. Strip unnecessary permissions; rotate Admin access when team composition changes.
4. **Use short share-link expiries** for client previews. Revoke after delivery.
5. **Back up `.clst` files** on a schedule. They're single files; backup tooling is straightforward.
6. **Self-host in Private mode** for IP-sensitive client work that contractually requires on-prem storage.
7. **Use the Ollama-backed AI agent** if you want zero cloud exposure for project metadata.

## Reporting security issues

If you find a security issue in Clustta, please report it privately rather than filing a public GitHub issue. Email security disclosures to **security@eaxum.com** or use GitHub's private vulnerability disclosure on the relevant repo.

We aim to acknowledge reports within two business days and ship fixes for confirmed issues as quickly as practical.
