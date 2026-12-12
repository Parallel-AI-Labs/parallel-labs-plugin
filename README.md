# Parallel AI plugin for Claude

Connect Claude Code and Cowork to [Parallel AI](https://parallellabs.app) —
an AI employee platform for sales and marketing teams.

Once connected, Claude can work across your Parallel AI workspace:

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
claude mcp add --transport http parallel-ai https://web.parallellabs.app/api/v0/mcp
```

## Authentication

On first use, Claude opens a browser window to sign in to your Parallel AI
account (OAuth 2.1 with PKCE). The issued credential is a Personal Access Key
you can view and revoke at any time under **Settings → API Keys** in the app.

Don't have an account? Sign up at [parallellabs.app](https://parallellabs.app).

## How it works

The server keeps its tool list small. Claude lists your companies
(`platform_list_companies`), browses the available actions by area
(`platform_list_capabilities`), reads an action's parameters
(`platform_get_action_details`) and then runs it in your account
(`platform_execute_action`). A second set of tools (`COMPOSIO_*`) reaches the
other apps you've connected to Parallel AI.

What the tools can do: read and change your Parallel AI data, send emails and
SMS, publish content, delete records, buy domains and change who has access to
a company. Claude asks before sending, publishing or deleting.

**Claude.ai, Claude Desktop and Grok (grok.com):** add a custom connector with
`https://web.parallellabs.app/api/v0/mcp`.

## Network endpoints and credentials

- MCP server: `https://web.parallellabs.app/api/v0/mcp` (streamable HTTP).
- Sign-in: OAuth with PKCE against `https://web.parallellabs.app`. The plugin
  stores no credentials and asks for no API keys.

## Support

- Documentation: available in-app, or ask Claude to browse it via the
  Documentation tools
- Issues with the plugin: open an issue on this repository

## License

MIT
