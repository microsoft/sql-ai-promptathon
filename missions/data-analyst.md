# Mission: A day as Zava's Principal Data Analyst

## The situation

It is the start of the month, and leadership wants the business review for Zava's latest period. The previous version overstated online performance and missed that a tiny number of business orders moved most of the revenue. You have been asked to deliver a review the leadership team can actually decide on, with the caveats made explicit rather than buried.

## Your mission

Produce a stakeholder-ready business review of Zava's month. Pull the numbers through the SQL MCP tools, segment them honestly, visualize the story, and end with recommendations. The hard part is not the totals. It is not getting fooled by them.

## What you'll work through

This is an analysis with judgment, not a single aggregate:

- The headline totals are the trap, not the answer. A handful of orders can move the whole number, so decide what to separate, and justify it, before you report a total.
- Coverage is uneven. Some metrics describe only a slice of customers or orders, and a careful reader will ask which slice. Name it.
- The product story changes depending on whether you count units or money, so do not let one stand in for the other.
- A finding should survive a robustness check. Re-run your headline with one segment removed, for example excluding business orders or excluding unattributed orders, and report what moved.

Move from "here is a number" to "here is the number, the segment it applies to, and the caveat a careful reader would demand."

## Tools you'll lean on

- SQL MCP tools to aggregate and segment, one table per call with no joins.
- Python in the container (pandas and matplotlib) to build the visuals and the narrative.
- A notebook or a short report as the durable artifact.

## What good looks like

- A clear business narrative: what happened, for whom, and what to do about it.
- Segmented evidence that does not let business orders or unattributed orders distort the story.
- Visuals a leadership audience could read in a minute.
- An explicit caveats section, and an honest note on where the agent's first answer was misleading.

## Submission checklist

- [ ] The overarching goal you set
- [ ] The agent and model you used
- [ ] The SQL MCP tools, with evidence of the calls
- [ ] The turn-by-turn journey, including dead ends and corrections
- [ ] The artifact (a notebook or report with visuals)
- [ ] An architecture or data-flow diagram
- [ ] The recommendations and the caveats behind them
