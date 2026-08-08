---
name: parallel-ai
description: How to work with the Parallel AI platform tools — discovering capabilities, executing actions, generating and enriching leads, running outreach sequences, and chatting with AI employees. Use whenever the user asks to do something in Parallel AI (leads, lists, sequences, campaigns, employees, content, SEO).
---

# Working with Parallel AI

The Parallel AI MCP server exposes the entire platform API through four
meta-tools plus any third-party app tools the user has connected (Gmail,
Slack, etc.).

## The core workflow

Almost every task follows the same discovery pattern:

1. **`platform_list_companies`** — call this first. Every other action needs a
   `companyId`, and users may belong to several companies.
2. **`platform_list_capabilities`** — browse or search the API surface. Filter
   by `category` (Agents, Sequences, Lists, Leads, Documents, Employees,
   Marketing Campaigns, SEO, Monitors, Images, Video, ...) or pass a free-text
   `query`.
3. **`platform_get_action_details`** — fetch the full parameter spec for an
   `operationId` before executing it. Do not guess request bodies.
4. **`platform_execute_action`** — execute the action with `operationId`,
   `companyId`, and any `pathParams` / `queryParams` / `body`.

## Common tasks

**Chat with an AI employee** ("ask Sarah about X"):
list companies → `employees_listEmployeesApi` to find the employee id →
`employees_chatEmployee` with `{"employeeId": ..., "message": ...}`.

**Generate or enrich leads**: start with `leads_listFieldOptions`
(`describe=true`) to learn the filter surface — never guess enum values.
Use `leads_searchSegments` for premade intent segments, `leads_generateLeads`
to fetch, `leads_enrichContact` for full contact details, and
`leads_importLeadsToList` to save results into an existing smart list
(create one first with `lists_saveList`). Lead calls cost data credits —
check `totalAvailable` before importing.

**Outreach**: sequences (email/SMS multi-step) live under the Sequences
category; one-shot email blasts under Marketing Campaigns; smart lists of
contacts under Lists.

**Read the docs**: the Documentation category has browse/search/read tools
for the platform's own documentation when you need deeper feature context.

## Notes

- Costs: some lead/SEO actions consume credits and report their cost in the
  response. Mention costs to the user before large imports.
- List/table endpoints are paginated — pass `page`/`pageSize` rather than
  fetching everything.
- If an action fails with a missing-connection error for a third-party tool,
  the user needs to connect that app in the platform's Integrations settings.
