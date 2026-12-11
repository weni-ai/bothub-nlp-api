# bothub-nlp-api Constitution

## Core Principles

### I. Minimal Container Surface
The production image MUST contain only the packages the application needs to run. A package that is installed but never started (for example a web server, editors or build tools left over from earlier setups) is attack surface and a source of scanner findings, and MUST be removed from the image instead of being kept patched.

### II. Evidence Before Removal
Before a package, service or file is removed from the image or the repository, the change MUST be backed by evidence that nothing uses it: a search of the repository (code, entrypoints, compose files, CI, docs) and, when available, a check of the running workloads. The evidence is recorded in the feature spec or research notes.

### III. Behavior-Preserving Changes
Infrastructure and security changes MUST NOT change application behavior. The container entrypoint (`entrypoint.sh`), the Gunicorn/Uvicorn configuration (`gunicorn.conf.py`), the listening port (`BOTHUB_NLP_API_PORT`, 2657) and the application settings stay as they are unless the spec says otherwise. Any change that could alter runtime behavior MUST be verified by building the image and starting the application.

### IV. Reproducible Image Builds
The `Dockerfile` MUST build from a clean checkout with the pinned tool versions already declared (Python base image, pip, pipenv, gunicorn, `Pipfile.lock`). Changes to the build MUST be verified with a local `docker build` before opening a pull request.

### V. Small, Reviewable Pull Requests
Each pull request addresses one concern, uses the branch prefixes `feature/`, `fix/` or `docs/`, and carries the `cloud` label when it comes from the Cloud team. Commit titles are at most 80 characters.

## Technology Constraints

- Language and framework: Python 3.10 (`python:3.10-slim` base image), FastAPI served by Gunicorn with the Uvicorn worker, dependencies managed by Pipenv (`Pipfile`, `Pipfile.lock`).
- Runtime: started by `entrypoint.sh`, listening on `BOTHUB_NLP_API_PORT`.
- Delivery: image built and pushed to Docker Hub by `.github/workflows/build-bothub-nlp-api-push-tag-dockerhub.yaml`.

## Development Workflow and Quality Gates

- Spec Kit artifacts live in `specs/<NNN-feature>/` and are committed with the change.
- The default branch is `master`. Work happens on a delivery branch and reaches `master` only through a reviewed pull request.
- Lint rules of the repository (`.flake8`) and the existing unit tests (`bothub_nlp_api/tests`) MUST keep passing when code is touched. For image-only changes, a successful image build and a successful application start are the minimum gate.
- Secrets MUST NOT be committed or printed in logs, PR descriptions or comments.

## Governance

This constitution guides Spec Kit planning for this repository. A plan that violates a principle MUST justify the violation in its Complexity Tracking section. Amendments are made through a pull request that updates this file.

**Version**: 1.0.0 | **Ratified**: 2026-12-11 | **Last Amended**: 2026-12-11
