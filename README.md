# GraphCore plugins

Plugins that connect coding agents to GraphCore apps. Each plugin ships for
both Claude Code and Codex from the same directory.

| Plugin | What it does |
|---|---|
| `toast` | Connects your agent to the Toast wedding app at `toast.graphcore.dev` |
| `terminus` | Connects your agent to Terminus Painting's estimator at `terminuspainting.graphcore.dev` |
| `workspace` | Connects your agent to your workspaces and their apps at `workspace.waylink.io` |

## Install

You need `git` installed; no GitHub account is required.

### Claude Code

```
/plugin marketplace add graphcore-org/graphcore-plugins
/plugin install toast@graphcore      # or terminus@graphcore, workspace@graphcore
```

Then run `/mcp`, pick the plugin's server (`toast`, `terminus` or `workspace`) and sign in. A browser
opens the GraphCore sign-in page.

### Codex

```
codex plugin marketplace add graphcore-org/graphcore-plugins
```

Then install `toast`, `terminus` or `workspace` from the GraphCore marketplace and sign
in when prompted.

### Uploading photos from the Claude app

For an agent to upload photos to Toast or Terminus from the Claude app, `graphcore.dev`
has to be an allowed site:

1. Open **Settings** and go to **Capabilities**.
2. Under **Allowed sites**, click **Add websites**.
3. Enter `graphcore.dev` and click **Continue**.

For Workspace, which uploads documents and diagrams, add `waylink.io` the same way.

## Layout

```
.claude-plugin/marketplace.json     Claude Code marketplace
.agents/plugins/marketplace.json    Codex marketplace
plugins/<name>/
  .claude-plugin/plugin.json        Claude Code manifest
  .mcp.json                         Claude Code MCP servers
  plugin.json                       Codex manifest (Agent Plugins standard)
  mcp.json                          Codex MCP servers
  skills/<skill>/SKILL.md           skills, shared by both clients
```

Each client reads only its own files, so both sets live side by side in the
plugin directory. Skills use the same `SKILL.md` format in both clients and
are written once.

## Add a plugin

1. Create `plugins/<name>/` with the four config files and `skills/`.
2. Add an entry to both marketplace files.
3. Validate the Claude Code side:

   ```bash
   claude plugin validate ./plugins/<name>
   claude plugin validate .
   ```

4. Test locally before pushing:

   ```bash
   claude --plugin-dir ./plugins/<name>
   ```

Bump `version` in both manifests on every release; installed copies only
update when it changes.

## Sign-in

GraphCore servers use OAuth against the deployment's Keycloak realm. Claude
Code signs in with the realm's public `graphcore-mcp` client, whose only
redirect URIs are `http://localhost:8765/callback` and
`http://127.0.0.1:8765/callback`, so `.mcp.json` sets `callbackPort: 8765`.
Codex registers its own client through the realm's dynamic client
registration, which accepts loopback redirect URIs.
