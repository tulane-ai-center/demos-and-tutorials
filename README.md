# Demos and Tutorials

Hands-on demos and tutorials from the Tulane AI Center for faculty, staff, and researchers.
Each demo lives in its own repository, which holds its code, data, and setup instructions.
This repository lists them.

## Catalog

| Demo | What you do | Audience | Runs as | You need | Data |
|---|---|---|---|---|---|
| [Use Claude with TulaneAI](https://github.com/tulane-ai-center/claude-demo) | Connect Claude to TulaneAI and analyze a sample survey in plain English | Faculty and staff new to AI-assisted analysis | Desktop app, terminal, or Codespaces | TulaneAI API key | Synthetic sample |
| [Annotation Lab](https://github.com/tulane-ai-center/llm-annotation-demo) | Score a model's annotations against human coders with Cohen's kappa | Researchers who annotate text or other data | Web app, local or [hosted](https://annotation-lab.vercel.app) | TulaneAI or Anthropic API key | Yours |
| [Water AI Demo](https://github.com/tulane-ai-center/water-ai-demo) | Explore water-molecule geometries from DFT-style files | Chemistry and materials researchers | Local Streamlit app (Python) | Python 3 | Synthetic |

## Before you start

- **API keys.** Never paste a key into a chat with an AI model or save it in a file in a project. Each demo's README says how it handles keys.
- **Data.** Demos marked *Synthetic* or *Sample* use generated data that does not describe real people or measurements. Check the demo's data section before you bring in your own data, especially if it includes student or personnel records.
- **Questions.** Email `aicenter@tulane.edu`, or open an issue in the demo's repository.

## Adding a demo

1. Create the demo repository with a README that covers what it teaches, who it is for, what you need, and where its data comes from. Keep a `CHANGELOG.md`.
2. Add an entry to `catalog.yml` and a row to the table above. The entry should be a summary, not a copy of the demo's README.
3. Confirm that the people who need the demo can read its repository. The catalog cannot grant access.

The catalog holds only links and summaries. Setup steps and troubleshooting stay in each demo's repository.

## Files

- `catalog.yml`: data for each demo. This is the source for the table above and for any future catalog page on `center-website`.
- `CHANGELOG.md`: substantive changes to this catalog.
