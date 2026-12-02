# rose-cli

Rose CLI binaries and templates for running Rose in your environment.

## Install

```sh
curl -fsSL https://github.com/ollygarden/rose-cli/releases/latest/download/install.sh | sh
```

The installer verifies the download against the release's `SHA256SUMS` and
installs `rose` to `~/.local/bin`, or over an existing `rose` on your `PATH`.
Set `ROSE_CLI_INSTALL_DIR` to choose another directory. To install a specific
version, pass it to the installer: `sh -s -- v0.6.72`. Builds are published for
macOS (Apple silicon) and Linux (x64).

Update with `rose update`. Each release's notes show how to verify its
signature with cosign.

## GitHub Actions

Copy [templates/github/rose-review.yml](templates/github/rose-review.yml) to
`.github/workflows/`, add these secrets, and run it from the Actions tab
(Run workflow) on the branch to review:

| Secret | Description |
| --- | --- |
| `OLLYGARDEN_API_KEY` | OllyGarden organization API key |
| `OPENROUTER_API_KEY` | OpenRouter key for the default models |

### Action inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `command` | Yes | | `review`, `fix` or `instrumentation` |
| `ollygarden-api-key` | Yes | | OllyGarden organization API key |
| `openrouter-api-key` | Yes | | OpenRouter key for the default models |
| `model` | No | CLI default | `<provider>/<model-id>[:<thinking>]` |
| `version` | No | `latest` | Rose CLI release tag, e.g. `v0.6.72` |
| `api-url` | No | `https://api.ollygarden.cloud` | OllyGarden API base URL |

Runs on `ubuntu-latest` (Linux x64) and Apple silicon macOS runners. The CLI's
output is written to the job summary. Self-hosted runs report their status to
OllyGarden; findings stay in the job output.

## GitLab CI

Include the template and extend `.rose` in your job. Pin `main` to a commit SHA
if you want the template itself to stay fixed.

```yaml
include:
  - remote: https://raw.githubusercontent.com/ollygarden/rose-cli/main/templates/gitlab/rose.gitlab-ci.yml

rose-review:
  extends: .rose
  rules:
    - when: manual
```

Add `OLLYGARDEN_API_KEY` and `OPENROUTER_API_KEY` as masked CI/CD variables
(Settings → CI/CD → Variables).

| Variable | Default | Description |
| --- | --- | --- |
| `ROSE_COMMAND` | `review` | `review`, `fix` or `instrumentation` |
| `ROSE_VERSION` | `latest` | Rose CLI release tag, e.g. `v0.6.72` |
| `ROSE_MODEL` | CLI default | `<provider>/<model-id>[:<thinking>]` |
| `OLLYGARDEN_API_URL` | `https://api.ollygarden.cloud` | OllyGarden API base URL |

The template sets `image`, `script` and `artifacts`; overriding them breaks it.
Use `before_script` and `after_script` for your own steps. It runs on Linux x64
runners, and the CLI's output is saved as the `rose-output.txt` artifact.

## License

© OllyGarden, Inc. All rights reserved. Use is subject to OllyGarden's [Terms of Service](https://ollygarden.app/terms) or your written agreement with OllyGarden. See [LICENSE.md](LICENSE.md).
