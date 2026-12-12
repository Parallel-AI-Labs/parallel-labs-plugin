---
name: parallel-ai
description: How to work with the Parallel AI tools — picking the company, reading the platform guides before changes, and chaining leads, smart lists, sequences, inbox, CRM and AI employees. Use whenever the user asks to do something in Parallel AI.
---

# Working with Parallel AI

The Parallel AI server gives one tool per platform action (for example
`lists_getLists`, `leads_listFieldOptions`, `employees_chatEmployee`).
Read-only tools are marked read-only; everything else changes data.

## Before anything else

1. **Find the company.** Call `companies_findCompanies`. Every other tool takes
   a `companyId`, and a user may belong to several companies. Ask which one if
   it isn't clear.
2. **Read the guide before the first change.** Each write tool names the skill
   to read in its description; read it with `skills_getSkill`. For work that
   spans areas (leads into a list into a sequence), read `platform-map` first:
   it gives every chain and its steps in order. `skills_listSkills` lists all
   guides.

## Common tasks

- **Chat with an AI employee** ("ask Sarah about X"): find the employee with
  the employees tools, then `employees_chatEmployee`.
- **Find leads:** start with `leads_listFieldOptions` to learn the filter
  values. Never guess filter values. Lead searches and enrichment cost data
  credits, so say what a run will cost before a large one.
- **Smart lists:** read lists and rows before changing them; add rows or run
  list actions after the user confirms.
- **Sequences:** build steps as drafts. Starting a sequence sends real
  messages, so only do it when the user says so.

## Rules

- Never send, start or schedule outreach without the user's clear go-ahead.
- Never invent contact details.
- When a tool returns an error, show the message rather than retrying blindly.
