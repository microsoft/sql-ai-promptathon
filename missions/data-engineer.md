# Mission: A day as Zava's Principal Data Engineer

## The situation

You own the Zava analytics data. This morning an analyst flagged that two dashboards disagree on revenue, and a support lead complained that half the complaints cannot be traced to an order. Leadership is about to make decisions on this data, and nobody is sure how much of it can be trusted.

## Your mission

Build a data-quality and trust assessment of the Zava database, and turn it into something reusable. Profile the data through the SQL MCP tools, prove the problems with evidence, and deliver a check you could run again next month, not a one-time answer.

## What you'll work through

This is not a single query. Expect to iterate with the agent and to chase a few dead ends:

- Decide what trustworthy means here, then test it. Where can a metric be quietly wrong, and would that wrongness change a decision?
- Pull the tables you need through the SQL MCP tools and merge them in Python, since each read is one table with no joins. The hard part is not the merge. It is judging which defects matter and quantifying their reach.
- Prove each claim. Move from "the agent noticed something" to "here is the query, the row count, and the decision it would change."
- Build for next month, not just today. Your check should catch defects you have not seen yet, not only the ones you found.

Treat the obvious first answer with suspicion. The defects worth reporting are the ones a dashboard would never surface.

## Tools you'll lean on

- SQL MCP tools to discover, profile, and pull each entity, one table per call with no joins.
- Python in the container (pandas) to merge those results and script the quality checks.
- A notebook or script as the durable, rerunnable artifact.

## What good looks like

- A data-quality report: each issue named, quantified, and tied to a decision it would change.
- A rerunnable check (a parameterized notebook or script, or a proposed view or stored procedure) that regenerates the assessment from the current data, not a one-time output.
- An architecture or data-flow sketch of how the checks fit the pipeline.
- An honest account of where the agent went wrong, what you corrected, and what is still uncertain.

## Submission checklist

- [ ] The overarching goal you set
- [ ] The agent and model you used
- [ ] The SQL MCP tools and other tools, with evidence of the calls
- [ ] The turn-by-turn journey, including dead ends and corrections
- [ ] The artifact (notebook, script, or proposed view or procedure)
- [ ] An architecture or data-flow diagram
- [ ] What you would harden next
