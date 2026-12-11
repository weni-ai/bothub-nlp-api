# Implementation Plan: Remove NGINX from the bothub-nlp-api image

**Branch**: `fix/remove-nginx` | **Date**: 2026-12-11 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `/specs/001-remove-nginx/spec.md`

## Summary

Remove the `nginx` package from the `apt-get install` list in the `Dockerfile`. The package is installed by the image but no process ever starts it (verified in the repository and in the production pod), so removing it closes the NGINX scanner findings without changing runtime behavior. No application code, entrypoint, port or Python dependency changes.

## Technical Context

**Language/Version**: Python 3.10 (`python:3.10-slim`, Debian 12)
**Primary Dependencies**: FastAPI, Gunicorn 19.9.0 with the Uvicorn worker (Pipenv lock file)
**Storage**: N/A
**Testing**: Docker build, package-list comparison against the current image, container start and dependency import check; existing unit tests are not affected (no code change)
**Target Platform**: Linux container deployed on Kubernetes
**Project Type**: web-service (container image)
**Performance Goals**: N/A
**Constraints**: Behavior must not change; the image must not grow
**Scale/Scope**: 1 file changed (`Dockerfile`), 1 line

## Constitution Check

| Principle | Status | Note |
| --- | --- | --- |
| I. Minimal Container Surface | Pass | Removes an installed but unused web server |
| II. Evidence Before Removal | Pass | Repository search and live pod inspection recorded in `research.md` |
| III. Behavior-Preserving Changes | Pass | Entrypoint, port and settings untouched; verified by build and start |
| IV. Reproducible Image Builds | Pass | Pinned build steps unchanged; verified with a local `docker build` |
| V. Small, Reviewable Pull Requests | Pass | One concern, one line |

No violations. Complexity Tracking is empty.

## Project Structure

### Documentation (this feature)

```text
specs/001-remove-nginx/
├── spec.md
├── plan.md
├── research.md
├── quickstart.md
├── tasks.md
└── checklists/
    └── requirements.md
```

`data-model.md` and `contracts/` are not produced: the change has no data and no interface.

### Source Code (repository root)

```text
Dockerfile        # the only file changed: drop `nginx` from the apt-get install list
entrypoint.sh     # unchanged
gunicorn.conf.py  # unchanged
```

**Structure Decision**: Single-file change in the existing `Dockerfile`.

## Phases

- **Phase 0 (research)**: confirm non-use of NGINX, decide what to do with its dependencies, decide the validation method. See `research.md`.
- **Phase 1 (design)**: no data model or contracts. Validation procedure in `quickstart.md`.
- **Post-design Constitution Check**: unchanged, all pass.
