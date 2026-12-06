# COMS 6998 Final Paper Template

AI-Native Computing · Fall 2026 · Final Paper & Artifact

## Getting started

1. In Overleaf, choose **New Project → Upload Project** and upload
   `coms6998-project-final.zip`.
2. Select `main.tex` and the **pdfLaTeX** compiler.
3. Fill in your project title and team members. Replace the guidance and
   bracketed fields with your paper, and delete the **Format** paragraph
   before submission.
4. Compile and submit the PDF, together with your artifact, through the
   instructor's submission channel.

## Format and content

Write an **8 to 10 page conference-style paper, excluding references and
the Artifact Appendix**, in the supplied two-column, 10-point, US Letter format. Figures
and tables in the main paper count toward the page limit. Include as many
figures and tables as your paper needs to support its claims.

| Section | What to include |
| --- | --- |
| Abstract | The problem, research question, approach, main quantitative result (against the strongest baseline, on which workload, under which budget), and the most important limitation. |
| Introduction | Context and problem, the gap in existing work, your research question and falsifiable claim, a summary of approach and results, and your contributions. |
| Background and Motivation | Necessary background and the motivating evidence (a characterization, measurement, or small experiment) that reveals the opportunity or bottleneck. |
| Approach | The core of the paper; may be split into two or three sections. An overview with the key insight and a system figure, one subsection per key mechanism explaining why it should improve the target metric and justifying design choices, and the implementation. |
| Experimental Methodology | Workloads (with at least one held-out workload, configuration, system scale, or design budget), at least two meaningful baselines (a classical or non-agentic one where applicable), metrics reporting task quality or success together with systems metrics, platform and tool versions, runs and statistics, and a resource-budget table. |
| Evaluation | Main results with variation or uncertainty, at least one ablation or controlled intervention tied to the central claim, held-out results, and optional sensitivity and overhead. |
| Related Work | The closest prior work, organized by theme, and how your work differs. |
| Discussion and Conclusion | Limitations and threats to validity; the general principle your results establish and where it stops applying; and a summary of the problem, approach, main findings, and the most promising next step. |
| Individual Contributions | Each member's specific contributions. Single-member teams also complete this section. |
| AI Use Statement | Meaningful AI assistance and how you checked the results. |

You may rename, merge, or reorder main-paper sections when your project calls
for it, as long as each element is covered. Every figure and table caption
should state the workload, baselines, metrics, configuration, and number of
runs.

### Artifact Appendix (at most two pages, not counted toward the page limit)

Modeled on conference artifact-evaluation appendices, it lets a reader
reproduce your central result from the paper alone.

| Subsection | What to include |
| --- | --- |
| Abstract | What the artifact contains, what it runs, and which results it reproduces. |
| Artifact Checklist | Repository URL or submitted folder name, hardware, software and versions, data and models, metrics, setup time, and run time. |
| Installation | How to set up the pinned environment in a few commands. |
| Experiment Workflow | The one-command smoke test with expected output and runtime, and the commands that reproduce one central result and regenerate its figure or table. |
| Evaluation and Expected Results | The expected values or trends and the expected run-to-run variation. |
| Experiment Manifest | Where the manifest is and what it records: seeds, configurations, models, machines, tool versions, and resource budgets. |

## Final submission checklist

- [ ] Paper PDF: 8 to 10 pages (excluding references and the Artifact Appendix) with the Individual Contributions and AI Use Statement sections, followed by the Artifact Appendix.
- [ ] Code (repository or folder) with a pinned environment and a one-command smoke test.
- [ ] A documented reproduction path for one central result.
- [ ] Machine-readable results and scripts that regenerate the principal figures.
- [ ] An experiment manifest: seeds, configurations, models, machines, tool versions, and resource budgets.
- [ ] Code, submitted separately, with a clear README: setup, smoke test, reproduction of the central result, and a map from each figure and table to the script that produces it.
- [ ] Project website: a one-page, self-contained folder with `index.html` at the top level (see the course project page).

**The final paper and artifact are due Friday, December 18, 2026, at 11:59 PM ET.**
The 48-hour grace pass does not apply to the final submission. The
[course project page](https://wan-research-group.github.io/coms6998-f26/project.html#milestones)
provides the minimum research standard.

For references, add your sources to `references.bib` and use `\cite{key}` in
the text. The included citation is an example to replace with sources
relevant to your work. Every citation must be checked against a primary source.

## Local compilation

With TeX Live or MacTeX:

```sh
latexmk -pdf main.tex
```

Alternatively, run `pdflatex main.tex`, `bibtex main`, and `pdflatex main.tex`
twice more. Tectonic also works with `tectonic main.tex`.

## Files and source

- `main.tex`: editable final paper template.
- `references.bib`: bibliography with a demonstration entry.
- `IEEEtran.cls` and `IEEEtran_HOWTO.pdf`: official class and documentation.
- `README.md`: these instructions.

Based on the course proposal and P1 to P3 templates and the
[official ISCA 2026 IEEE template](https://iscaconf.org/isca2026/submit/ISCA2026_IEEE_template.zip).
The class is unchanged and retains its authorship and LPPL license notices.
