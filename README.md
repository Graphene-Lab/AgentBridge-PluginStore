# AgentBridge Plugin Store

The public catalog of the agent-tool plugins that AgentBridge and AIOffice can install.
The app ships the tools everyone can use; everything listed here is installed on request, so a
niche tool costs nothing to the people who do not need it.

The catalog is one JSON file and nothing else: no server, no account, no token.

## How a host reads it

| | |
|---|---|
| File | `v1/plugins.json` (schema v1) |
| URL | `https://raw.githubusercontent.com/Graphene-Lab/AgentBridge-PluginStore/main/v1/plugins.json` |
| Client | `AIOrchestrator.ToolStore` |

`/store` prints the catalog with the installed state of each tool (`installed`, `update`,
`available`, `manual`) and its description. `/store install <name>` downloads the plugin's GitHub
Release zip into `Tools/<Tool>/` — the same payload the release updater applies, so
`PluginUpdater` keeps the tool current afterwards. The host's watcher loads the new folder within
30 seconds, and an install is refused while an agent is executing.

A plugin with no release zip carries `"install": "manual"`: the host shows the link to its
repository instead of downloading (OdooTool ships through its own installer).

## Entry format

```json
{
  "name": "MyTool",
  "packageId": "Graphene.MyTool",
  "description": "One line: the work the agent does with it.",
  "repo": "Graphene-Lab/MyTool",
  "category": "documents",
  "license": "AGPL-3.0",
  "version": "1.26.12.03"
}
```

| Field | Required | Meaning |
|---|---|---|
| `name` | yes | Tool name; the repo name and the folder created under `Tools/<Tool>/` |
| `packageId` | yes | NuGet identity (`Graphene.<Tool>`), matching the assembly metadata |
| `description` | yes | One line, in the language of the tool's README |
| `repo` | yes | Public repository as `owner/name` |
| `category` | no | Grouping for the catalog (documents, office, cad, erp, legal, …) |
| `license` | no | The plugin's own license, as written in its repo |
| `version` | yes | Release tag **without `v`**, written raw: `1.26.12.03` |
| `install` | no | `release-zip` (default) or `manual` |
| `zip` | no | Explicit download URL; derived from `repo`, `name` and `version` when absent |
| `sha256` | no | When present, the host verifies the download before extracting |
| `minHostVersion` | no | Minimum host version, when the plugin needs one |

The download URL is
`https://github.com/<repo>/releases/download/v<version>/<name>-<version>.zip` — the standard
asset produced by the plugins' `plugin-release.yml`.

## Adding or updating a tool

1. Release the plugin (tag `v1.yy.MM.dd`; `plugin-release.yml` builds `<Tool>-<version>.zip`).
2. Add or edit its entry in `v1/plugins.json` — keep the list sorted by `name`.
3. Open a pull request. The version must match an existing release tag.

Rules that keep the catalog usable:

- **The plugin repo is public.** The host downloads anonymously; a private repo cannot be
  installed this way.
- **`version` is raw.** `Version.ToString()` drops the leading zeros, and the asset name keeps
  them: `1.26.12.03` is correct, `1.26.12.3` is a 404.
- **Update the version on every release.** A stale entry makes the host offer an update that
  does not exist.
- **No secrets, no private URLs.** The file is public and cached by CDNs.
- **Bump `schemaVersion` only for a breaking change**, and add the new file under a new `vN/`
  directory; hosts keep reading the version they understand.

## License

This catalog is data. Each plugin keeps its own license (the `license` field), and installing one
downloads and runs code from that plugin's repository — read that license before installing.
