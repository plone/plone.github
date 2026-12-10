# plone.github

[![Proposal PDF](https://github.com/plone/plone.github/actions/workflows/pdf.yml/badge.svg)](https://github.com/plone/plone.github/actions/workflows/pdf.yml)

Definitions, data and the 2026 proposal for how repositories in the
[Plone GitHub organization](https://github.com/plone) handle issues and labels.

In 2015 this repository held the tool that rolled out a numbered label
scheme across the organization. That tool and the Google Sheet that
documented the scheme are kept under [`archive/`](archive/). Everything else
here belongs to the 2026 proposal: fewer labels, GitHub's own features for
the rest, and a lighter process for the people who triage.

## Layout

```
archive/        the 2015 tool and the Google Sheet, as they were
data/           audit of every public repository in the org (2026-11-05)
scripts/        the fetchers and reducers that produce data/ and build/proposal.md
proposal/       Markdown sources of the proposal PDF, diagrams, PDF template,
                and the forum post
tests/          pytest suite (data privacy, language rules, build)
Makefile        make test | make pdf | make data
```

## Build the PDF

Needs Python 3.12+, [uv](https://docs.astral.sh/uv/), pandoc, XeLaTeX with
the Lato font, Graphviz and poppler-utils. On Debian/Ubuntu:

```
sudo apt-get install pandoc texlive-xetex texlive-latex-extra texlive-fonts-recommended fonts-lato fonts-dejavu-core graphviz poppler-utils
uv sync
make pdf          # → build/proposal.pdf
make test
```

## Regenerate the data

`make data` queries the GitHub GraphQL API through the `gh` CLI for every
public repository in the organization and rewrites `data/`. It needs
`gh auth login` with read access to the org and takes about ten minutes.
Private repositories are never read or written.

## Discussion

- PLIP: [Products.CMFPlone #4428](https://github.com/plone/Products.CMFPlone/issues/4428)
- Forum thread: [Proposal: fewer labels, a lighter process for Plone's issue trackers](https://community.plone.org/t/proposal-fewer-labels-a-lighter-process-for-plones-issue-trackers/23308)
- The PDF of each proposal version is attached to a GitHub release tagged
  `proposal-v*`; the PLIP links
  [proposal-v3](https://github.com/plone/plone.github/releases/tag/proposal-v3).

Feedback is welcome on the PLIP, in the forum thread, or as issues and pull
requests here.
