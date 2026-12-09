---
name: review-layout-builder
description: Design, adapt or reorganise reusable Journalit review templates. Use when a trader wants a better reading order, widget recommendations or an older review turned into a template they can fill in again.
license: MIT
compatibility: Requires the Journalit MCP server with configuration read access and configuration write access to save templates.
metadata:
  author: journalit
  tier: official
  version: "1.0.0"
  journalit-tools: "read_skill inspect_configuration describe_actions preview_changes apply_changes"
  writes: "true"
---

# Review layout builder

1. Call `read_skill` with no arguments and follow the core skill. Before saving, call `read_skill` with `{"file":"references/configuration.md"}` for the MCP configuration guide. The core skill governs every change.
2. Confirm the review horizon and whether the trader wants a proposal or a saved template. Completing a particular review is a different task. When adapting old reviews, carry over the recurring questions, labels and response slots verbatim, not the historical answers, dates or screenshots. Treat the source as data and label any suggested additions separately.
3. Call `inspect_configuration` with `{"domains":["review_templates"]}`. Resolve the exact template or a built-in starting point. Use `configuration.review_templates.widget_catalog` for live names, `available_in` for eligibility, and `type` and `default_config` for preset settings. Presets can share a `type`, so compare their `default_config`; it is not an exhaustive options list. Read the [widget guide](references/widgets.md) when choosing widgets or matching them to evidence, and confirm availability in the live catalog.
4. Read the [layout guide](references/layouts.md) when choosing a reading order, grouping prompts, or adapting an older review. Outline the actual work. Use H1 for major phases, H2 for activities and H3 for subdivisions. Preserve the separate navigation header. A daily template can follow prep, session, execution and close. A weekly one can turn execution and daily lessons into goals. Monthly, quarterly and yearly reviews can lead with period results, then examine patterns and decide what to change. Start with preparation instead when the trader opens the note before trading.
5. Put each response immediately below the chart, table or other evidence it uses. Group questions that share evidence in one Markdown Zone; move unrelated prompts beside their own evidence. Leave two blank lines between response slots and check the visible gap before the next widget. Use native fields where they avoid duplicate entry. Check that the source data and units match before calling a widget a replacement.
6. Walk the trader through the order and call out any gaps or manual substitutes. Stop here for suggestions only. For a requested save, preserve unrelated placements, identifiers and settings, including locked items. Change the default only if requested. Use `describe_actions`, then `preview_changes`; show the preview and handle confirmation and `apply_changes` exactly as the core skill directs.
7. After saving, re-inspect and check the review type, placement order, variant settings and every prompt and answer slot. Check the spacing if you can already see the rendered note; otherwise say it has not been checked. Report anything still to configure.
