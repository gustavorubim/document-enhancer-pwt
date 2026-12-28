# Document Enhancer

A file-backed, evidence-preserving document authoring workflow. Transform one governed source document into a reviewed draft, obtain explicit human decisions, then seal the final document and audit artifacts.

## What it does

- Parses Markdown, text, DOCX and PDF; preserves supported source spans and figures.
- Stage 1 produces a candidate, review report, editable questions and a source-to-target mapping.
- Stage 2 revises the approved candidate and seals it only if the deterministic audit passes.
- Optional local indexing and retrieval consume eligible sealed bundles, never unapproved drafts.

```mermaid
flowchart LR
    A[Source + reference pack] --> B[Stage 1: candidate]
    B --> C[Human review]
    C --> D[Stage 2: rewrite and audit]
    D --> E[Sealed bundle]
```

## Quick start

Python 3.12 or 3.13 and [uv](https://docs.astral.sh/uv/) are required. From the checkout:

```bash
uv sync --frozen
uv run docenhance --help
uv run docenhance run examples/cookbook/aurora_ai_complaint_triage_process.docx \
  --document-type process --execution-mode offline --until questions
```

The bundled complaint-triage example is fictional and intentionally contains contradictory details. Exit code 10 means human review is required, not that the program crashed. Open the run's `report.html`, answer the decisions in `review/decisions.yaml`, set explicit approval, then run:

```bash
uv run docenhance stage-two RUN_ID
```

The output includes the draft, mapping, questions, audit and, when successfully approved and checked, the final Markdown/DOCX and strict-v2 seal. See the [full cookbook](docs/user-and-developer-guide.md#cookbook-example) for decision fields and return codes.

## Data and quality boundaries

Offline mode is deterministic and requires no provider credentials; it is not a measurement of live model quality. Live mode is opt-in and sends selected content to the configured provider; do not use sensitive documents without authorization. Unsupported images, OCR and ambiguous source facts are not silently inferred.

## Documentation

- [Complete user and developer guide](docs/user-and-developer-guide.md) — setup, architecture, outputs, CLI, retrieval, examples.
- [Current plan](plan.md) and [implementation evidence](DRAFT_FIRST_IMPLEMENTATION_EVIDENCE.md).
- [Reference pack authoring](docs/reference-pack-authoring.md).
- [Contributing](CONTRIBUTING.md) and [security](SECURITY.md).

A separate [document-enhancer-pwt2](https://github.com/gustavorubim/document-enhancer-pwt2) repository describes a narrower desktop-procedure MVP; do not assume interchangeable workflows. License declared MIT in package metadata; see [LICENSE](LICENSE).
