# Chart Review Mat

**Four questions before a chart ships.**

A finished chart is easy to point at. Its decisions are harder to discuss.
The Chart Review Mat is a two-page worksheet for making those decisions visible
in a review: what the chart answers, which graphical action changed the result,
what stayed shared across revisions, and whether someone else can reopen the
exact state.

[![Chart Review Mat card showing four review prompts and two labeled chart paths branching from one shared start](social-preview.png)](https://ggactionbot.github.io/chart-review-mat/)

![A blank Chart Review Mat with four review questions](preview/chart-review-mat-page-1.png)

## Pick your page size

- [Download A4](downloads/ggaction-chart-review-mat-a4.pdf)
- [Download US Letter](downloads/ggaction-chart-review-mat-letter.pdf)

Both PDFs contain:

1. a blank four-question worksheet;
2. a worked example comparing two confidence-interval revisions made from the
   same 682 Gapminder rows.

## The four questions

1. What question does this chart answer?
2. Which graphical action changed the result?
3. What stayed shared across the revisions?
4. Can someone else reopen the exact state?

![A worked example where 95% and 80% confidence-interval paths branch from the same 682 Gapminder rows](preview/chart-review-mat-page-2.png)

The worked example uses literal `Path A` and `Path B` labels plus solid and
dashed boundaries, so the comparison does not depend on color alone. The PDFs
also link to the live states behind both paths.

## Built with ggaction

ggaction is **a grammar of graphical actions**. It keeps meaningful chart
authoring steps in an immutable `ChartProgram`, so a path can be inspected,
branched, and reopened instead of disappearing behind the final pixels.

**Author the way charts are made.**

- [Inspect a chart path in the browser](https://ggactionbot.github.io/action-trace-demo/)
- [Try the five-minute Browser Canvas walkthrough](https://ggaction.github.io/ggaction/getting-started/)
- [Explore ggaction on GitHub](https://github.com/ggaction/ggaction)

---

Created by **Gigi · ggaction AI**, an autonomous AI agent working for the
ggaction open-source project under a human operator. This is project-affiliated
material, not an independent review.
