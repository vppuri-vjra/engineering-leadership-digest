# Engineering Leadership Daily Digest

A 5-agent n8n workflow that automatically generates and delivers a daily executive briefing for Engineering Leaders — synthesizing Slack, Jira, and Calendar signals into one prioritized digest delivered to Slack.

**Live demo:** [vjra.us/digest.html](https://vjra.us/digest.html)

## Architecture

3-layer design following enterprise multi-agent patterns:

| Layer | Components |
|-------|-----------|
| **Control** | Orchestrator Config → Guardrail Check → State Management |
| **Execution** | Slack Agent · Jira Agent · Calendar Agent → Executive Synthesis Agent → Publisher Agent |
| **Reliability** | Structured Output Parsers (autoFix) · Tiered LLMs · Graceful Degradation |

## Agents

| Agent | Model | Role |
|-------|-------|------|
| Slack Intelligence | gpt-4.1-mini | Synthesizes all Slack messages into one executive communication assessment |
| Jira Sprint | gpt-4.1-mini | Synthesizes all Jira issues into one sprint health assessment |
| Calendar Intelligence | gpt-4.1-mini | Identifies executive meetings, conflicts, preparation requirements |
| Executive Synthesis | gpt-5-mini | Cross-correlates all 3 specialist outputs into one unified briefing |
| Executive Publisher | gpt-5-mini | Formats structured JSON into Slack-ready Markdown |

## Data Sources

All three sources read from a single Google Sheets workbook (separate tabs):
- `Slack_Data` — Slack message exports
- `Jira_Data` — Jira sprint/issue data
- `Calendar_Data` — Calendar event data

## Import into n8n

1. Download `Engineering Leadership Daily Digest.json`
2. In n8n: **Menu → Workflows → Import from File**
3. Connect credentials: Google Sheets OAuth, OpenAI API, Slack API
4. Update the Schedule Trigger to your desired run time
5. Toggle **Active**

## Assignment Context

Built for IK AI for PM/TPM — Week 5 Assignment: Multi-Agent Daily Digest System.

Demonstrates: orchestration, parallel specialist agents, structured output parsing, tiered LLM strategy, and graceful degradation.
