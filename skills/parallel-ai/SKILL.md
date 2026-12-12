---
name: parallel-ai
description: How to work with the Parallel AI tools — picking the company, finding and checking an action before running it, and chaining leads, smart lists, sequences, inbox, CRM and AI employees. Use whenever the user asks to do something in Parallel AI.
---

# Working with Parallel AI

The Parallel AI server keeps a small tool list. Platform work goes through four
tools:

1. `platform_list_companies`: the companies the user belongs to. Every action
   takes a `companyId`; ask which company if it isn't clear.
2. `platform_list_capabilities`: the available actions, grouped by area
   (employees, leads, lists, sequences, inbox, CRM, people, tags, scheduled
   tasks, guides).
3. `platform_get_action_details`: an action's parameters. Check them before
   running it.
4. `platform_execute_action`: runs one action by its `operationId`, for example
   `lists_getLists` or `employees_chatEmployee`.

The `COMPOSIO_*` tools reach the other apps the user has connected to Parallel
AI (Gmail, Slack, HubSpot and so on).

## Before the first change

Read the platform guide first: run `skills_getSkill` through
`platform_execute_action`. For work that spans areas (leads into a list into a
sequence), read `platform-map`: it gives every chain and its steps in order.

## Common tasks

- **Chat with an AI employee** ("ask Sarah about X"): list employees with
  `employees_listEmployeesApi`, then `employees_chatEmployee`.
- **Find leads:** start with `leads_listFieldOptions` to learn the filter
  values. Never guess filter values. Lead searches and enrichment cost data
  credits, so say what a run will cost before a large one.
- **Smart lists:** read lists and rows before changing them; add rows or run
  list actions after the user confirms.
- **Sequences:** build steps as drafts. Starting a sequence sends real
  messages, so only do it when the user says so.

## Rules

- Never send, start, schedule, publish or delete without the user's clear
  go-ahead.
- Never invent contact details.
- When a tool returns an error, show the message rather than retrying blindly.
