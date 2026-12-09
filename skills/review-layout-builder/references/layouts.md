# Designing the reading order

Read the template as someone would fill it in. For each prompt, identify the single most helpful chart, table, image or prior reflection. Put the answer area immediately after it. If two pieces of evidence are essential, group them before the response. When a section starts to require scrolling back, split it at the next decision.

## Choosing heading levels

Build the heading tree from the tasks in the note. In a prep-and-review layout, place the navigation Header first, then an H1 for preparation, with its goals, plans and checklist. Start the second H1 where the trader begins looking back at results. A Forecast section can be an H2 under Prep, with chart timeframes as H3s. A performance overview can be an H2 under Review. Put a lone, clearly labelled widget directly under its phase when a subheading would only repeat its name.

Check the outline from top to bottom: every H3 should belong to the preceding H2 and every H2 to its intended phase. For a retrospective-only note, use the phases the trader actually needs.

## Starting points by horizon

| Review | Example sequence | Design choice |
| --- | --- | --- |
| Daily Report Card | Preparation (previous-day context, checklist, plan) → Session (log) → Execution (Trade Review) → Close (Review, notes, completion) | Use the per-trade card for repeated questions about individual trades. A session-wide prompt belongs below the cards. |
| Weekly | Preparation (events, levels) → Execution (setups, response, missed trades, response) → Daily lessons (selected DRC headings, response) → Goals | Carry forward headings that actually exist. Check availability before promising a rollup of arbitrary daily fields. |
| Monthly | Results (stats and equity curve) → Strategy (setup comparison, response, tag comparison, response) → Behavior (mistake tracking, response) → Next month | Tags and setups answer different questions. Use both when the trader records both and acts on each comparison. |
| Quarterly | Monthly comparison (Monthly Summary, response) → Risk (drawdown, response) → Process changes (goals) | A monthly table is useful for exact comparisons. Add best/worst months only if the user wants to investigate outliers. |
| Yearly | Year overview (stats) → Quarters (Quarterly P&L, response) → Strategy (setup performance, response) → Priorities | Lead with broad periods. Bring in individual trades only for a specific case study. |

These sequences are starting points. Adopt the trader's own section names, source wording and working order. Put preparation ahead of execution when the same note is used before a session. Put results first when the note is opened only after the period closes.

## Grouping answer fields

When two Markdown Zones are adjacent, read the prompts in both. Merge them when they use the same evidence for the same task. If a prompt fits another group, move it beside the related fields. For example, keep counts entered together in one zone. A single prompt can occupy its own zone when it answers a question about the widget immediately above it. Preserve prompt wording and answer spacing when moving or merging text.

## Answer spacing

Join prompts or response slots inside one zone with three newline characters, which leaves two empty lines between them. For the boundary before the next widget, start with one trailing newline on each populated zone. Leave empty zones empty. If a screenshot shows one visible blank line with zero stored trailing newlines, add one newline and check the same boundary in the same view. Aim for two visible blank lines, at most three. Normalize the ending on repeated edits so padding does not accumulate. A configuration preview verifies the stored string; use the rendered editor or reading view to verify the visible gap.

## An ordered placement example

This excerpt is a monthly section for a fictional trader who supplied the question below. In a full template, preserve the navigation header and other placements from the selected starting point. Use the current action schema for the enclosing request.

```json
[
  {"type": "markdown-header", "config": {"level": 2, "text": "Market conditions"}},
  {"type": "tag-performance", "config": {"topN": 10}},
  {"type": "markdown-zone", "config": {"text": "**Which conditions should I study again?**\n\n\n**Observations**\n"}},
  {"type": "markdown-header", "config": {"level": 2, "text": "Weekly results"}},
  {"type": "breakdown", "config": {"period": "weekly"}},
  {"type": "markdown-zone"}
]
```

## Translating older reviews

- For each source element, record what it **reads**, what it **calculates**, and what the trader **writes**. Match all three before describing a replacement as equivalent.
- Check units, aggregation and source population. A drawdown amount differs from drawdown percent. A ranking by occurrences answers a different question from P&L associated with a mistake.
- A native field or grade usually needs only a nearby explanation. A checklist can record completion, but the items depend on the configured defaults. Blank widgets can reflect missing tags, plans, grades or source headings.
- Keep static source labels and blank media slots reusable. Translate dated embeds to suitable context or media widgets. If a custom query has no supported equivalent, describe the gap and offer a manual field only when it is worthwhile.
- Before preview, walk one question through the proposed layout. Can the trader see its evidence, record an answer once, and continue directly to the next decision? Compare original and proposed prompt strings and check that moves did not drop configuration.
