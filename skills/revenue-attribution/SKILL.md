---
name: revenue-attribution
description: "Answer where a project's signups, leads and revenue came from, and how sure the answer is. Use when the user asks which channel, page, brand or campaign produces leads or revenue, whether attribution can be trusted, or why a number looks wrong."
---

# Caldrin Search Revenue Attribution

## Goal

Say where outcomes came from and how well each answer is supported, without turning a missing source into a channel. Every figure carries an evidence level; an answer that is only supported at a weak level says so.

## Required inputs

- `projectId`
- Optional range (`7d`, `28d`, `90d`, `365d`), brand name, attribution model

## Project context

Call `get_project_context` first. Attribution reads stored events and connected payments only; the tools below are free, change nothing and never return demo data.

## Caldrin Search MCP tools

- `get_attribution_health`: always first. Events received, how much is Unknown, refused events, identity conflicts, and events still being processed.
- `get_attribution_overview`: outcomes and revenue by channel with the evidence level of each.
- `compare_attribution_models`: the same outcomes under every model, with a low-to-high range and a model-dependent flag.
- `get_attribution_leads`: `view=pipeline` for enquiries by stage with won, collected and open-pipeline value; `routing` for brand received versus brand meant for; `calls` for call outcomes and handoff.
- `get_attribution_landing_pages`: pages with sessions, credited outcomes and Search Console clicks beside them.
- `get_attribution_evidence`: the events, identity joins and visits behind one outcome, for explaining a number.

## Workflow

1. Call `get_attribution_health`. If events are pending, refused or mostly Unknown, say the figures are incomplete before giving any.
2. Call `get_attribution_overview` for the range and brand asked about.
3. Before saying one channel beats another, call `compare_attribution_models` for the outcome in question. A channel marked model-dependent is a range, not a finding.
4. For leads or revenue questions, call `get_attribution_leads`. Report won contract value, collected cash and open pipeline separately; recognised revenue is not computed.
5. For page questions, call `get_attribution_landing_pages`. Search Console figures describe the page, not its visitors.
6. When a figure is questioned, call `get_attribution_evidence` for that outcome and walk through the joins and visits it lists.

## Output format

Deliver through the `seo-report` skill, saving with `skill: "revenue-attribution"`. If that skill is not available, say so and answer in chat.

Sections in this order: **Snapshot** (outcomes, revenue per currency, share Unknown), **Where outcomes came from** (channel table with evidence level and model range), **Leads and revenue** (stages and value, when relevant), **What to trust** (data gaps and pending events), **What to do next**, **How this report was made**.

## Guardrails

- Unknown is a result. Never move it to a channel or spread it across channels.
- Buyers' own words are Self-reported. "Google" means search of an unspecified type, not organic.
- Calls of 60 seconds or more are a proxy, not a qualified lead, a job or revenue.
- People are joined only by identifiers a system sent together. Do not infer a join from a name, phone number or timing.
- Search Console and AI-answer figures are Associated with a page; do not add them to credited outcomes.
- Do not state a cause from before-and-after movement.
- Money stays in its own currency; do not convert.
