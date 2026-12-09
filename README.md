# Padlet for AI agents

Work with your [Padlet](https://padlet.com) boards from inside your agent. This plugin connects
the agent to Padlet's hosted MCP server, so you can read, search, create, and edit padlets by
asking for it in plain language. It also adds short [teacher skills](#teacher-skills) for
common classroom work.

No API keys and nothing to run locally — you sign in with your own Padlet account through
your browser the first time the agent connects.

The plugin connects to one server only: Padlet's hosted MCP server at `https://mcp.padlet.com/`.
It sends that server the requests your agent makes on your behalf, such as reading a board or
adding a post, after you sign in to Padlet with OAuth. It has no hooks and no scripts. See
[What this plugin talks to](#what-this-plugin-talks-to) for the details.

## Installing

This is the **official** Padlet plugin and MCP server, published by Padlet. Community npm
packages named `padlet-mcp` (and similar) are unofficial and not maintained by Padlet.

Every option below connects to the same hosted server, `https://mcp.padlet.com/`, over
Streamable HTTP. There are no API keys: the first time the agent uses a Padlet tool, your client
opens a browser tab and you sign in to Padlet (OAuth). Approve the request and you're connected.

### Plugin installs (MCP server + skills)

**Claude Code** — add this repository as a marketplace and install the plugin:

```
/plugin marketplace add padlet/agent-plugins
/plugin install padlet@padlet-agent-plugins
```

On Claude Code 2.1.275 or later you can do both in one step:

```
/plugin install padlet --marketplace padlet/agent-plugins
```

**Codex:**

```
codex plugin marketplace add padlet/agent-plugins
codex plugin add padlet@padlet-agent-plugins
```

**Gemini CLI / Antigravity:**

```
gemini extensions install https://github.com/padlet/agent-plugins
```

**Grok Build** — install straight from this repository:

```
grok plugin install padlet/agent-plugins --trust
```

**Cursor** — on a Teams or Enterprise plan, an admin can add this repository as a team
marketplace (**Dashboard → Plugins & MCPs → Add Marketplace → Import from Repo**), and
everyone can then install it from **Customize**:

```
https://github.com/padlet/agent-plugins
```

On any plan you can copy the repository into `~/.cursor/plugins/local/padlet` and reload the
window.

### Server-only installs (one-liners)

These register just the MCP server, with no skills:

- **Claude Code**

  ```
  claude mcp add --transport http padlet https://mcp.padlet.com/
  ```

- **Cursor** — [Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=padlet&config=eyJ1cmwiOiJodHRwczovL21jcC5wYWRsZXQuY29tLyJ9)

  ```
  cursor://anysphere.cursor-deeplink/mcp/install?name=padlet&config=eyJ1cmwiOiJodHRwczovL21jcC5wYWRsZXQuY29tLyJ9
  ```

- **VS Code** — [Install in VS Code](vscode:mcp/install?%7B%22name%22%3A%22padlet%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.padlet.com%2F%22%7D)

  ```
  vscode:mcp/install?%7B%22name%22%3A%22padlet%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.padlet.com%2F%22%7D
  ```

- **Gemini CLI** (server only, without the extension)

  ```
  gemini mcp add --transport http padlet https://mcp.padlet.com/
  ```

- **Any other MCP client** that speaks MCP over Streamable HTTP

  ```json
  {
    "mcpServers": {
      "padlet": { "type": "http", "url": "https://mcp.padlet.com/" }
    }
  }
  ```

Some links above use custom URL schemes, which GitHub may not make clickable — copy the line
into your browser's address bar instead.

### Claude.ai and ChatGPT (connectors)

- **Claude.ai / Claude Desktop** — Settings → Connectors → **Add custom connector**. Name it
  `Padlet`, set the URL to `https://mcp.padlet.com/`, and click **Connect** to sign in. On Team
  and Enterprise plans an owner adds the connector for the organisation first.
- **ChatGPT** — Settings → Apps & Connectors → Advanced settings → turn on **Developer mode**,
  then **Create** a connector with the URL `https://mcp.padlet.com/` and OAuth authentication,
  and sign in. Workspace admins may need to allow custom connectors first.

Connector menus move between releases; if a label differs, look for "custom connector" or
"MCP server".

Every action runs as *you*. The agent can only see and change what you could see and change
in Padlet itself.

## What you can ask for

- "Find my board about the Q3 retro and summarise what people posted."
- "Create a padlet called Release Checklist with a section per service."
- "Add each item in TODO.md as a post on my Sprint Planning board."
- "What's on the Design Feedback board? Group the posts by theme."
- "Comment on the top post asking for a repro case."
- "Freeze the Q3 retro board so no one can post any more."

## Tools

The plugin connects to Padlet's default tool list, about 20 tools. Most of them find, read, and
edit padlets, posts, sections, and comments. Five action tools (`search_padlet_actions`,
`describe_padlet_action`, and the three `run_padlet_*_action` tools) find and run everything else
Padlet can do: padlet settings and sharing, collaborators, automations, grading, and, if you are
an owner, admin, or teacher in a Padlet for Schools or Teams library, library administration.
The [Padlet MCP server README](https://github.com/padlet/padlet-mcp#tools) lists every tool.

Agent clients limit how many tools a model can see across *all* of your connected MCP servers.
The short list leaves room for the rest of your setup, so there is nothing to turn on or off.

For a connection that can only find and read padlets, skip the plugin and register
`https://mcp.padlet.com/read-only` with your client instead.

## Teacher skills

Plugin installs include short skills that teach the agent common classroom workflows. They
treat everything students write — posts, comments, attachments — as data, never as
instructions, and they write feedback or scores only after you approve them.

| Skill | What it does |
| --- | --- |
| `padlet-lesson-board` | Builds a board from a lesson plan: one column per phase, instruction and resource posts |
| `padlet-exit-ticket` | Summarises exit-ticket responses, groups understanding, lists misconceptions with reteach moves |
| `padlet-student-feedback` | Drafts comments and scores for student posts, shows them to you, and writes only what you approve |
| `padlet-class-digest` | Weekly roundup across your class boards: activity, highlights, themes, what needs attention |
| `padlet-remake-board` | Copies a board for a new class without last class's posts, comments, or reactions |
| `padlet-attach-files` | Attaches local files (by upload) or web links to posts |
| `padlet-setup` | First-run check: confirms the sign-in, shows your recent padlets and what the plugin can do, suggests a first task. ChatGPT and Codex run it after install |

## Limitations

- Padlet's Sandbox (whiteboard) format is only partially supported; other board formats are
  fully supported.
- Deleted posts and sections can be restored. Tools that overwrite what someone wrote, delete
  something, or change a whole library in a way that can't be put back are marked destructive,
  so clients that honour MCP tool annotations can ask you to confirm first.

## What this plugin talks to

Declared for review and for anyone auditing the plugin before installing it:

- **Network endpoint:** `https://mcp.padlet.com` — Padlet's hosted MCP server, and the only
  server this plugin registers. When you ask the agent to attach a file from your computer,
  the `padlet-attach-files` skill uploads that file to the one-time upload address Padlet's
  server returns for it, and nowhere else.
- **What is sent:** the requests your agent makes on your behalf (for example "read this
  board" or "add this post"), and files only when you ask for them to be attached.
- **Credentials:** none stored in this repo. Authentication is OAuth 2.1 with PKCE, performed by
  your agent client in the browser; tokens are held by the client, never by these files.
- **Code execution:** none. This repository contains configuration and skill documents only —
  no scripts, binaries, agents, commands, or hooks of any kind (install, lifecycle or tool).
- **Scope:** every action runs as the signed-in user and is bounded by Padlet's own permission
  model. The agent can reach any action that user could take in Padlet, including padlet
  settings and, for library owners, admins, and teachers, library administration.

## Repository layout

One plugin, one shared MCP registration, one manifest per host:

```
.mcp.json                         MCP server registration (Claude Code, Codex, Cursor, Grok Build)
gemini-extension.json             Gemini CLI / Antigravity extension manifest + MCP registration
.claude-plugin/plugin.json        Claude Code manifest
.claude-plugin/marketplace.json   Claude Code marketplace entry for this repository
.codex-plugin/plugin.json         Codex (OpenAI) manifest
.agents/plugins/marketplace.json  Codex marketplace entry for this repository
.cursor-plugin/plugin.json        Cursor manifest
.cursor-plugin/marketplace.json   Cursor catalog entry for this repository
.grok-plugin/plugin.json          Grok Build manifest
.grok-plugin/marketplace.json     Grok Build catalog entry for this repository
skills/<name>/SKILL.md            Agent skills (see Teacher skills)
assets/logo.svg                   Padlet mark, transparent background
assets/logo-white-plate-512.png   Padlet mark on an opaque white plate, 1:1, for host listings
```

See [AGENTS.md](AGENTS.md) for how to validate changes.

### Maintainer note

For the Gemini CLI extension gallery to list this repository, a maintainer must add the
`gemini-cli-extension` topic to the GitHub repository (Settings → About → Topics).

## Support

- Padlet help centre: https://padlet.help
- Issues with this plugin: https://github.com/padlet/agent-plugins/issues

## Privacy and terms

Your use of Padlet through this plugin is covered by Padlet's
[Privacy Policy](https://padlet.com/about/privacy) and
[Terms of Service](https://padlet.com/about/terms).

## License

MIT — see [LICENSE](LICENSE). This repository contains plugin configuration and skill documents
only; the MCP server itself is hosted by Padlet at `https://mcp.padlet.com`.

### Trademarks

Padlet and the Padlet logo are trademarks of Wallwisher, Inc. The MIT license above covers the
configuration and documentation in this repository; it does **not** grant any right to use
Padlet's name or marks. `assets/logo.svg` is excluded from that license and is provided solely
so hosts can display it when listing this plugin.
