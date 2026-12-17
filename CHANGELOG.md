# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Security

- Bump vite to 7.3.8 (via vitest ^3.2.4) to fix CVE-2026-140097 / GHSA-p4f5-76q4-ffq7 in the dev server (WYREAI-2194).

### Changed

- **Docker image now runs on Node.js 26 (`node:26-alpine`); Node.js 22 is the minimum.** Node.js 20 reached end of life on 2026-04-30. This releases the Node 26 base image bump merged in #6.
- Release images are now signed with cosign keyless signing (Sigstore, GitHub OIDC), by digest. The release workflow pin moves to `WYRE-AI/reusable-workflows@4c8ca03`, and the caller grants `actions: read` where it was missing. See "Verifying the image" in the README.

### Fixed

- **The HTTP transport no longer exits on a malformed request (WYREAI-741).** The request
  target was parsed against the client-supplied `Host` header, and a value that does not parse
  (or a target such as `//`) threw inside the request listener before authentication. The
  target is now parsed against a fixed base, so `Host` is no longer consulted, and a target
  that still cannot be parsed gets a `400` JSON response while the server keeps running.

### Added
- Initial release: MCP server for Time Doctor's employee time-tracking API.
- Company tools: `timedoctor_list_companies`, `timedoctor_get_company`.
- User tools: `timedoctor_list_users`, `timedoctor_get_user`, `timedoctor_check_invitation`.
- Project tools: `timedoctor_list_projects`, `timedoctor_get_project`.
- Task tools: `timedoctor_list_tasks`, `timedoctor_get_task`.
- Activity/stats tools: `timedoctor_get_worklog`, `timedoctor_get_timeuse_stats`.
- Transparent JWT login exchange and re-login on rejection (`POST /api/1.0/login`) wrapping every tool call.
