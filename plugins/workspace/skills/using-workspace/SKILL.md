---
name: using-workspace
description: How the Workspace app at workspace.waylink.io works and how to use it through the workspace MCP server. Use when the user works with their workspaces, the windows open on a workspace's canvas, or the apps inside it, such as Stacks documents and folders, Tracks projects, work items and artifacts, or Diagrams.
---

# Using Workspace

Workspace is a canvas that brings apps together. A person signs in at `https://workspace.waylink.io`
and has one or more workspaces there. Each one shows a chosen set of apps and the windows open on its
canvas. The apps include Stacks (documents in folders), Tracks (projects, work items and artifacts to
review) and Diagrams (Mermaid diagrams). You reach all of it through the `workspace` MCP server.

## Connecting

Call `open("/")`. If the `workspace` tools are missing, or the call fails as unauthenticated, the user
has to sign in; you can't do it for them:

- **Claude Code:** run `/mcp`, pick the `workspace` server, and choose Authenticate.
- **Codex:** run `codex mcp login workspace` in a terminal.
- **Claude on the web or the Claude app:** add a custom connector with the URL
  `https://workspace.waylink.io/mcp` under Settings → Connectors, then connect it.

A browser opens the sign-in page. Ask the user to tell you when they're done, then call `open("/")`
again. The tools act as the person who signed in.

## Three tools

- `open(at)` reads a place. Each place is a page: what it shows, links to other places, a `version`,
  and its **Tools**.
- `call(at, tool, params)` runs a tool listed at that place. Call a tool at the place that lists it.
  Pass the `version` you last read as `seen_version`, so a write based on out-of-date content is
  refused rather than applied. If it is refused, open the place again and decide again.
- `find(type, predicate)` lists entities of a type, optionally filtered by field equality.

The places are the reference. They say what each tool takes and does. Read a place before acting on it,
and trust it over anything you remember, including this skill.

## Finding your way

- **`/`** lists the user's workspaces, then every app's address (such as `/stacks`, `/tracks`,
  `/diagrams`), then any other deployments Workspace connects to. Start there rather than guessing an
  address.
- **A workspace** (its id) lists its apps, its shortcuts and its open windows, and shows the content
  of the focused window in full. When the user says "this" or "what I have open", they usually mean
  the focused window: open the workspace first.
- **A window** shows what it holds. `open_window` on a workspace opens a new one, and a window's own
  tools navigate, move, focus or close it. The user sees these changes on their canvas.
- **An app's home** (for example `/tracks`) lists what the user owns and what is shared with them, and
  has the tool that creates a new one. Each item opens as a place of its own by its id.
- **Another deployment** that Workspace connects to is mounted at `/c/<backend id>`. `open` and `call`
  reach its places the same way, and `find` takes `at="/c/<backend id>"` to search there.

## Files and pictures

Some tools say they run from a shell, such as Stacks' `upload_document` or Diagrams' `look`. They return
a short-lived token, and the tool's description gives the exact request to make with it. Use them for
files on disk, so their contents don't pass through the conversation. Without a shell, the user can do it
in the web app. In the Claude app, `waylink.io` has to be an allowed site (Settings → Capabilities →
Allowed sites).

## The web app

Every place has a `web:` link that opens the same thing in the web app at `https://workspace.waylink.io`.
Give it to the user when they would rather do something there, or when it can only be done there.
