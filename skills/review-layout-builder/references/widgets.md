# Review widget catalog

Use the live `review_templates.widget_catalog` to resolve names, placement types, availability and configuration. This reference covers 50 named variants. Several share a placement type and differ by the exact `period` value. D = Daily Report Card (`drc`), W = weekly, M = monthly, Q = quarterly, Y = yearly. A compact set such as WMQY lists all supported review types for that row. Configuration snippets below show catalog defaults when supplied. An empty cell means the catalog supplied no default object.

## Layout and writing

| Widget | Placement type | Reviews | Default config | When and how to use it |
| --- | --- | --- | --- | --- |
| Header | `header` | DWMQY |  | Start with the navigation header from the built-in template. Preserve its locked placement when revising. |
| Markdown Zone | `markdown-zone` | DWMQY |  | Add writable space for an original prompt or open notes. Preset text is copied into the writing area; leave it empty when no prompt was requested. |
| Section Header | `markdown-header` | DWMQY |  | Start a section when the activity changes. Use H1 for a major phase, H2 for an activity within it, and H3 for a subdivision of that activity. |

## Preparation, context and review

| Widget | Placement type | Reviews | Default config | When and how to use it |
| --- | --- | --- | --- | --- |
| Goals | `goals` | DWMQY |  | Use for commitments the trader will mark complete. Place after the reflection that produces the goal. |
| Review | `review` | DWMQY |  | Collect the current period’s mental and technical grades. Put explanation fields immediately underneath; avoid asking for a second rating. |
| Review Context Fields | `review-context-fields` | DWMQY | `{"hideEmpty":false,"selectionMode":"all","showInherited":true,"showLocal":true}` | Surface configured review fields, such as a market-condition classification. Local fields are editable; parent context is inherited and read-only. |
| Checklist | `checklist` | DW |  | Use for repeatable preparation steps. DRC and weekly defaults are configured separately in Settings; a weekly checklist does not aggregate daily checkmarks. |
| Session Mistakes | `session-mistakes` | D |  | Capture session-level behavior even when no single trade explains the mistake. Keep distinct from per-trade mistake tags. |
| Day Trade Fields | `day-trade-fields` | D |  | Use when a setup, tag, mistake or custom field truly applies to every regular trade that day, including trades added later. Broad scope makes it unsuitable for a one-trade exception. |
| Session log | `session-log` | D |  | Place in the live-session section for timestamped observations and execution events. Use the retrospective section for synthesis. |
| Key Levels | `key-levels` | DWM |  | Keep price levels beside charts and planning notes. Higher-timeframe levels are visible in lower-timeframe reviews. |
| Key Events | `key-events` | DW |  | Place before the plan when scheduled events affect preparation. Adding the widget alone does not import events. |
| Market Bias | `market-bias` | DW | `{"biasFor":"overall"}` | Capture a directional view before the session or week. Choose overall or ticker-specific bias according to the workflow. |
| Trade Plans | `trade-plans` | DW |  | Record a scenario before execution and resolve its outcome later. Review open plans carried forward alongside current plans. |
| Missed Trades | `missed-trades` | DW |  | Use with recorded opportunities the trader identified but did not take. Put the reason for passing directly below. |
| Charts & Media | `images` | DWMQY |  | Show screenshots or other media beside the question that needs visual evidence. Separate media groups for distinct decisions. |
| Previous Trading Day Context | `previous-trading-day-context` | D | `{"fallbackMode":"nearest-earlier"}` | Carry selected headings from the prior DRC into daily preparation. Match actual headings and choose the fallback behavior deliberately. |
| Daily Reviews by Weekday | `weekly-drc-context` | W | `{"dayScope":"all","defaultExpanded":false}` | Group selected DRC headings by weekday for comparison. Check the source headings and collapse long entries when useful. |
| Mark as Reviewed | `mark-reviewed` | DWMQY |  | Finish after the final answer or commitment, so completion has a clear meaning. |
| Trade Review | `trade-review` | D | `{"defaultExpanded":true,"showOpenTrades":true}` | Work through DRC trades individually. Configure prompts by outcome and surface only the card fields and note headings needed. |

## Charts

| Widget | Placement type | Reviews | Default config | When and how to use it |
| --- | --- | --- | --- | --- |
| Equity Curve | `pnl-chart` | DWMQY |  | See how results accumulated across the period. Pair with a turning-point note if that is part of the review. |
| Drawdown | `drawdown-chart` | DWMQY |  | Examine the depth and recovery of realized losses from the previous high. Preserve its amount units when translating legacy percentage charts. |
| Rolling Win Rate by Bias | `rolling-bias-win-rate` | WMQY | `{"window":10}` | Use when bias was recorded consistently and there are enough trades to examine a rolling window. Use as a descriptive comparison. |
| Directional P&L | `directional-pnl` | DWMQY |  | Compare the contribution of long and short trades. Place alongside a direction-specific question. |
| Directional Realized Drawdown | `directional-drawdown` | DWMQY |  | Use one chart to compare both sides’ realized drawdown curves on the same view. |
| Long Drawdown | `long-drawdown` | DWMQY |  | Isolate long-side drawdown when the trader reviews long risk separately. Use the combined view if both curves answer one question. |
| Short Drawdown | `short-drawdown` | DWMQY |  | Isolate short-side drawdown when short risk has its own decision or commentary. |
| Trade P&L | `trades-chart` | DWMQY | `{"period":"trades"}` | Spot outliers and sequences among individual trades. Use Trades when the trader needs row details. |
| Daily P&L | `trades-chart` | WMQY | `{"period":"daily"}` | See how gains and losses were distributed across days; pair with a day-specific reflection. |
| Weekly P&L | `trades-chart` | MQY | `{"period":"weekly"}` | Compare week-to-week contributions within a longer period. Use the weekly table if lookup matters more than shape. |
| Monthly P&L | `trades-chart` | QY | `{"period":"monthly"}` | Compare month-to-month contributions in a quarter or year. Place near the period comparison. |
| Quarterly P&L | `trades-chart` | Y | `{"period":"quarterly"}` | Show which quarters contributed to the year. Use the shorter-horizon views for detail only when needed. |

## Statistics and comparisons

| Widget | Placement type | Reviews | Default config | When and how to use it |
| --- | --- | --- | --- | --- |
| Stats Grid | `stats` | DWMQY |  | Anchor the overview with the headline metrics the trader uses. Verify supported columns and calculation context. |
| Account Breakdown | `account-breakdown` | DWMQY |  | Compare accounts when account choice could explain results. A single-account review gains little from a breakdown. |
| Setup Performance | `setup-performance` | DWMQY |  | Compare labelled setups, then place the trader’s setup-selection questions directly below. |
| Tag Performance | `tag-performance` | DWMQY | `{"topN":10}` | Compare recorded labels for behavior, conditions or other categories. Sparse or overlapping tags limit interpretation. |
| Best/Worst Trades | `best-worst` | DWMQY | `{"period":"trades"}` | Inspect extreme trade outcomes. Keep the relevant screenshot or execution prompt beside this view. |
| Best/Worst Days | `best-worst` | DWMQY | `{"period":"days"}` | Surface the strongest and weakest days for case review. Use the summary table when every day matters. |
| Best/Worst Weeks | `best-worst` | WMQY | `{"period":"weeks"}` | Identify high and low weeks before explaining differences. Include enough weeks to make the comparison meaningful. |
| Best/Worst Months | `best-worst` | QY | `{"period":"months"}` | Compare monthly extremes within a quarter or year. Use monthly bars for the full sequence. |
| Best/Worst Quarters | `best-worst` | Y | `{"period":"quarters"}` | Locate the strongest and weakest quarters of a year. Follow with the decision those periods inform. |
| Technical Game | `technical-game` | MQY | `{"pageSize":5,"showRating":true}` | Review historical technical grades from DRCs grouped by week. Place execution-pattern commentary underneath. |
| Mental Game | `mental-game` | MQY | `{"pageSize":5,"showRating":true}` | Review historical mental grades from DRCs grouped by week. Keep explanations grounded in recorded observations. |
| Demon Tracker | `demon-tracker` | WMQY | `{"trackingMethod":"trade-occurrences"}` | Inspect recurrence of recorded mistakes. Choose the supported counting method to match the source; occurrence counts alone do not measure financial cost. |

## Tables

| Widget | Placement type | Reviews | Default config | When and how to use it |
| --- | --- | --- | --- | --- |
| Trades | `trades` | DWMQY |  | Look up individual trades and their details. Put entry, exit or rule-adherence prompts at the table. |
| Backtest Trades | `backtest-trades` | DWMQY |  | Review simulated trades separately when evaluating practice or research. Label the section clearly. |
| Daily Summary | `breakdown` | DWMQY | `{"period":"daily"}` | Look up day-level results in rows. Use for an exact comparison across sessions. |
| Weekly Summary | `breakdown` | WMQY | `{"period":"weekly"}` | Look up week-level results in rows. Pair with a question that compares specific weeks. |
| Monthly Summary | `breakdown` | QY | `{"period":"monthly"}` | Look up month-level results in a quarter or year. Use the corresponding chart when only the trend matters. |
| Quarterly Summary | `breakdown` | Y | `{"period":"quarterly"}` | Look up quarter-level results during annual review. Place beside annual planning if it informs a specific decision. |

The catalog describes review-note placements. Dashboard and trade-note layouts have their own models. Recheck the installation when a widget, period or option is missing. [Layout Builder](https://journalit.co/docs/layout-builder) · [Review System](https://journalit.co/docs/review-system)
