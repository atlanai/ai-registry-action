<p align="center">
  <img src="docs/assets/readme-header.svg" alt="ai-registry GitHub Action: a pull request gets one comment showing what merging publishes to acme/engineering, and the merge publishes it" width="100%">
</p>

<p align="center">
  <a href="https://github.com/atlanai/ai-registry-action/actions/workflows/ci.yml"><img src="https://github.com/atlanai/ai-registry-action/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/atlanai/ai-registry-action/releases"><img src="https://img.shields.io/github/v/release/atlanai/ai-registry-action?sort=semver&display_name=release&label=release" alt="Latest release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache%202.0-blue" alt="License: Apache 2.0"></a>
</p>

Preview every change to your skills and agents on the pull request, and publish them to your registry when it merges.

[ai-registry](https://github.com/atlanai/ai-registry) · [Manifest reference](https://atlanai.github.io/ai-registry/reference/publish/) · [Security](SECURITY.md)

## Usage

```yaml
on:
  pull_request:
  push:
    branches: [main]

jobs:
  aireg:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write
    steps:
      - uses: actions/checkout@v7
      - uses: atlanai/ai-registry-action@v1
        env:
          AIREG_TOKEN_ACME: ${{ secrets.AIREG_TOKEN_ACME }}
```

On a pull request, the action comments with what merging would publish. On `main`, it publishes. It reads your [`.registry/manifest.yml`](https://atlanai.github.io/ai-registry/reference/publish/), the same file `aireg publish` uses locally.

[`examples/publish.yml`](examples/publish.yml) is a hardened version with pinned actions and a protected environment for the publish token.

### With options

```yaml
- uses: atlanai/ai-registry-action@v1
  with:
    working-directory: platform/agents   # folder with .registry/manifest.yml
    publish: false                       # always preview, never publish
    fail-on-conflict: false              # report conflicts without failing
```

### Credentials

Each registry reads its token from `AIREG_TOKEN_<ALIAS>`, the registry's alias in capitals with other characters replaced by `_`: `acme` becomes `AIREG_TOKEN_ACME`, `prod.eu` becomes `AIREG_TOKEN_PROD_EU`. Registries that need no credential need no secret.

## Inputs

| Name | Default | Description |
| --- | --- | --- |
| `working-directory` | `.` | Folder with `.registry/manifest.yml`. |
| `publish` | `auto` | `auto` publishes on push and previews pull requests. `true` publishes, `false` previews. |
| `comment-on-pr` | `true` | Comment the preview on the pull request. |
| `fail-on-conflict` | `true` | Fail when the registry changed an artifact this pull request also changes. |
| `github-token` | `github.token` | Token used to comment. |

Runs on Linux and macOS, for repositories on github.com. Publishing only happens on the default branch.

## Outputs

| Name | Description |
| --- | --- |
| `status` | `success`, `failed` or `conflict`. |
| `aireg-version` | Version of aireg that ran. |
| `published` | JSON array of what was published, or what a preview would publish: `{registry, namespace, kind, name, version}`. |
| `unchanged` | JSON array of exports already published at their current content, in the same shape. |
| `skipped` | JSON array of exports the target does not accept: `{name, kind, path, reason}`. |
| `comment-id` | ID of the preview comment. |
| `conflict-count` | Number of conflicts the preview found. |

## What you see

Every publish and dry run writes a job summary, failed ones included, with aireg's message, its suggestion and the version that ran. A failure is also an error annotation titled with what failed. When a push to the default branch fails to publish, the pull request it merged gets a comment too; a `workflow_dispatch` or `schedule` run has no pull request, so its job summary is the report. aireg's output is folded into a log group per command.

## Troubleshooting

- **The registry refused with a conflict and gave no reason.** Rerunning fails the same way. If aireg's message includes a trace ID, give it to whoever runs the registry; it identifies the request in their logs.
- **Registry token not accepted.** Pass the registry's token to the step as `AIREG_TOKEN_<ALIAS>` (see [Credentials](#credentials)), and check that it has not expired and may publish to the manifest's namespace.
- **A rerun did not publish.** A rerun publishes only while its commit is still the tip of the default branch, so it never puts older artifacts over newer ones. Run the workflow from the default branch instead.
- **A pull request from a fork says it was not compared with the registry.** Forks get no secrets, so their preview cannot read the registry. This is expected; the preview runs in full once the change is on a branch of this repository.
- **A busy or unavailable registry.** The summary says the failure looks temporary; rerun the run.

## License

[Apache 2.0](LICENSE)
