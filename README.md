# Parallel AI plugin for Claude

Connect Claude Code and Cowork to [Parallel AI](https://parallellabs.app) —
an AI employee platform for sales and marketing teams.

Once connected, Claude can work across your Parallel AI workspace with one
tool per action:

- **AI employees**: list your employees and chat with them
- **Leads**: search the people database by role and company, and enrich
  contacts with emails and phone numbers
- **Smart lists**: create and manage contact lists and run list actions
- **Sequences**: build and manage multi-step email and SMS outreach
- **Inbox and CRM**: read and answer messages, work with CRM records
- **People, tags and scheduled tasks**

The plugin bundles the Parallel AI remote MCP server and a skill that tells
Claude how to use it safely.

## Installation

From the Claude plugin directory (Claude Code):

```
/plugin install parallel-ai
```

Or add the MCP server directly:

```
claude mcp add --transport http parallel-ai https://web.parallellabs.app/api/v0/mcp/tools
```

## Authentication

On first use, Claude opens a browser window to sign in to your Parallel AI
account (OAuth 2.1 with PKCE). The issued credential is a Personal Access Key
you can view and revoke at any time under **Settings → API Keys** in the app.

Don't have an account? Sign up at [parallellabs.app](https://parallellabs.app).

## How it works

The server gives one tool per platform action, grouped by area (companies,
employees, leads, lists, sequences, inbox, CRM, people, tags, scheduled tasks
and platform guides). Each tool is marked read-only or as one that changes
data.

**Claude.ai, Claude Desktop and Grok (grok.com):** add a custom connector with
`https://web.parallellabs.app/api/v0/mcp/tools`.

## Network endpoints and credentials

- MCP server: `https://web.parallellabs.app/api/v0/mcp/tools` (streamable HTTP).
- Sign-in: OAuth with PKCE against `https://web.parallellabs.app`. The plugin
  stores no credentials and asks for no API keys.

## Support

- Documentation: available in-app, or ask Claude to browse it via the
  Documentation tools
- Issues with the plugin: open an issue on this repository

## License

MIT
