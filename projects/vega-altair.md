# Vega-Altair

Category: Data, analytics, and AI-enabled apps

## Purpose

Vega-Altair is a BSD-3-Clause Python visualization library that generates Vega-Lite chart specifications. Describe the data, visual encodings, and interactions instead of implementing each chart's drawing and event handling yourself.

## Best for

- Interactive exploratory analysis in Jupyter, including linked selections, filtering, and tooltips.
- Reproducible charts in reports or web applications without writing a custom JavaScript chart component.
- Learning how data types, graphical marks, and encodings influence interpretation.

## Constraints and risks

- Large datasets may need aggregation, sampling, or VegaFusion rather than embedding all rows in a browser.
- Exported specifications and HTML can contain underlying data, not just visible points. Inspect files before sharing and avoid exporting private raw records.
- Check whether exported HTML loads external JavaScript or datasets. Test offline operation when required and provide a readable static alternative where interaction is unavailable.

## Alternatives

- [Quarto](quarto.md) for assembling charts and analysis into a full report; the two tools can complement each other.
- [Metabase](metabase.md) for ongoing shared analytics with a dashboard server.
- Matplotlib for static figures requiring fine-grained drawing control.

## Deployment and operations

- Start locally with a public dataset and a version-pinned Python environment. Build two views with a shared selection and verify what changes when the selection is cleared.
- Save a chart specification or HTML for interactive use; use the optional `vl-convert-python` export dependency for static outputs. No dedicated server is required for a standalone chart with embedded data.
- Explore the [tutorial and related public Agent Skill](../study-resources.md#interactive-visualization) before building a more complex chart.

## Sources

- [Official repository](https://github.com/vega/altair)
- [License](https://github.com/vega/altair/blob/main/LICENSE)
- [Interactive parameters and filters](https://altair-viz.github.io/user_guide/interactions/parameters.html)
- [Exporting charts](https://altair-viz.github.io/user_guide/saving_charts.html)
- [Large datasets](https://altair-viz.github.io/user_guide/large_datasets.html)

## Last reviewed

2026-12-22
