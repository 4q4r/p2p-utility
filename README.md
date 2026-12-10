<div align="center">

<h1>🖥️ p2p-utility</h1>

**An unauthenticated FastAPI remote-control surface**

`p2p-utility` exposes six HTTP endpoints that run shell commands, read and write arbitrary filesystem paths, delete files, and relay uploaded bytes back as `video/mp4`. There is no authentication, no authorization, no command allowlist, no path sandbox, and no TLS anywhere in `app/`.

[![Python](https://img.shields.io/badge/Python-CI%203.8--3.10-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-service-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Auth](https://img.shields.io/badge/auth-none-B60205?style=for-the-badge)](https://github.com/4q4r/p2p-utility/tree/main/app)
[![Bind](https://img.shields.io/badge/default%20bind-0.0.0.0-B60205?style=for-the-badge)](https://github.com/4q4r/p2p-utility/blob/main/app/config.py)
[![License](https://img.shields.io/badge/license-none-B60205?style=for-the-badge)](https://github.com/4q4r/p2p-utility)
[![Surface](https://img.shields.io/badge/surface-remote%20shell-B60205?style=for-the-badge)](https://github.com/4q4r/p2p-utility/blob/main/app/routers/cmd.py)

[Threat model](#-authorized-use-and-threat-model) · [Quick start](#-quick-start) · [API](#-api-surface) · [Defects](#-defects-and-limitations) · [License](#-license)

</div>

---

> **Warning:** anyone who can reach the HTTP port can execute shell commands and read, write, or delete files as the user running the process. Exposing this service beyond a trusted loopback interface turns it into a remote shell. There is no authentication layer to enable, no allowlist to configure, and no safe default bind.

---

## 📑 Table of Contents

- [What this service is](#-what-this-service-is)
- [Authorized use and threat model](#-authorized-use-and-threat-model)
- [Quick start](#-quick-start)
- [API surface](#-api-surface)
- [Endpoint behavior](#-endpoint-behavior)
- [Configuration](#-configuration)
- [Project layout](#-project-layout)
- [Testing and CI](#-testing-and-ci)
- [Defects and limitations](#-defects-and-limitations)
- [License](#-license)

---

## 🧭 What This Service Is

A small FastAPI application with three routers mounted under fixed prefixes:

- `/cmd` — command execution through `subprocess.Popen(..., shell=True)`.
- `/fs` — directory listing, file download, file upload, and file or empty-directory deletion.
- `/stream` — a POST body buffered in memory and returned as `video/mp4`.

```mermaid
flowchart LR
    C["any HTTP client"] -->|"no credentials"| U["uvicorn :8000"]
    U --> R1["POST /cmd/"]
    U --> R2["/fs/list + /fs/download + /fs/upload + /fs/delete"]
    U --> R3["POST /stream/"]
    R1 --> S1["subprocess.Popen shell=True"]
    R2 --> S2["os.listdir / FileResponse / aiofiles write / os.remove, os.rmdir"]
    R3 --> S3["join all chunks in RAM -> StreamingResponse video/mp4"]
```

Despite the name, there is no peer-to-peer protocol here: no peer discovery, no transport encryption, no relay between peers, no message framing, and no identity. The process is a single FastAPI app that offers one machine's shell and filesystem over plain HTTP.

The application has no database, no task queue, no session store, no user model, and no configuration file — only environment variables read at import. FastAPI's defaults leave `/docs`, `/redoc`, and `/openapi.json` enabled, so the full attack surface is discoverable by any client that can reach the port.

**Plausible intended use, as written:** a lab or a machine you already fully control, reached over a path you control. **Unsafe use:** anything reachable by an untrusted network, another tenant, a browser page you do not control, or the public internet.

## 🚨 Authorized Use and Threat Model

Use this code only on systems you own or operate, with explicit permission from the system's owner, and only on a network path you control. If you do not have that authorization, do not run it.

### What exists

| Control | Status |
| :-- | :-- |
| Authentication (API key, token, password, mTLS) | **None.** No `Depends`, no middleware, no credential check anywhere in `app/`. |
| Authorization or per-user scoping | **None.** Every caller has the same access as the process user. |
| Command allowlist or parsing | **None.** The request body's `command` field goes to a shell verbatim. |
| Filesystem sandbox or root directory | **None.** `path` values are passed to `os` functions as-is, including absolute paths and `..`. |
| CORS middleware | **None installed.** No `Access-Control-Allow-Origin` header is emitted. This is not access control: `curl`, scripts, and server-side clients are unaffected. |
| TLS | **None.** The app serves plain HTTP; TLS would have to be terminated by a separate proxy. |
| Rate limiting, request size limit, timeout | **None.** uvicorn/FastAPI defaults apply; there is no application-level cap. |
| Bind address | `Config.HOST` defaults to **`0.0.0.0`**; the repository's launch instructions also bind `0.0.0.0`. |
| Default credentials | Not applicable — there are none. |
| Logging of requests | **None.** `app/utils/logger.py` defines a logger that no router or service references. |

### The consequence

With the shipped defaults, the service listens on all interfaces. On a host with a routable address, `POST /cmd/` with `{"command": "..."}` is equivalent to an unauthenticated shell as the service account. `GET /fs/download?path=...`, `POST /fs/upload`, and `DELETE /fs/delete` give the same account's filesystem reach. A reverse proxy, firewall, or container network policy is the only thing standing between this API and a remote shell; none of those are configured in this repository.

### Minimum isolation if you must run it

- Bind `127.0.0.1`, not `0.0.0.0`, and reach it through an SSH tunnel or a local-only client.
- Run as an unprivileged, dedicated user, or in a container whose filesystem view is disposable.
- Put an authenticating reverse proxy in front if any other host must reach it, and treat that proxy as part of the security boundary.
- Never expose `/docs` or `/openapi.json` to an untrusted network.
- Prefer SSH with keys or a purpose-built task runner. This service adds no security over either.

## 🚀 Quick Start

**Prerequisite:** Python 3. The CI matrix is 3.8, 3.9, and 3.10, and dependencies are unpinned in `requirements.txt`.

### 1. Install

```bash
python -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
pip install python-multipart
```

`python-multipart` is required for the `File(...)` declaration in the upload route but is **not** listed in `requirements.txt`; the CI workflow installs it explicitly. FastAPI raises `RuntimeError` while defining that route when the package is missing, so the process fails before serving any request — not just the upload endpoint.

### 2. Run on loopback

```bash
uvicorn app.__main__:app --host 127.0.0.1 --port 8000
```

Do not copy the previous `--host 0.0.0.0` unless you have read the threat model above and accepted the exposure.

Alternatively, `python -m app` calls `uvicorn.run(app, host=Config.HOST, port=Config.PORT)`, which uses the environment variables instead of CLI flags.

### 3. Confirm the surface

```bash
curl -s http://127.0.0.1:8000/openapi.json | head
curl -s -X POST http://127.0.0.1:8000/cmd/ \
  -H 'Content-Type: application/json' \
  -d '{"command":"id"}'
```

The first call returns the OpenAPI schema; the second returns `{"stdout":"uid=...","stderr":""}`. Both succeed without credentials.

### 4. Run the tests

```bash
pip install pytest pytest-asyncio python-multipart
pytest -vv
```

## 🛰 API Surface

All routes are mounted with `app.include_router(...)` and declare no dependencies.

| Method | Path | Input | Effect |
| :-- | :-- | :-- | :-- |
| `POST` | `/cmd/` | JSON `{"command": "<string>"}` | Runs the string through the system shell and returns captured `stdout` and `stderr`. |
| `GET` | `/fs/list` | Query `path`, default `/` | Returns `{"files": [...]}` with the names in that directory. |
| `GET` | `/fs/download` | Query `path` | Returns the file as a `FileResponse`; 404 if it is not a regular file. |
| `POST` | `/fs/upload` | Query `path` + multipart file field | Writes the upload to `path/<filename>`; returns a success message. |
| `DELETE` | `/fs/delete` | Query `path` | Removes a regular file, or removes an **empty** directory; 404 if the path does not exist. |
| `POST` | `/stream/` | Raw request body | Buffers the entire body in memory and returns it as `video/mp4`. |

There are no other routes beyond FastAPI's built-in `/docs`, `/redoc`, and `/openapi.json`.

## 🔍 Endpoint Behavior

### `POST /cmd/`

- Reads `data.get("command")` from a free-form JSON object; an empty or missing value returns HTTP 400 with `No command provided`.
- Calls `subprocess.Popen(command, shell=True, stdout=PIPE, stderr=PIPE, text=True)` and then `communicate()`.
- The handler is declared `async` but the subprocess call blocks, so a long command stalls the event loop for every other request in the same worker.
- There is no timeout, no output limit, no exit-code field, and no working-directory or environment control.
- Because `shell=True`, pipes, redirections, command substitution, and shell metacharacters are interpreted by the service's shell.

### `GET /fs/list`

- Defaults to `path=/`, so an unauthenticated caller can enumerate the filesystem root.
- Rejects non-directories with HTTP 404 `Directory not found`.
- Returns names only; no sizes, modes, timestamps, or symlink targets.

### `GET /fs/download`

- Accepts any path the process can read and returns `FileResponse(path)`, which streams the file body.
- Rejects non-files with HTTP 404 `File not found`.
- Symlinks are followed by the operating system.

### `POST /fs/upload`

- Destination is `os.path.join(path, file.filename)` with no normalisation, no `realpath` check, and no confinement to `path`.
- A client-supplied filename containing `../` escapes the target directory; an absolute filename discards `path` entirely under `os.path.join` semantics. Both are arbitrary writes as the service user, subject only to OS permissions.
- The supplied directory must already exist; there is no `mkdir`.
- The file is written in 1 KiB chunks with `aiofiles`. There is no size cap, extension filter, or overwrite policy; an existing file is truncated and replaced.

### `DELETE /fs/delete`

- Uses `os.rmdir` for directories and `os.remove` for files.
- Directories must be empty; a non-empty directory raises an unhandled `OSError` and returns HTTP 500.
- No recursive delete, no trash, no confirmation, no path restriction.

### `POST /stream/`

- Iterates `request.stream()`, appends every chunk to a list, then joins the list into one `bytes` object.
- The upload is therefore fully buffered in RAM; the `StreamingResponse` only replays the already-materialised buffer.
- No size limit is enforced. A large or endless upload can exhaust process memory.
- The response media type is hardcoded `video/mp4` regardless of what was uploaded; there is no transcoding, storage, or range support.
- Any exception is returned as HTTP 500 with the exception text in `detail`.

## ⚙️ Configuration

`app/config.py` calls `load_dotenv()` at import and reads five environment variables. A `.env` file in the working directory is loaded if present; `.env` is gitignored.

| Variable | Default | Used by |
| :-- | :-- | :-- |
| `APP_NAME` | `P2P Utility` | FastAPI `title` |
| `VERSION` | `1.0.0` | FastAPI `version` |
| `DESCRIPTION` | `P2P utility for command execution, filesystem access, and video streaming` | FastAPI `description` |
| `HOST` | `0.0.0.0` | `python -m app` only |
| `PORT` | `8000` | `python -m app` only |

`HOST` and `PORT` are ignored when the app is started through the `uvicorn` CLI with `--host` and `--port`, which is the launch form shown in the previous README. The CLI flags win because `uvicorn.run` is never called in that mode.

There is no configuration for authentication, allowed commands, allowed roots, upload size, or CORS. Adding any of those requires code changes.

## 📁 Project Layout

```text
p2p-utility/
├── app/
│   ├── __main__.py             FastAPI app, three router mounts, optional uvicorn runner
│   ├── config.py               dotenv-backed APP_NAME/VERSION/DESCRIPTION/HOST/PORT
│   ├── routers/
│   │   ├── cmd.py              POST /cmd/
│   │   ├── filesystem.py       GET /fs/list, GET /fs/download, POST /fs/upload, DELETE /fs/delete
│   │   └── video_stream.py     POST /stream/
│   ├── services/
│   │   ├── cmd_service.py      subprocess.Popen(shell=True) + communicate()
│   │   ├── fs_service.py       os.listdir, FileResponse, aiofiles write, os.remove/os.rmdir
│   │   └── video_service.py    full-body buffering into StreamingResponse
│   └── utils/logger.py         module-level logger, referenced by nothing
├── tests/
│   ├── test_cmd.py             one echo test through /cmd/
│   ├── test_filesystem.py      one root-listing test through /fs/list
│   └── test_video_stream.py    four byte-echo tests through /stream/
├── .github/
│   ├── workflows/pytest.yaml   pytest on Python 3.8, 3.9, 3.10
│   ├── workflows/pylint.yml    pylint with --exit-zero (non-blocking)
│   └── dependabot.yml          daily grouped pip updates
├── requirements.txt            fastapi, uvicorn, aiofiles, python-dotenv, httpx (unpinned)
├── .gitignore                  Python/venv/VS Code/dotenv template
└── README.md                   this file
```

There is no `LICENSE`, no `Dockerfile`, no systemd unit, no `pyproject.toml`, and no lockfile. `httpx` is listed in `requirements.txt` but imported by no module.

## 🧪 Testing and CI

- The suite contains six tests: one `echo` through `/cmd/`, one `GET /fs/list?path=/`, and four `/stream/` byte-echo cases (single chunk, three chunks, empty body, 1 MB body).
- There are no tests for `/fs/download`, `/fs/upload`, `/fs/delete`, error paths, path traversal, or authentication (there is nothing to authenticate).
- The pytest workflow runs Python 3.8, 3.9, and 3.10. It installs `pytest`, `pytest-asyncio`, and `python-multipart` in addition to `requirements.txt` — the multipart dependency is supplied by CI rather than by the requirements file.
- The pylint workflow installs the same stack and runs `pylint --disable=R0903 --exit-zero ...`. `--exit-zero` makes lint findings non-blocking; the job cannot fail on code quality.
- Dependencies are unpinned, so CI resolves whatever versions are current at run time. The 3.8 job is the first to drift if a dependency drops that interpreter.
- Dependabot is configured for daily grouped pip updates with an open-PR limit of 10.

## ⚠️ Defects and Limitations

- **No authentication or authorization.** Every endpoint is open to any client that can reach the port; `/docs` and `/openapi.json` advertise the full surface.
- **Default bind is `0.0.0.0`.** The configuration default and the previous launch command both expose the service on all interfaces.
- **Arbitrary command execution.** `shell=True` with no allowlist, timeout, output cap, or exit-code reporting. The blocking call also stalls the async event loop.
- **Arbitrary filesystem access.** `list`, `download`, and `delete` accept absolute paths and `..` without a sandbox root.
- **Upload path traversal.** The destination is `os.path.join(path, file.filename)`; `../` in the filename escapes the directory, and an absolute filename replaces it. This is an arbitrary write primitive.
- **No CORS middleware.** Browser JavaScript cannot read cross-origin responses by default, but that is a browser policy, not server-side access control; non-browser clients are unrestricted.
- **`/stream/` is a memory sponge.** The full request body is accumulated in a list before a response is created; no size limit exists. The endpoint is a byte relay, not a video pipeline.
- **Upload route breaks startup without `python-multipart`.** The dependency is omitted from `requirements.txt`; FastAPI raises while defining the route, so the whole app fails to start, not just the upload endpoint.
- **Incomplete dependency list.** `requirements.txt` also omits the test dependencies, and lists `httpx` although no module imports it.
- **Minimal tests.** Upload, download, delete, traversal, and error behavior are untested.
- **Lint is non-blocking.** `pylint --exit-zero` cannot fail CI.
- **Unused logging setup.** `app/utils/logger.py` configures a logger that no router or service uses, so requests, commands, and uploads are not recorded.
- **No license.** See below.
- **No container or service hardening.** No Dockerfile, no unit file, no non-root runtime configuration, no reverse-proxy example.

## 📜 License

**No license file is present in this repository.**

Without a license, copyright law reserves all rights by default. No permission is granted to use, copy, modify, distribute, or sublicense this code. If you need a license, contact the repository owner; do not assume one because the repository is public.
