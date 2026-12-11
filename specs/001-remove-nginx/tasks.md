# Tasks: Remove NGINX from the bothub-nlp-api image

**Input**: Design documents from `/specs/001-remove-nginx/`
**Prerequisites**: plan.md, spec.md, research.md, quickstart.md
**Tests**: No new automated tests are requested. Validation is the build and run procedure in `quickstart.md`.

## Format: `[ID] [P?] [Story] Description`

## Phase 1: Setup

- [x] T001 Confirm the baseline: the `nginx` line of `Dockerfile` and the evidence in `specs/001-remove-nginx/research.md` match the checked-out commit `0392144`

## Phase 2: Foundational

- [x] T002 Pull `bothubit/bothub-nlp-api:3.6.3` and save its package list to `/tmp/before-nlp.txt` for the later comparison

## Phase 3: User Story 1 - The image no longer ships NGINX (Priority: P1)

**Goal**: the image has no NGINX package or binary.
**Independent Test**: quickstart step 2.

- [x] T003 [US1] Remove `nginx` from the `apt-get install` line in `Dockerfile`
- [x] T004 [US1] Build the image (`docker build -t bothub-nlp-api:no-nginx .`), verify that `nginx`, `nginx-common` and `/usr/sbin/nginx` are absent and record the image size against the current image (SC-004)

## Phase 4: User Story 2 - The NLP API behaves as before (Priority: P1)

**Goal**: no regression in start-up or dependencies.
**Independent Test**: quickstart steps 2 (package comparison), 3 and 4.

- [x] T005 [US2] Compare the package lists (`/tmp/before-nlp.txt` vs the new image) and confirm that only NGINX packages and their private libraries disappear
- [x] T006 [US2] Import the application module inside the new image (quickstart step 3)
- [x] T007 [US2] Start the container with the default entrypoint and confirm Gunicorn starts on port 2657 with no missing-package error (quickstart step 4)

## Phase 5: Polish

- [x] T008 Record the validation results (build, package diff, imports, start) in `specs/001-remove-nginx/research.md` under a "Validation results" heading
- [x] T009 Confirm that the diff outside `specs/`, `.specify/` and `.cursor/` is only the `Dockerfile` line (FR-004)

## Dependencies

T001, T002 → T003 → T004 → T005, T006, T007 (parallel) → T008 → T009.

## Implementation strategy

One-line MVP: T003 and T004 deliver the fix. T005 to T007 are the safety net for the production image; do not open the pull request before they pass.
