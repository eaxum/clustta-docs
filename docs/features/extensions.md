---
outline: [2, 3]
---

# Extensions

Clustta extensions are `.clx` packages that connect Clustta Desktop to external production trackers and pipeline platforms through a provider-neutral integration contract.

Clustta does not ship built-in extensions. Install extensions such as AYON or Kitsu in Clustta Desktop from [clustta.com/plugins-extensions-integrations](https://clustta.com/plugins-extensions-integrations).

Extensions are distinct from creative-application **Plugins**:

- **Extensions (`.clx`)** run inside Clustta Desktop's isolated extension host to sync projects, hierarchies, tasks, statuses, and previews with external production tools.
- **Plugins** run inside creative applications (such as Blender, Photoshop, or Nuke) and talk to Clustta Desktop over the local [DCC Bridge](./dcc-bridge.md).

## Managing extensions

In Clustta Desktop, extensions are managed from **Settings > Connections > Integrations**:

1. Download the `.clx` package from [clustta.com/plugins-extensions-integrations](https://clustta.com/plugins-extensions-integrations) (or select it directly).
2. Install the `.clx` archive. Clustta validates the package manifest, entrypoint, and limits before extracting it.
3. Enable the extension to make it available for authentication and project linking.
4. Update or replace an extension to install a newer version, or disable and uninstall it when no longer needed.

An extension must be disabled before it can be uninstalled.

## How extensions work

### Provider-neutral contract

Clustta's integration service interacts with every installed extension through the same stateless contract. Whether you connect AYON, Kitsu, or another tracker, Clustta uses the same workflow for:

- Connecting an account and validating credentials.
- Discovering remote projects, folder hierarchies, tasks, types, and statuses.
- Previewing and importing mapped collections and assets into a Clustta project.
- Pushing status changes and checkpoint previews back to the external tool.
- Resolving deep links to open mapped items in the external platform.

### Core-owned authentication

Authentication is declared in `manifest.json` and executed natively by Clustta Desktop, never by extension JavaScript. Supported modes include:

- **`token`** - API key or personal access token validated against a declared endpoint.
- **`password`** - Username/email and password login exchange returning session tokens and user identity fields.
- **`oidc`** - Browser-based OpenID Connect login with PKCE and native refresh-token rotation.
- **`oauth2` / `none`** - OAuth2 or unauthenticated endpoints.

Credentials and access tokens are stored in Clustta's credential store and injected by the native HTTP broker. Extension scripts never read raw passwords, API keys, or OIDC tokens.

### Sandboxed execution

Each extension call runs inside an isolated `--extension-host` subprocess rather than the main Clustta Desktop process:

- **Process and memory isolation**: The host runs with a 128 MiB memory limit and an embedded Goja JavaScript runtime. Each invocation has an execution timeout and exits after returning its result.
- **Native HTTP broker**: Extension JavaScript has no direct network or filesystem access. All requests pass through `clustta.http`, `clustta.upload`, or `clustta.uploadRaw`, which inject the configured authentication header and scheme natively.
- **Host allowlisting**: Outbound requests and redirects are restricted to origins declared in `networkHosts` (such as `$apiUrl` or explicit `https://` origins).
- **Capability gating**: Extension handlers can only run if their corresponding capability is declared in `manifest.json`.
- **Upload path allowlisting**: File uploads are restricted to the exact file paths explicitly authorized for that operation (`allowedFiles`).

## Capabilities

Integration API v1 gates extension methods and features through declared capabilities in `manifest.json`:

| Capability | Handler method | Purpose |
| --- | --- | --- |
| `projects.read` | `getProjects` | List external projects available for linking |
| `hierarchy.read` | `getProjectCollections` | Read folders, episodes, sequences, shots, or other hierarchy containers |
| `tasks.read` | `getProjectAssets` | Read external tasks/work items and their statuses and assignees |
| `types.read` | `getCollectionTypes`, `getAssetTypes` | Discover container and task/asset types for mapping |
| `statuses.read` | `getTaskStatuses` | Discover remote task statuses for status mapping |
| `task.status.write` | `updateAssetStatus` | Push mapped Clustta status changes back to the external entity |
| `task.comment.write` | - | Allow forwarding checkpoint comments alongside status/preview updates |
| `preview.upload` | `uploadPreview` | Upload checkpoint preview media with progress reporting |
| `entity-url.read` | `getExternalEntityURL` | Resolve a browser deep link to the external task or entity |

## Declarative mapping

An extension manifest declares how external entities map into Clustta's collection tree and asset templates under `mapping`:

- **`presets` and `defaultPreset`**: Default directory templates (for example, Asset and Shot path templates) that users can select or customize in **Directory Mapping**.
- **`defaultStyle`**: Default casing/formatting style for generated path segments (`lowercase`, `uppercase`, `capitalize`, or `kebab-case`).
- **`placeholders`**: Supported template tokens (such as `<Episode>`, `<Sequence>`, `<Shot>`, `<Asset>`, `<AssetType>`, `<OutputName>`, and `<TemplateExtension>`) with sample values for UI previews.
- **`capabilities`**: UI flags (`directoryMapping`, `taskOutputs`, `statusMapping`, `assetTemplates`) that control which mapping sections and modals appear in Project Settings.

## Build an extension

A `.clx` package is a standard ZIP archive with the `.clx` suffix containing:

- `manifest.json` at the archive root (`schemaVersion: 1`, `integrationApiVersion: 1`).
- A package-relative `.js` entrypoint referenced by `entrypoint`.
- Optional icon file (`.svg`, `.png`, or `.webp`) referenced by `icon`.

### Minimal manifest structure

```json
{
  "schemaVersion": 1,
  "id": "example-tracker",
  "name": "Example Tracker",
  "version": "1.0.0",
  "minimumClusttaVersion": "0.4.43",
  "entrypoint": "main.js",
  "integrationApiVersion": 1,
  "description": "Connect Clustta to Example Tracker",
  "icon": "assets/icon.svg",
  "capabilities": [
    "projects.read",
    "hierarchy.read",
    "tasks.read",
    "types.read",
    "statuses.read"
  ],
  "networkHosts": ["$apiUrl"],
  "authentication": {
    "type": "token",
    "header": "Authorization",
    "scheme": "Bearer",
    "validation": {
      "method": "GET",
      "path": "/api/me"
    }
  },
  "mapping": {
    "defaultPreset": "default",
    "defaultStyle": "lowercase",
    "presets": [
      {
        "id": "default",
        "name": "Default",
        "templates": [
          {
            "id": "asset",
            "name": "Assets",
            "entityType": "asset",
            "template": "Assets/<Asset>/<OutputName><TemplateExtension>"
          }
        ]
      }
    ],
    "placeholders": [
      { "key": "<Asset>", "label": "Asset", "entityType": "asset", "sample": "hero" },
      { "key": "<OutputName>", "label": "OutputName", "sample": "hero-modeling" },
      { "key": "<TemplateExtension>", "label": "TemplateExtension", "sample": ".ext" }
    ],
    "capabilities": {
      "directoryMapping": true,
      "taskOutputs": true,
      "statusMapping": true,
      "assetTemplates": true
    }
  }
}
```

### JavaScript entrypoint SDK

The entrypoint runs inside Goja and must call `clustta.register(...)` once with synchronous handler functions (promises are not supported in Integration API v1):

- `clustta.register(handlers)` - Registers the extension's handler map (`getProjects`, `getProjectCollections`, `getProjectAssets`, etc.).
- `clustta.http({ method, path, body, headers })` - Sends an authenticated HTTP request through the native broker and returns `{ status, body, headers }`.
- `clustta.upload({ method, path, filePath, fieldName, fields, headers })` - Uploads an allowed file as multipart form data (requires `preview.upload`).
- `clustta.uploadRaw({ method, path, filePath, contentType, headers, skipAuthentication })` - Uploads an allowed file as a raw request body (requires `preview.upload`).
- `clustta.hasCapability(capability)` - Checks whether a capability is declared in `manifest.json`.
- `clustta.sleep(ms)` - Pauses execution for up to 2000 ms (for polling or retry backoff).

Browse available extensions and plugins at [clustta.com/plugins-extensions-integrations](https://clustta.com/plugins-extensions-integrations).
