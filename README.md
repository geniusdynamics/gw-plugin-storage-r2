# plugin-storage-r2

Cloudflare R2: a [Gen Workspace](https://github.com/geniusdynamics/gen-workspace) plugin.

For builds that use the verified Workspace source lock, select `storage-r2` in `mailflare.config.json` at the version in that build's lock. Example for a build that locks 1.0.2:

```json
{ "plugins": { "storage-r2": "1.0.2" } }
```

The [Gen Workspace Extensions catalog](https://github.com/geniusdynamics/gen-workspace-extensions) lists the reviewed source commit. Older tag-based builds still use their configured release sources; these snapshots have no release tags.

This source uses the private, host-provided `@genius/workspace-plugin-sdk`. Build it with a Gen Workspace checkout that supports that name. Older hosts that only resolve `@mailflare/plugin-sdk` need a compatible earlier snapshot. The SDK is bundled with the host.

Develop in this repository. For integration tests, use an isolated Gen Workspace checkout with a reviewed source lock matching the candidate commit and tree; a clone at `extensions/plugin-storage-r2` cannot override a locked starter.
