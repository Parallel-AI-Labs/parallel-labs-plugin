# Parallel AI plugin for Claude

Connect Claude Code and Cowork to [Parallel AI](https://parallellabs.app) —
an AI employee platform for sales and marketing teams.

Once connected, Claude can work across your whole Parallel AI workspace:

- **AI employees** — list your configured employees and chat with them
- **Leads** — generate leads from firmographic/intent filters and enrich
  contacts (emails, phones, ~75 fields)
- **Smart lists** — create and manage contact lists, run table actions
- **Sequences** — build and manage multi-step email/SMS outreach sequences
- **Marketing campaigns** — one-shot email campaigns with open/click tracking
- **Content & SEO** — content generation, keyword research, domain analysis
- **Monitors** — keyword tracking across Reddit, Hacker News, LinkedIn, X, Quora
- **Images & video** — AI image and video generation
- **Documents & memories** — knowledge base and AI personalization
- …plus your connected third-party apps (Gmail, Slack, and other integrations)

The plugin bundles the Parallel AI remote MCP server and a skill that teaches
Claude the platform's discovery workflow.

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

The MCP server exposes four meta-tools that cover the entire platform API:

| Tool | Purpose |
| --- | --- |
| `platform_list_companies` | List the companies/workspaces you can access |
| `platform_list_capabilities` | Browse or search available actions by category |
| `platform_get_action_details` | Get the full parameter spec for an action |
| `platform_execute_action` | Execute the action |

plus your connected app tools (Gmail, Slack, …) when you've linked them in
the platform.

## Support

- Documentation: available in-app, or ask Claude to browse it via the
  Documentation tools
- Issues with the plugin: open an issue on this repository

## License

MIT
