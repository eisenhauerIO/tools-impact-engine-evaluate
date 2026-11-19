# CLAUDE.md

## Project overview

Artifact review and confidence scoring for the impact engine pipeline. Implements
LLM-powered methodology review and a lightweight deterministic scorer (for
debugging, testing, and illustration), exposed through `evaluate_confidence()`.
The pipeline adapter lives in the orchestrator.

## Development setup

```bash
pip install hatch
hatch env create
```

## Common commands

- `hatch run test` — run pytest suite
- `hatch run lint` — check with ruff
- `hatch run format` — auto-format with ruff
- `hatch run docs:build` — build Sphinx documentation

Always use `hatch run` to execute commands. Never bare `python` or `pytest`.

## Architecture

- `impact_engine_evaluate/api.py` — `evaluate_confidence()`: main entry point; `EvaluationRouter` dispatches on strategy and `model_type`
- `impact_engine_evaluate/models.py` — `EvaluateResult` dataclass (shared stage output)
- `impact_engine_evaluate/score/scorer.py` — `ScoreResult` dataclass + `score_confidence()` (pure, no orchestrator dependency)
- `impact_engine_evaluate/job_reader.py` — reads job directory artifacts into scorer event dicts
- `impact_engine_evaluate/config.py` — review configuration (YAML/dict/env vars)
- `impact_engine_evaluate/review/engine.py` — `ReviewEngine` calls `litellm.completion()` with structured output
- `impact_engine_evaluate/review/api.py` — public `review(job_dir)` entry point
- `impact_engine_evaluate/review/manifest.py` — `Manifest` dataclass, `load_manifest()` (read-only)
- `impact_engine_evaluate/review/models.py` — data models (`ReviewResult`, `ReviewResponse`, `ArtifactPayload`, etc.)
- `impact_engine_evaluate/review/knowledge_registry.py` — `KnowledgeBase`, `KnowledgeBaseRegistry`: named knowledge bases
- `impact_engine_evaluate/review/prompt_registry.py` — `Prompt`, `PromptRegistry`: named prompt templates
- `impact_engine_evaluate/review/methods/` — method reviewer registry; base class provides default `load_artifact`
- `tests/` — unit tests

## Verification

After implementation, run in order:

1. `hatch run test` — all tests pass
2. `hatch run lint` — no ruff violations
3. Run the `bdc-code-review` skill on the diff
4. Launch the `bdc-code-design-reviewer` agent on the diff
5. Push to branch and confirm GitHub Actions CI passes

A plan is not complete until all steps are green.

## Key conventions

- NumPy-style docstrings
- Logging via `logging.getLogger(__name__)` (no print statements)
- Symmetric strategy dispatch: both paths share setup, output construction, and job dir I/O
- Strategy names: `"score"` (deterministic) and `"review"` (LLM-powered)
