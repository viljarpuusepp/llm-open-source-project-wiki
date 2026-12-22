# Study resources and public Agent Skills

Start with the exercise, then use an Agent Skill to review your reasoning or help reproduce the result. A public skill is not necessarily openly licensed. Review its scripts, dependencies, and permissions before running it.

| Topic | What to practice | Public Agent Skill |
| --- | --- | --- |
| Statistical inference | Use [OpenIntro Statistics, §§7.2–7.3](https://openintro.org/book/os/) to compare paired and independent samples. Explain which test fits before calculating. Free to read; reuse terms not verified here. | [Statistical Analysis](https://github.com/K-Dense-AI/scientific-agent-skills/blob/main/skills/statistical-analysis/SKILL.md) lists MIT and Python 3.12+. Use it to review test choice and assumptions. |
| Machine learning evaluation | Work through the resampling lab in [An Introduction to Statistical Learning](https://www.statlearning.com/). Compare a single train/test split with k-fold cross-validation. Free to download; reuse terms not verified here. | [scikit-learn](https://github.com/K-Dense-AI/scientific-agent-skills/blob/main/skills/scikit-learn/SKILL.md) lists BSD-3-Clause, Python 3.11+, and scikit-learn 1.7+. Use it to review preprocessing and validation for leakage. |
| Data visualization | Start with marks and visual encoding in [UW's visualization notebook curriculum](https://github.com/uwdata/visualization-curriculum) (BSD-3-Clause). Chart the same data two ways and explain which better answers your question. | For a separate Matplotlib implementation, see the [Matplotlib skill](https://github.com/K-Dense-AI/scientific-agent-skills/blob/main/skills/matplotlib/SKILL.md). It targets Python 3.11+ and Matplotlib 3.11.2; check its linked license and example dependencies. It is not an Altair skill. |

### Interactive visualization

Use the [SciPy 2024 Vega-Altair tutorial](https://github.com/vega/SciPy2024-Altair-Tutorial), licensed BSD-3-Clause, for notebooks and exercises on encodings, interactivity, and exporting charts. Practice Part 3: build a scatter plot linked to a second chart so that selecting a subset changes the comparison. Explain the difference between filtering records and highlighting them. The exercises use Python and `altair[all]`; check compatibility with your installed version. See [Vega-Altair](projects/vega-altair.md) for software trade-offs.

The public [Data Visualization skill](https://github.com/mikeandrusyak/dataviz-skill/blob/main/SKILL.md) covers Altair/Vega-Lite and other chart libraries, with guidance on chart choice and encodings. Its [README](https://github.com/mikeandrusyak/dataviz-skill/blob/main/README.md#license) declares MIT, but the repository listing has no separate license file; confirm reuse terms before redistribution. It has Markdown instructions and references rather than bundled executable scripts in the repository listing. Its default inline output assumes a `show_widget` tool that may not be available in Codex; use local Python rendering instead. Review reference files and generated code for dependencies, file access, and any network use before execution. This is a general visualization skill, not an official Altair skill or an independently validated implementation.

### Reproducible visualization reports

For an existing [Quarto report](projects/quarto.md), try rendering one document from a fresh environment with a public sample dataset. Check that the figures, captions, and alt text appear in the rendered output. Quarto's free-to-read [Managing Execution guide](https://quarto.org/docs/projects/code-execution.html) explains when a project render reuses frozen results. Re-render after input data changes and review generated artifacts before sharing them.

The public [Quarto Authoring skill](https://github.com/posit-dev/skills/blob/main/quarto/quarto-authoring/SKILL.md) lists MIT and is based on Quarto CLI 1.9.36. Use it to review code cells, figure captions, and cross-references. Actual rendering needs Quarto and the document's execution engine. Review its references, any commands it suggests, and the project's executable cells before rendering.

### Color and accessibility

Read [Fundamentals of Data Visualization, chapter 4](https://clauswilke.com/dataviz/color-basics.html) for choosing categorical, sequential, and diverging color scales. The [author's manuscript](https://clauswilke.com/dataviz/) is free to read under CC BY-NC-ND 4.0, not an unrestricted open-content license.

Try a chart audit: replace an arbitrary rainbow palette with one appropriate to the data, distinguish categories using a second visual cue, and check legibility in grayscale. Use the public [Scientific Visualization skill](https://github.com/K-Dense-AI/scientific-agent-skills/blob/main/skills/scientific-visualization/SKILL.md) (MIT; Python 3.11+, uv for pinned examples) to review color, contrast, uncertainty, and export quality. Review its bundled scripts and shell/file permissions before use; a grayscale check alone does not establish accessibility.

### Exploratory data analysis before charting

The free-to-read [NIST Handbook of Statistical Methods](https://www.itl.nist.gov/div898/handbook/ppc/section4/ppc42.htm) explains how to examine relationships with plots before fitting models. Practice profiling a public dataset: check missing values and ranges, plot a distribution, and compare two variables across relevant groups. Write down what the pictures suggest and what they do not prove. Verify the reuse terms before republishing handbook material.

The [Exploratory Data Analysis skill](https://github.com/K-Dense-AI/scientific-agent-skills/blob/main/skills/exploratory-data-analysis/SKILL.md) lists MIT; its core local scripts require Python 3.11+, while optional dependencies require Python 3.12+ and uv. Use it to review data quality and missingness before visualization. Inspect the scripts and limit their file and shell access to the authorized dataset.

Review shell and file-write access before using these skills. Start with public sample data rather than private coursework or client files.
