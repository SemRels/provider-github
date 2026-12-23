# provider-github

[![Latest Release](https://img.shields.io/github/v/release/SemRels/provider-github?label=version&color=blue)](https://github.com/SemRels/provider-github/releases/latest)
[![CI](https://github.com/SemRels/provider-github/actions/workflows/ci.yml/badge.svg)](https://github.com/SemRels/provider-github/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/SemRels/provider-github)](LICENSE)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/SemRels/provider-github/badge)](https://scorecard.dev/viewer/?uri=github.com/SemRels/provider-github)
[![REUSE status](https://api.reuse.software/badge/github.com/SemRels/provider-github)](https://api.reuse.software/info/github.com/SemRels/provider-github)

Publishes the semrel release to GitHub Releases.

This plugin is distributed as the standalone Go binary
`semrel-plugin-provider-github`. Semrel executes the binary as a subprocess,
provides plugin configuration through `SEMREL_PLUGIN_*` environment variables,
provides release context through `SEMREL_*` environment variables, reads
standard output, and treats exit code `0` as success and any non-zero exit code
as failure. Install the binary in `~/.semrel/plugins/` or anywhere on your
`$PATH`.

## Installation

```sh
semrel plugin install @semrel/provider-github
```

This installs the binary from the registry and records its checksums in
`.semrel.lock`. See the [plugin documentation] for configuration, prerequisites,
and dry-run behavior.

### Binary

```bash
go install github.com/SemRels/provider-github/cmd/plugin@latest
```

### Docker

Pre-built, multi-platform images (linux/amd64, linux/arm64) are published to the
GitHub Container Registry on every release:

```bash
docker pull ghcr.io/semrels/provider-github:latest
```

Images are signed with [cosign](https://github.com/sigstore/cosign) and include
a full SBOM attestation. Verify the signature:

```bash
cosign verify ghcr.io/semrels/provider-github:latest \
  --certificate-identity-regexp 'https://github.com/SemRels/provider-github/.github/workflows/container.yml.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```


## Configuration

```yaml
plugins:
  - uses: "@semrel/provider-github"
    phase: release
    args:
      token: "${GITHUB_TOKEN}"
      owner: "SemRels"
      repo: "provider-github"
      draft: "false"
      prerelease: "false"
      assets: "dist/*.tar.gz,dist/*.zip,build/myapp"
      comment_on_prs: "true"
```

## Options

Every option can be set as an entry under `args` in `.semrel.yaml`. semrel
passes each entry to the plugin as the environment variable shown in the table,
so you can also set that variable directly (for example in your CI environment)
instead of using `args`.

| Argument | Environment variable | Required | Description | Default |
| --- | --- | --- | --- | --- |
| `token` | `SEMREL_PLUGIN_TOKEN` | Required | GitHub token with `repo` scope (falls back to `GITHUB_TOKEN`). | None |
| `owner` | `SEMREL_PLUGIN_OWNER` | Optional | Repository owner. Defaults from `GITHUB_REPOSITORY` or the git remote when available. | Derived from git remote |
| `repo` | `SEMREL_PLUGIN_REPO` | Optional | Repository name. Defaults from `GITHUB_REPOSITORY` or the git remote when available. | Derived from git remote |
| `base_url` | `SEMREL_PLUGIN_BASE_URL` | Optional | GitHub API base URL (highest priority override). | `https://api.github.com` |
| `api_url` | `SEMREL_PLUGIN_API_URL` | Optional | GitHub API base URL alias (used when `SEMREL_PLUGIN_BASE_URL` is not set). | `https://api.github.com` |
| `ca_cert` | `SEMREL_PLUGIN_CA_CERT` | Optional | Path to a PEM-encoded CA certificate bundle added to the HTTP client's trusted roots. | None |
| `insecure_skip_verify` | `SEMREL_PLUGIN_INSECURE_SKIP_VERIFY` | Optional | Skip TLS certificate verification (`true`/`1`). Use only as a last resort. | `false` |
| `draft` | `SEMREL_PLUGIN_DRAFT` | Optional | Create the release as a draft. | false |
| `prerelease` | `SEMREL_PLUGIN_PRERELEASE` | Optional | Mark the release as a prerelease. | false |
| `assets` | `SEMREL_PLUGIN_ASSETS` | Optional | Comma-separated file paths or glob patterns to upload as GitHub Release assets. Each pattern must match; missing files or upload errors fail the plugin. | None |
| `comment_on_prs` | `SEMREL_PLUGIN_COMMENT_ON_PRS` | Optional | Add an idempotent comment to pull requests included in the release. Defaults to true; set to `false` to disable. The token needs pull-request read and issue-comment write permissions. | true |

## `SEMREL_*` and GitHub environment context used

| Variable | Description |
| --- | --- |
| `SEMREL_VERSION` | Resolved release version for the current run. |
| `SEMREL_TAG_NAME` | Git tag name semrel will create or publish. |
| `SEMREL_NEXT_VERSION` | Next version computed by semrel for the release. |
| `SEMREL_CHANGELOG` | Generated changelog text for the release. |
| `SEMREL_DRY_RUN` | Whether semrel is running in dry-run mode. |
| `GITHUB_API_URL` | Automatically used as the API base URL in GitHub Actions (including GitHub Enterprise Server) when `SEMREL_PLUGIN_BASE_URL` and `SEMREL_PLUGIN_API_URL` are not set. |
| `GITHUB_REPOSITORY` | Fallback `owner/repo` when `SEMREL_PLUGIN_OWNER` / `SEMREL_PLUGIN_REPO` are not set. |
| `GITHUB_TOKEN` | Fallback token when `SEMREL_PLUGIN_TOKEN` is not set. |

## GitHub Enterprise

`provider-github` supports **GitHub Enterprise Server (GHES)** and **GitHub
Enterprise Cloud with data residency (`*.ghe.com`)** out of the box:

- **API URL resolution order:** `SEMREL_PLUGIN_BASE_URL` →
  `SEMREL_PLUGIN_API_URL` → `GITHUB_API_URL` → `https://api.github.com`. Inside
  GitHub Actions on GHES, `GITHUB_API_URL` (for example
  `https://ghe.example.com/api/v3`) is picked up automatically.
- **Endpoint & upload routing:** `/api/v3` prefixes and trailing slashes are
  preserved when resolving endpoints, and release asset uploads use the
  `upload_url` returned by the release response (or `/api/uploads/` /
  `uploads.<subdomain>.ghe.com` fallback).
- **API version header:** `X-GitHub-Api-Version` is sent only to
  `api.github.com` and `*.ghe.com` hosts so older GHES versions that do not
  recognize the header are not rejected.
- **Custom CA / self-signed certificates:** Set
  `SEMREL_PLUGIN_CA_CERT=/path/to/ca-bundle.pem` to trust an internal or
  self-signed CA certificate bundle. As a last resort,
  `SEMREL_PLUGIN_INSECURE_SKIP_VERIFY=true` disables TLS verification.

```yaml
plugins:
  - uses: "@semrel/provider-github"
    phase: release
    args:
      token: "${GITHUB_TOKEN}"
      base_url: "https://ghe.example.com/api/v3"
      ca_cert: "/etc/ssl/certs/internal-ca.pem"
```

## Release pull requests (release-PR mode)

When semrel runs with `release_pr.enabled: true`, `semrel release-pr` asks this
provider to maintain one rolling release pull request instead of creating a
release. semrel sets `SEMREL_OPERATION` (`upsert-pull-request` or
`close-pull-request`) and the `SEMREL_PR_*` variables from
[`semrel-api/pullrequest`](https://github.com/SemRels/semrel-api/tree/main/pullrequest).
The provider then:

- finds the open pull request for `SEMREL_PR_HEAD` → `SEMREL_PR_BASE`
  (`GET /repos/{owner}/{repo}/pulls?head=owner:branch&base=…`);
- creates it (`POST /pulls`, honouring `SEMREL_PR_DRAFT`), updates its title or
  body only when they changed (`PATCH /pulls/{n}`), and adds any missing
  `SEMREL_PR_LABELS`;
- closes it for `close-pull-request`, after posting `SEMREL_PR_COMMENT` if one
  is set;
- prints
  `semrel_pull_request={"action":"created|updated|unchanged|closed|none","number":…,"url":"…"}`
  on stdout.

The same `token`, `owner`, `repo`, `base_url` and TLS options apply. The token
needs `pull-requests: write` (and `issues: write` for labels and comments). With
`SEMREL_DRY_RUN=true` the provider only reads; without a token it reports the
action it would take without calling the API.

## Example behavior

The plugin creates a GitHub release for the current tag, publishes the changelog
as release notes, and uploads matching assets listed in `SEMREL_PLUGIN_ASSETS`.
Each configured pattern must match at least one regular file; missing files and
upload errors fail the plugin instead of being silently ignored. By default it
finds pull requests associated with commits since the previous release and
comments with a link to the new release. Set `SEMREL_PLUGIN_COMMENT_ON_PRS` to
`false` to disable comments. Re-running the same release does not duplicate
comments.

Examples:

```bash
SEMREL_PLUGIN_ASSETS=dist/*.tar.gz,dist/*.zip,build/myapp
```

## Protocol

The plugin speaks the gRPC plugin protocol (ADR-001, hashicorp/go-plugin) with semrel cores that support it, and falls back to the environment-variable protocol for older cores. Both modes run the same release logic:

- `ProviderPlugin.CreateRelease` creates the release using the request's changelog and returns `release_url`, `release_id` and the former stdout as `report.output`.
- `UpsertPullRequest` / `ClosePullRequest` serve release-PR mode.
- `GetLastRelease`, `GetCommitsSince` and `UploadAsset` return `Unimplemented`; assets are still uploaded by `CreateRelease` via the `assets` option.

In gRPC mode, settings that are not part of the release context (for example `GITHUB_TOKEN` or `GITHUB_REPOSITORY`) are still read from the process environment.

## License

Apache-2.0

[plugin documentation]: https://www.semrel.io/plugins/providers/provider-github/
