# personal-assistant-harness

A personal AI assistant whose first module was job search. It checks a job posting against a store of career notes and writes a tailored one-page resume. I stopped work on it in September 2026.

The design changed halfway. v1 was a Python agent framework built on Pydantic AI. [ADR-0005](docs/adr/0005-claude-session-as-orchestrator.md) removed that layer. A Claude Code session that runs in the notes vault became the orchestrator, and the reasoning moved into skills. This repo kept the one job a model can't be trusted with: checking the resume before it becomes a PDF.

## What's here

- `pa render <dir>` is the only command. It checks `resume.yaml` against its schema. It fails if any `source:` points at an achievement that doesn't exist in the vault, so the resume can't cite work that isn't there. Then it compiles the resume to PDF with Typst. It writes a resume of one or two pages and fails if the result runs onto a third page.
- [`docs/adr/`](docs/adr) has six decisions, from the choice of agent SDK to the reversal in ADR-0005.
- [`docs/spec/`](docs/spec) has the specs for the experience store, job-fit analysis and resume generation.
- [`experiments/agent_loop/`](experiments/agent_loop) has an agent loop written by hand in about 80 lines, a Gemini transport for it, and a [write-up](experiments/agent_loop/WRITEUP.md) that compares each part with Pydantic AI.

The skills (`/fit`, `/resume`, `/fold` and `/scan`) and the career notes are in a private vault. Resume rendering has since moved into that vault too.

## Run it

1. Install Python 3.12 or later and [uv](https://docs.astral.sh/uv/).
2. Run `uv sync`.
3. Set `VAULT_PATH` to the path of the vault, or pass `--vault-path`.
4. Run `uv run pa render <dir>`. The folder `<dir>` must contain `resume.yaml`. The command writes `resume.pdf` in the same folder.

To run the tests, run `uv run pytest`.
