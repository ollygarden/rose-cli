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
output is written to the job summary. A `review` also writes its findings as
JSON, prints that JSON at the end of the job log and exposes its path as the
`review-json` step output. This needs a Rose CLI release that supports `--output`; older versions
write no JSON and the step skips it. Self-hosted runs report their status to OllyGarden;
findings stay in the job output.

The log shows each phase and a line per minute while one runs. Set
`ROSE_VERBOSITY: verbose` in the job's `env` to also print every agent
session's text and tool calls.

## GitLab CI

Include the template with the same inputs as the GitHub Action, then extend
`.rose-<command>` in your job. Include it once per command to run several. Pin
`main` to a commit SHA if you want the template itself to stay fixed.

```yaml
include:
  - remote: https://raw.githubusercontent.com/ollygarden/rose-cli/main/templates/gitlab/rose.gitlab-ci.yml
    inputs:
      command: review
      ollygarden-api-key: $OLLYGARDEN_API_KEY
      openrouter-api-key: $OPENROUTER_API_KEY
  - remote: https://raw.githubusercontent.com/ollygarden/rose-cli/main/templates/gitlab/rose.gitlab-ci.yml
    inputs:
      command: fix
      ollygarden-api-key: $OLLYGARDEN_API_KEY
      openrouter-api-key: $OPENROUTER_API_KEY

rose-review:
  extends: .rose-review
  rules:
    - when: manual

rose-fix:
  extends: .rose-fix
  rules:
    - when: manual
```

Add `OLLYGARDEN_API_KEY` and `OPENROUTER_API_KEY` as masked CI/CD variables
(Settings → CI/CD → Variables). The inputs are the
same as the [Action inputs](#action-inputs).

The template sets `image`, `variables`, `script` and `artifacts`; overriding them
breaks it. Use `before_script` and `after_script` for your own steps. It runs on
Linux x64 runners, and the CLI's output is saved as the `rose-output.txt`
artifact. A `review` also saves its findings as the `rose-review.json` artifact
and prints that JSON at the end of the job log. Set the job variable
`ROSE_VERBOSITY: verbose` to print every agent session's text and tool calls.

## License

© OllyGarden, Inc. All rights reserved. Use is subject to OllyGarden's [Terms of Service](https://ollygarden.app/terms) or your written agreement with OllyGarden. See [LICENSE.md](LICENSE.md).
