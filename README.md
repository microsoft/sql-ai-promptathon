# SQL AI Promptathon

Welcome to the SQL AI Promptathon! This is a Codespaces-ready workspace for practicing agentic prompts with Microsoft SQL data. You will use Copilot Chat in agent mode to explore a preconfigured SQL environment, ask business questions, and collect evidence from SQL MCP tool calls.

## Quick Start

1. Open this repository in a Codespace.
2. Wait for the Codespace to finish opening. It is preconfigured for the Promptathon.
3. Open Copilot Chat and switch to agent mode.
4. Ask Copilot to discover the available SQL tools and database entities.
5. Work through the challenges and collect prompts, tool calls, and results for your submission.

## Missions

The Promptathon is a multi-turn experience with an AI agent, not a single prompt. Each mission puts you in the role of a principal on Zava's data team and asks you to build something real with Copilot agent mode and the SQL MCP tools. Start in [`missions/`](missions/):

1. [Principal Data Engineer](missions/data-engineer.md): build a reusable Support Intelligence data mart that scores product and support risk.
2. [Principal Data Scientist](missions/data-scientist.md): build and evaluate a semantic voice-of-customer system.
3. [Principal Data Analyst](missions/data-analyst.md): find the hidden product-quality crisis where sales, support, satisfaction, and reviews converge.
4. [Bring your own](missions/open-mission.md): define and build your own, on the Zava data or your own database.

## What Participants Will Do

- Set one overarching goal and pursue it with the agent across several turns.
- Ask Copilot to discover the SQL MCP tools and work against the live database.
- Build a real artifact: a notebook, a tool, a model, a report, or a custom MCP tool.
- Use sales, customer, employee, support, and document data, including vector search.
- Show the journey, including the dead ends and the corrections, not just the result.

## What You Will Build

- A working artifact that solves a real Zava data problem.
- A documented agentic workflow backed by SQL MCP tool-call evidence.
- An architecture or data-flow diagram of your solution.
- An honest account of where the agent struggled and any bonus work completed.

## Submission Guidance

Submissions are accepted as GitHub issues in this repository. Create a Promptathon submission issue and complete each field so the goal, process, evidence, and impact are clear.

Use this format:

```markdown
## Mission/open goal

## Agent and model

## Tools used with SQL MCP evidence

## Turn-by-turn journey

## Screenshots/links

## Optional architecture diagram

## Outcome/value

## Where the agent struggled

## Bonus work
```

## Database Guide

For schema details, entity descriptions, and relationship diagrams, see the [SQL database guide](SQL_DATABASE.md).

## Resources

- [SQL database guide for this Promptathon](SQL_DATABASE.md)
- [Intelligent applications and AI with the SQL Database Engine](https://learn.microsoft.com/sql/sql-server/ai/artificial-intelligence-intelligent-applications)
- [Build AI-powered solutions using SQL Server](https://learn.microsoft.com/training/modules/build-ai-solutions-sql-server/)
- [GitHub Copilot documentation](https://docs.github.com/copilot)
