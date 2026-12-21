# Changelog

Release Please collects notable changes from Conventional Commits. Versions follow
[Semantic Versioning](https://semver.org/).

## [0.4.0](https://github.com/Nsttt/lmsafe/compare/v0.3.0...v0.4.0) (2026-12-21)


### Features

* **server:** attach memory estimates to model details and store the operator's VRAM ([30a960b](https://github.com/Nsttt/lmsafe/commit/30a960b6e16ea94ccadd2918159a0001f11677cb))
* **server:** cap download bandwidth with a weekly schedule ([c7e066e](https://github.com/Nsttt/lmsafe/commit/c7e066e984bae2ee44830e517bc7aa8a7dc04f26))
* **server:** send update, download and failure notifications to a webhook, ntfy or Apprise ([b98e112](https://github.com/Nsttt/lmsafe/commit/b98e11255695ed13ab822bcac8b117a4d3056c24))
* **server:** stage archive updates and commit them all at once ([5e0614c](https://github.com/Nsttt/lmsafe/commit/5e0614c211319e96c5893e9be32df78f0755df19))
* **shared:** add the notification settings contract and webhook payload ([9696edf](https://github.com/Nsttt/lmsafe/commit/9696edf923cda0dcd5b96b02c6f932006d4d4536))
* **shared:** estimate the memory a model needs to run ([9f3452c](https://github.com/Nsttt/lmsafe/commit/9f3452c21c00363a4f4bd29e04dae294c5517cfb))
* **web:** add a Notifications section to Settings ([975ab89](https://github.com/Nsttt/lmsafe/commit/975ab89e63dd74468a6c4782942088f6ebb1ec03))
* **web:** edit the bandwidth schedule and show the limit in force ([5bd3df3](https://github.com/Nsttt/lmsafe/commit/5bd3df3ad14a6b4f051ad50e3e434cf1116a7f78))
* **web:** show memory estimates, GGUF quant fits and a GPU memory setting ([0f008ab](https://github.com/Nsttt/lmsafe/commit/0f008abfb54985caf9a66e78f8ece468361e4e81))
* **web:** show updates in progress with resume and discard ([b96bc24](https://github.com/Nsttt/lmsafe/commit/b96bc24b9e77cfacaac3ec9cfab9ba3098198392))


### Bug Fixes

* **server:** check base64 query values and scrub receiver reason phrases in notifications ([52acb7a](https://github.com/Nsttt/lmsafe/commit/52acb7a7ccb0643b3579303e7b68a8d93fb87b96))
* **server:** check free space before an update deletes anything ([96ae853](https://github.com/Nsttt/lmsafe/commit/96ae853c40a4b7a827b58fb3362f349518ce6bbd))
* **server:** decode each escape run on its own when checking notification URLs ([59cc01c](https://github.com/Nsttt/lmsafe/commit/59cc01c23033a7a4d88f6e0f25c6fb5d9d6cfdc7))
* **server:** decode notification URL escapes like a query parser when checking for credentials ([1d7c37c](https://github.com/Nsttt/lmsafe/commit/1d7c37cd88093233d9901c7123e82419cfaaa0c3))
* **server:** redact notification fields before serializing and check URLs as fetch sends them ([9d519ab](https://github.com/Nsttt/lmsafe/commit/9d519ab589a2a2c1109db82547eb9021e3968613))

## [0.3.0](https://github.com/Nsttt/lmsafe/compare/v0.2.0...v0.3.0) (2026-12-20)


### Features

* **server:** serve an MCP endpoint with OAuth sign-in and API tokens ([ae45212](https://github.com/Nsttt/lmsafe/commit/ae4521227bdef725010d8c1612d4782eb92392f4))
* **web:** add MCP access to Settings and a consent screen for app sign-in ([1eb18e2](https://github.com/Nsttt/lmsafe/commit/1eb18e2e31b62591d29fe27321b3574ebea55138))


### Bug Fixes

* **server:** check the OAuth resource parameter in linear time ([92b2e8a](https://github.com/Nsttt/lmsafe/commit/92b2e8a91b15e76e63c68ae3587e490157c259d0))
* **server:** revoke an OAuth grant when a spent refresh token is reused ([eb9149c](https://github.com/Nsttt/lmsafe/commit/eb9149cc2dc55efb89cd82e54622d077120de15a))
* **site:** enable workers.dev URLs for branch previews ([4eec01f](https://github.com/Nsttt/lmsafe/commit/4eec01f8ed2a5535235773dace8c43b7073bd4c3))

### [MCP access](https://github.com/Nsttt/lmsafe#agents-and-scripts-mcp)

- An MCP endpoint at `/mcp` (Streamable HTTP) so agents can do everything the web app does:
  search the Hub, archive, update, verify, repair, move and delete archives, steer jobs, and
  manage stores and the Hugging Face token.
- MCP clients sign in with your LMSafe account: LMSafe is their OAuth 2.1 authorization server
  (discovery, dynamic client registration, PKCE, rotating refresh tokens), and a signed-in user
  approves each app with full or read-only access on a consent screen.
- **Settings → MCP access** lists every connected app and token with who approved it and when it
  was last used, revokes them, and creates tokens (shown once) for scripts that can't sign in.

## [0.2.0] - 2026-12-20

### Changed

- OpenID Connect is now optional. Password sign-in is the default: set `LMSAFE_PASSWORD`, or
  create the admin password in the browser on first run when no sign-in method is configured.
  A password created on first run is stored hashed and can be changed in Settings (which signs
  out other password sessions); `LMSAFE_PASSWORD` replaces it if it is forgotten. Once OIDC is
  configured, only `LMSAFE_PASSWORD` keeps a password beside it.
- `LMSAFE_LOCAL_PASSWORD` is now `LMSAFE_PASSWORD`, which turns password sign-in on by itself.
  The 0.1 pair (`LMSAFE_LOCAL_LOGIN=true` with `LMSAFE_LOCAL_PASSWORD`) still works; a password
  that 0.1 had switched off stays off.
- Password checks are counted against the per-IP lockout before they run, and at most two run
  at once, so bursts of guesses can't get past the limit or tie up the file I/O threads.

### Fixed

- Blank values in `.env` (such as the empty OIDC lines in `.env.example`) are treated as unset
  instead of failing validation at startup.

## [0.1.0] - 2026-12-19

The first release.

### Discover

- Browse the Hugging Face Hub the way huggingface.co does: trending, most downloaded, most
  liked, recently updated or created, with search and infinite scroll.
- Models filter by task and library; datasets filter by modality, row count, file format
  and task. Entries show author avatars, size, recency, downloads and likes, plus whether
  the repo is already in your safe.
- Model and dataset pages with the rendered card, files, license and tags. Paste a
  huggingface.co link or `owner/name` to open one directly.

### Archive

- Archive a whole model or dataset, or pick individual files. Stores are directories on
  any disk; downloads that wouldn't fit are refused up front.
- Resumable, parallel HTTP Range downloads that survive pauses, restarts, dropped
  connections and stalled CDNs. Partial files never appear in the archive.
- Every file is verified against the Hub's hashes and repaired once if corrupt. Update
  checks show a per-file diff and fetch only what changed.
- Jobs can be paused, resumed, cancelled, retried and reprioritised, with live progress.
- Each archive carries a `.lmsafe.json`, so a store can be rescanned to rebuild the catalog.

### Self-hosting

- Sign-in through any OpenID Connect identity provider, with group
  restrictions, plus an opt-in local password for break-glass access.
- First-run setup for the required Hugging Face token, verified before it is saved.
- Runs on local disks, NFS and SMB shares, FUSE mounts and Docker Desktop: SQLite picks
  its journal and locking from the filesystem, a second instance on the same database is
  refused, and unreachable shares show as such instead of hanging the app.
- Multi-arch container image (`linux/amd64`, `linux/arm64`) at `ghcr.io/nsttt/lmsafe`,
  running as a non-root user with a healthcheck and graceful shutdown.

[0.2.0]: https://github.com/Nsttt/lmsafe/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/Nsttt/lmsafe/releases/tag/v0.1.0
