# Research: Remove NGINX from the bothub-nlp-api image

## R1. Is NGINX used by the NLP API?

**Decision**: No. Remove it.

**Evidence** (2026-12-11):

- Repository: searching every tracked file for `nginx` (excluding `Pipfile.lock`) finds only `Dockerfile` line 9, the `apt-get install` command.
- `entrypoint.sh` runs only `gunicorn -k uvicorn.workers.UvicornWorker --timeout 999999 -c gunicorn.conf.py bothub_nlp_api.app:app`; `gunicorn.conf.py` binds to the host and port from the application settings (`BOTHUB_NLP_API_PORT`, 2657 in the Dockerfile).
- Production pod `nlp-api-7f859b7857-57rtz` (image `bothubit/bothub-nlp-api:3.6.3`, Debian 12, `nginx 1.22.1-9` installed): the process list holds `entrypoint.sh`, the Gunicorn master and its Uvicorn workers and shells; there is no `nginx` process, no `/run/nginx.pid` and `/var/log/nginx` is empty.
- No pod of this image exists in the nonprod cluster, so production is the only environment checked.

**Alternatives considered**: upgrade NGINX to a patched Debian package (rejected: the package is not used); keep the package and disable HTTP/2 (rejected: leaves attack surface and the finding).

## R2. How to remove it

**Decision**: delete `nginx` from the `apt-get install --no-install-recommends --no-install-suggests -y gcc bzip2 git curl nginx libpq-dev gettext libgdal-dev python3-cffi python3-gdal vim` line in `Dockerfile`. Nothing else changes.

**Rationale**: `--no-install-recommends` is already used, so the removal drops `nginx`, `nginx-common` and the libraries that only they require. No other layer references NGINX.

## R3. Risk: libraries that only NGINX pulled in

**Decision**: prove it by experiment, not by assumption. Build the new image and compare its installed package list (`dpkg-query -W`) with the current production image; every package that disappears must be explained by NGINX. Then start the container and import the application.

**Rationale**: the Python dependencies are installed with Pipenv and the build still installs `libpq-dev`, `libgdal-dev`, `libffi-dev` and `libssl-dev` explicitly, so the risk is low, but the check costs minutes.

## R4. Validation method

**Decision**: local `docker build` of the branch, package-list comparison, `nginx` binary absence, container start with the default entrypoint (Gunicorn on port 2657) and `import` of the application module. See `quickstart.md`.

## R5. Out of scope

- Updating `python:3.10-slim` and other system packages.
- Updating Python dependencies.
- Building, tagging and deploying the new image (done by the owning team).

## Validation results (2026-12-11)

Built locally with Docker and compared with a baseline built the same day from the unmodified `Dockerfile` (`git show HEAD:Dockerfile`).

**Note on the base image.** `python:3.10-slim` is a floating tag. Today it resolves to Debian 13 (trixie), while the image running in production (`3.6.3`) was built on Debian 12. The next release build will therefore also move the OS of the image to Debian 13. That is how the `Dockerfile` already behaves and it is not changed here, but the owning team should know it when releasing. Pinning the tag is a decision for them.

| Check | Result |
| --- | --- |
| `nginx`, `nginx-common` packages and `/usr/sbin/nginx` in the new image | Absent |
| Packages removed compared with the baseline (408 to 400 packages) | `nginx`, `nginx-common` and the packages that came only with them: `iproute2` (installed only as a dependency of `nginx`; `apt-cache rdepends --installed iproute2` lists no other package) and its libraries `libbpf1`, `libcap2-bin`, `libelf1t64`, `libmnl0`, `libxtables12`. No package of the application stack is removed. |
| Image size | 1.982 GB (baseline) to 1.973 GB (new): smaller by about 9 MB (SC-004) |
| Shared libraries of installed Python packages (`ldd` over `.so` files) | 1 file (`_tkinter`, libtcl) reports an unresolved library in both the baseline and the new image; identical, so nothing regressed |
| Import of the application module (`bothub_nlp_api.app`) | OK |
| Start with the default entrypoint | Gunicorn 19.9.0 starts, logs `Listening at: http://0.0.0.0:2657`, the Uvicorn workers start and report `Application startup complete`; the process list shows no NGINX |
