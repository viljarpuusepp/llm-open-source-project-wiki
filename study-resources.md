# Study resources and public Agent Skills

Start with the exercise, then use an Agent Skill to review your reasoning or help reproduce the result. A public skill is not necessarily openly licensed. Review its scripts, dependencies, and permissions before running it.

If your chart is already built, start with [presenting and defending a visualization](#presenting-and-defending-a-visualization). Use the other exercises to practice a specific technique or check a claim.

| Topic | What to practice | Public Agent Skill |
| --- | --- | --- |
| Statistical inference | Use [OpenIntro Statistics, §§7.2–7.3](https://openintro.org/book/os/) to compare paired and independent samples. Explain which test fits before calculating. Free to read; reuse terms not verified here. | [Statistical Analysis](https://github.com/K-Dense-AI/scientific-agent-skills/blob/main/skills/statistical-analysis/SKILL.md) lists MIT and Python 3.12+. Use it to review test choice and assumptions. |
| Machine learning evaluation | Work through the resampling lab in [An Introduction to Statistical Learning](https://www.statlearning.com/). Compare a single train/test split with k-fold cross-validation. Free to download; reuse terms not verified here. | [scikit-learn](https://github.com/K-Dense-AI/scientific-agent-skills/blob/main/skills/scikit-learn/SKILL.md) lists BSD-3-Clause, Python 3.11+, and scikit-learn 1.7+. Use it to review preprocessing and validation for leakage. |
| Data visualization | Start with marks and visual encoding in [UW's visualization notebook curriculum](https://github.com/uwdata/visualization-curriculum) (BSD-3-Clause). Chart the same data two ways and explain which better answers your question. | For a separate Matplotlib implementation, see the [Matplotlib skill](https://github.com/K-Dense-AI/scientific-agent-skills/blob/main/skills/matplotlib/SKILL.md). It targets Python 3.11+ and Matplotlib 3.11.2; check its linked license and example dependencies. It is not an Altair skill. |

### Find and cite data for a visualization project

Use [Our World in Data](https://ourworldindata.org/) to find a public dataset. For practice, compare electricity generation by source in two countries. First check whether the indicator reports a share or an absolute amount, then find the years both countries have in common. Recreate the comparison in [Vega-Altair](projects/vega-altair.md) and cite the original producer and any processing by OWID. Check the dataset's reuse terms separately from the chart's.

The [OWID Agent Skill](projects/owid-skills.md) can help retrieve the chart's CSV and metadata without an API key. Verify the units, coverage, and citations against the original chart before using the result.

### Interactive visualization

Use the [SciPy 2024 Vega-Altair tutorial](https://github.com/vega/SciPy2024-Altair-Tutorial), licensed BSD-3-Clause, for notebooks and exercises on encodings, interactivity, and exporting charts. Practice Part 3: build a scatter plot linked to a second chart so that selecting a subset changes the comparison. Explain the difference between filtering records and highlighting them. The exercises use Python and `altair[all]`; check compatibility with your installed version. See [Vega-Altair](projects/vega-altair.md) for software trade-offs.

The public [Data Visualization skill](https://github.com/mikeandrusyak/dataviz-skill/blob/main/SKILL.md) covers Altair/Vega-Lite and other chart libraries, with guidance on chart choice and encodings. Its [README](https://github.com/mikeandrusyak/dataviz-skill/blob/main/README.md#license) declares MIT, but the repository listing has no separate license file; confirm reuse terms before redistribution. It has Markdown instructions and references rather than bundled executable scripts in the repository listing. Its default inline output assumes a `show_widget` tool that may not be available in Codex; use local Python rendering instead. Review reference files and generated code for dependencies, file access, and any network use before execution. This is a general visualization skill, not an official Altair skill or an independently validated implementation.

### Reproducible visualization reports

For an existing [Quarto report](projects/quarto.md), try rendering one document from a fresh environment with a public sample dataset. Check that the figures, captions, and alt text appear in the rendered output. Quarto's free-to-read [Managing Execution guide](https://quarto.org/docs/projects/code-execution.html) explains when a project render reuses frozen results. Re-render after input data changes and review generated artifacts before sharing them.

The public [Quarto Authoring skill](https://github.com/posit-dev/skills/blob/main/quarto/quarto-authoring/SKILL.md) lists MIT and is based on Quarto CLI 1.9.36. Use it to review code cells, figure captions, and cross-references. Actual rendering needs Quarto and the document's execution engine. Review its references, any commands it suggests, and the project's executable cells before rendering.

### Color and accessibility

Read [Fundamentals of Data Visualization, chapter 4](https://clauswilke.com/dataviz/color-basics.html) for choosing categorical, sequential, and diverging color scales. The [author's manuscript](https://clauswilke.com/dataviz/) is free to read under CC BY-NC-ND 4.0, not an unrestricted open-content license.

Try a chart audit: replace an arbitrary rainbow palette with one appropriate to the data, distinguish categories using a second visual cue, and check legibility in grayscale. Use the public [Scientific Visualization skill](https://github.com/K-Dense-AI/scientific-agent-skills/blob/main/skills/scientific-visualization/SKILL.md) (MIT; Python 3.11+, uv for pinned examples) to review color, contrast, uncertainty, and export quality. Review its bundled scripts and shell/file permissions before use; a grayscale check alone does not establish accessibility.

### Chart interpretation and critique

Try the [Mini-VLAT](https://washuvis.github.io/minivlat/) from Washington University in St. Louis, a short research-based chart-reading assessment. Use its downloadable PDF for independent practice across twelve chart types, then explain which visual encodings you used to reach each answer. It is freely accessible; a reuse license for the test material was not confirmed. The PDF avoids submitting answers to the online test.

For project review, read Module 2 and the [data visualization checklist](https://pressbooks.library.torontomu.ca/criticaldataliteracy/chapter/data-visualization-checklist/) in *[Critical Data Literacy](https://pressbooks.library.torontomu.ca/criticaldataliteracy/)* (CC BY 4.0, except where noted). Compare a chart with its source data, identify any misleading scales or comparisons, and write a short account of the evidence and its limits.

Use the public [Charts and Graphs Accessibility skill](https://github.com/mgifford/accessibility-skills/blob/main/skills/charts-graphs/SKILL.md) (AGPL-3.0 repository) for a separate review of whether the chart's information is available without relying on color, hover, or a mouse. The guidance is Markdown; a fuller test needs a browser and, where possible, assistive technology. See [A11y Skills Collection](projects/accessibility-skills.md) for tool and permission considerations. Ask for review findings before allowing edits; accessibility and statistical accuracy need independent checks.

### Presenting and defending a visualization

Use the [MIT EECS Communication Lab's slide presentation guide](https://mitcommlab.mit.edu/eecs/commkit/slideshow/) for figure design and Q&A practice. It's free to read and licensed CC BY-NC 4.0 unless otherwise noted.

Rehearse with one chart you already have. State the question and takeaway in one sentence, then explain how to read the chart and point to the evidence that supports the takeaway. Name one limitation. Time yourself against your allotted slot and cut background before cutting the evidence or caveat. Ask a listener to restate the takeaway and quiz you: Why this chart type? Why this scale or denominator? What would change your conclusion?

The public [Scientific Slides Agent Skill](https://github.com/K-Dense-AI/scientific-agent-skills/blob/main/skills/scientific-slides/SKILL.md) (MIT) can serve as a read-only checklist for slide purpose, timing, and legibility; no setup is needed to read it. Its optional scripts require Python 3.12+ and format-specific tools such as LibreOffice for PowerPoint rendering or TeX for Beamer. Generation requires an OpenRouter API key and network access. Review scripts and permissions before use, and don't send private slides or data to an external provider without approval.

### Visualizing uncertainty

Read [Wilke's chapter on visualizing uncertainty](https://clauswilke.com/dataviz/visualizing-uncertainty.html) (free to read; [CC BY-NC-ND 4.0](https://github.com/clauswilke/dataviz#fundamentals-of-data-visualization)) and try the runnable examples in [Seaborn's error-bar tutorial](https://seaborn.pydata.org/tutorial/error_bars.html) (free to read; check reuse terms before republishing tutorial material).

Practice with one simulated dataset: plot the raw points and the group means, then make two versions with the same axes. In one, show one standard deviation on either side of each mean; in the other, show a 95% bootstrap confidence interval around each mean. Label the interval type and sample size in each caption. Repeat with a larger independent sample from the same distribution and explain why the confidence interval tends to narrow while the spread of observations need not.

Ask the [Scientific Visualization skill](https://github.com/K-Dense-AI/scientific-agent-skills/blob/main/skills/scientific-visualization/SKILL.md) (MIT) for a read-only check of the captions and the unit of resampling. Its pinned examples use Python 3.11+ and uv; inspect bundled scripts and scope shell and file permissions if you choose to run them. A row-wise bootstrap is not appropriate when repeated rows from the same subject are treated as independent.

### Mapping counts and rates

Start with the University of Washington's [Cartographic Visualization notebook, §7.5](https://idl.uw.edu/visualization-curriculum/altair_cartographic.html#choropleth-maps). It is free to read and runnable with Altair; the [curriculum repository](https://github.com/uwdata/visualization-curriculum) is BSD-3-Clause. Check the terms of any external boundary or indicator data separately.

Practice with one public dataset: show regional totals with proportional symbols and shade the same regions by a rate using a denominator that matches the question, such as population for a per-person comparison. Use the same time period and boundary definitions, distinguish missing data from zero, and explain which view answers “where are the most cases?” versus “where is the rate highest?” Add a small table so readers can compare values without relying on map colors.

If preparing boundaries or joining regional data in Python, use the public [GeoPandas skill](https://github.com/K-Dense-AI/scientific-agent-skills/blob/main/skills/geopandas/SKILL.md) (MIT) to check unmatched regions, duplicate keys, and how the rate is labeled. Its tested stack uses Python 3.12+, uv, and GeoPandas. Review bundled scripts and scope shell and file access before running them; interactive exports can include source attributes and may contact tile or CDN providers. GeoPandas is not required for the Altair notebook itself.

### Trends and seasonality in time series

Read [Time series graphics](https://otexts.com/fpp3/graphics.html) and try the [chapter exercises](https://otexts.com/fpp3/graphics-exercises.html) from *Forecasting: Principles and Practice*. The book is free to read and its examples use R; check reuse terms before republishing the text, figures, or datasets.

Plot a monthly series from the exercises twice: first in date order, then by month of the year with a separate line for each year. Explain what repeats, what changes over time, and which observation looks unusual. Mark missing months explicitly rather than treating them as zero. If you go on to forecast, test on later observations, not a random split.

For a Python follow-up, the public [Statsmodels skill](https://github.com/K-Dense-AI/scientific-agent-skills/blob/main/skills/statsmodels/SKILL.md) lists BSD-3-Clause and links to examples for seasonal decomposition. Ask it to review the assumed period and the time-ordered split, not to choose a model solely from a chart. The skill documents a Python 3.10+ and statsmodels setup, with Python 3.12+ for its tested dependency stack. Review any example code, shell and file access, and package downloads before execution; no agent skill is required for the reading exercise.

### Testing forecasts without looking ahead

Run scikit-learn's [bike-demand forecasting notebook](https://scikit-learn.org/stable/auto_examples/applications/plot_time_series_lagged_features.html) locally to compare a shuffled split with a chronological split. The [example code](https://github.com/scikit-learn/scikit-learn/blob/main/examples/applications/plot_time_series_lagged_features.py) is BSD-3-Clause; check the OpenML dataset's terms separately. The example uses Python, scikit-learn, and Polars and downloads public data.

Keep the model and error metric fixed, then compare the reported errors. For one prediction, write down the forecast time and the latest observation available at that moment. Check that lagged and rolling features use only those observations, and fit any learned preprocessing on the training fold. Save the last period for a final test rather than tuning on it.

Use the public [scikit-learn Agent Skill](https://github.com/K-Dense-AI/scientific-agent-skills/blob/main/skills/scikit-learn/SKILL.md) (BSD-3-Clause; Python 3.11+ and scikit-learn 1.7+ per its requirements) to review fold boundaries and preprocessing. Start with a read-only review of the split and feature code. Inspect any suggested commands and limit file and network access to the exercise inputs; the notebook does not require the skill.

### Evaluating classifiers when positives are rare

Start with 100 examples, five of them positive. An always-negative classifier is 95% accurate but finds none of the positives. Then suppose a model flags eight examples and four are positive: calculate its precision and recall by hand before checking them in Python.

Run the downloadable [scikit-learn precision–recall notebook](https://scikit-learn.org/stable/auto_examples/model_selection/plot_precision_recall.html) (free to read; [example code is BSD-3-Clause](https://github.com/scikit-learn/scikit-learn/blob/main/examples/model_selection/plot_precision_recall.py)). Mark two thresholds on a precision–recall curve and compare the false positives and missed positives. Pick a threshold on validation data using a stated cost or review capacity, then report performance on a separate test set. Check the original terms before redistributing any example data.

For a read-only review of the positive label, thresholds, and validation split, see the public [scikit-learn Agent Skill](https://github.com/K-Dense-AI/scientific-agent-skills/blob/main/skills/scikit-learn/SKILL.md) (BSD-3-Clause; Python 3.11+ and scikit-learn 1.9.1 for its examples). The skill includes executable examples; review their file and shell access and dependency downloads before running them. No skill is required for the notebook.

### Checking whether predicted probabilities are reliable

Use scikit-learn's [classifier calibration notebook](https://scikit-learn.org/stable/auto_examples/calibration/plot_compare_calibration.html), a free-to-read example with synthetic data and [BSD-3-Clause code](https://github.com/scikit-learn/scikit-learn/blob/main/examples/calibration/plot_compare_calibration.py). It runs with Python, scikit-learn, and Matplotlib.

Start with a hand check: if a model predicts an 80% chance for 50 similar cases and only 30 are positive, the observed frequency is 60%. In the notebook, compare two models' reliability diagrams and the number of predictions in each bin. Identify a range where a model is overconfident and explain why a sparsely populated bin offers weak evidence. Unlike precision and recall at a decision threshold, this checks whether the probabilities themselves are meaningful.

Use the public [scikit-learn Agent Skill](https://github.com/K-Dense-AI/scientific-agent-skills/blob/main/skills/scikit-learn/SKILL.md) (BSD-3-Clause; Python 3.11+ and scikit-learn 1.9.1 for its examples) to review whether calibration and evaluation use separate data. Start with a read-only review; inspect bundled scripts, dependencies, and shell and file permissions before running anything. The notebook does not require the skill.

### Exploratory data analysis before charting

The free-to-read [NIST Handbook of Statistical Methods](https://www.itl.nist.gov/div898/handbook/ppc/section4/ppc42.htm) explains how to examine relationships with plots before fitting models. Practice profiling a public dataset: check missing values and ranges, plot a distribution, and compare two variables across relevant groups. Write down what the pictures suggest and what they do not prove. Verify the reuse terms before republishing handbook material.

The [Exploratory Data Analysis skill](https://github.com/K-Dense-AI/scientific-agent-skills/blob/main/skills/exploratory-data-analysis/SKILL.md) lists MIT; its core local scripts require Python 3.11+, while optional dependencies require Python 3.12+ and uv. Use it to review data quality and missingness before visualization. Inspect the scripts and limit their file and shell access to the authorized dataset.

Review shell and file-write access before using these skills. Start with public sample data rather than private coursework or client files.
