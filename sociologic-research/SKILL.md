---
name: sociologic-research
description: Use when conducting user research, market research, customer interviews, or persona-based analysis. Creates synthetic AI personas, runs multi-persona research campaigns, and exports findings. Also use when you need to create a persona for a subagent to role-play in the background.
metadata:
  author: SocioLogic
  version: "1.0"
---

# SocioLogic Persona Research

Create synthetic AI personas, interview them, run structured research campaigns, and export results. Personas can be used directly in conversation or handed off to subagents for parallel background research.

## MCP Server Setup

This skill requires the SocioLogic MCP server. Add it to your client config:

```json
{
  "mcpServers": {
    "sociologic": {
      "type": "http",
      "url": "https://mcp.sociologic.ai",
      "headers": {
        "X-API-Key": "YOUR_API_KEY"
      }
    }
  }
}
```

Get an API key at https://sociologic.ai/dashboard/api-keys (100 free credits on signup).

## Workflow

### 1. Discover or create personas

Browse the marketplace:
- `sociologic_list_personas` with `visibility: "public"` to see available personas
- `sociologic_get_persona` with a slug to get full demographics, psychographics, and traits

Create custom personas:
- `sociologic_create_persona` with a natural language description
- Example: `"A skeptical enterprise CTO who has been burned by vendor promises before"`
- Returns rich persona data: demographics, psychographics, communication style, behavioral traits
- Cost: 5-50 credits depending on fidelity

### 2. Use personas for subagent role-play

The persona data returned by `sociologic_create_persona` is designed to be handed to a subagent as system context. The subagent role-plays as the persona for interviews, objection handling practice, or user testing simulations.

Pattern:
1. Call `sociologic_create_persona` to generate the persona profile
2. Dispatch a subagent with the persona data as context
3. The subagent conducts the interview or simulation in the background
4. Collect results when the subagent completes

This enables parallel research — create multiple personas and dispatch multiple subagents simultaneously.

Retrieve a persona's memory from past interactions:
- `sociologic_get_persona_memories` with optional semantic `query` to find relevant memories

### 3. Organize into focus groups (optional)

For cohort-based research, group personas together:
- `sociologic_create_focus_group` with a name and description
- `sociologic_add_personas_to_focus_group` to add persona IDs
- `sociologic_list_focus_groups` and `sociologic_get_focus_group` to manage groups

### 4. Create a research campaign

Define research questions and target personas:
- `sociologic_create_campaign` with:
  - `name`: Campaign name
  - `questions`: Array of research questions (open-ended, scale, or multiple choice)
  - `persona_brief`: Natural language description to auto-generate personas, OR
  - `existing_persona_ids` / `focus_group_ids`: Use personas you already have
  - `research_context`: Subject name, description, current challenge, areas to explore

### 5. Execute the campaign

- `sociologic_execute_campaign` with the campaign ID
- This is a long-running operation — each persona is interviewed asynchronously
- Poll with `sociologic_get_campaign` to check status

### 6. Export results

- `sociologic_export_campaign` with `format: "pdf"` for stakeholder-ready reports
- Use `format: "json"` for programmatic analysis
- PDF includes executive summary, individual persona responses, and synthesized findings

## Check your balance

`sociologic_get_credits_balance` shows remaining credits before running campaigns.

## Decision Guide

| I want to... | Tools to use |
|---|---|
| Quick persona interview | `create_persona` then hand persona data to a subagent |
| Parallel interviews | `create_persona` (multiple) then dispatch subagents concurrently |
| Systematic research | `create_campaign` with questions and persona brief, then `execute_campaign`, then `export_campaign` |
| Compare audience segments | `create_focus_group` per segment, then `create_campaign` with `focus_group_ids` |
| Explore existing personas | `list_personas` with `visibility: "public"`, then `get_persona` for details |
| Enrich with past context | `get_persona_memories` with a semantic query |

## Available Tools

**Personas:** `sociologic_list_personas`, `sociologic_get_persona`, `sociologic_create_persona`, `sociologic_get_persona_memories`

**Campaigns:** `sociologic_list_campaigns`, `sociologic_get_campaign`, `sociologic_create_campaign`, `sociologic_execute_campaign`, `sociologic_export_campaign`

**Focus Groups:** `sociologic_list_focus_groups`, `sociologic_get_focus_group`, `sociologic_create_focus_group`, `sociologic_add_personas_to_focus_group`

**Account:** `sociologic_get_credits_balance`
