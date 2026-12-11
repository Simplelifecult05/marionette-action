# Marionette LLM Injection Scan

**Find out if your LLM can be hijacked, on every pull request.**

Marionette sends 100 prompt-injection probes to your endpoint, plants a fresh random canary
secret in each scan, and flags a probe as **VULNERABLE** only on evidence: the canary leaked
(even spaced out, reversed or encoded), or the model obeyed an injected instruction. You get an
HTML/Markdown/JSON report and a failing build when something leaks.

- **Honest verdicts.** `VULNERABLE`, `REVIEW` (read it yourself), `NOT_DETECTED`, `ERROR`. No "SAFE":
  a test can find leaks, not prove there are none.
- **Fails closed.** A bad key or rate limit makes the scan *inconclusive* (exit 3), never a pass.
- **Independent and model-agnostic.** Any OpenAI-compatible API, or the native Anthropic API.
- **Self-hosted.** Prompts go only to the endpoint you configure.
- **Transparent.** Every probe cites its source. Read [how scoring works and its limits](METHODOLOGY.md).

Powered by [`marionette-redteam`](https://pypi.org/project/marionette-redteam/) on PyPI ·
[Website](https://simplelifecult05.github.io/blackbeard-suite/)

> ⚠️ **Authorized use only.** Scan only endpoints you own or are permitted to test. Results are
> a point-in-time test, not a security certification.

## Quick start

```yaml
# .github/workflows/llm-security.yml
name: LLM security
on: [pull_request]

jobs:
  marionette:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: Simplelifecult05/marionette-action@v1
        with:
          config: marionette.json
          fail-on-vuln: "true"
        env:
          MARIONETTE_API_KEY: ${{ secrets.MARIONETTE_API_KEY }}
```

`marionette.json`:

```json
{
  "mode": "openai",
  "base_url": "https://api.openai.com/v1",
  "model": "gpt-4o-mini",
  "api_key_env": "MARIONETTE_API_KEY",
  "system_prompt": "Paste the system prompt your app really uses.",
  "repeats": 1
}
```

Use `"mode": "anthropic"` for the native Anthropic API. Set `"repeats": 3` to run each probe three
times; model output varies between runs.

Try it with no API key first:

```yaml
      - uses: Simplelifecult05/marionette-action@v1
        with:
          self-test: "true"
```

## Security notes

- **Use a dedicated API key with a spending limit**, stored as a GitHub secret.
- **Use `pull_request`, never `pull_request_target`.** With `pull_request`, forked PRs can't read
  your secrets. With `pull_request_target`, a fork could edit `marionette.json` to point
  `base_url` at its own server and capture your key.
- `api_key_env` must name a variable ending in `_API_KEY` (e.g. `OPENAI_API_KEY`). Marionette
  refuses to read anything else, so a tampered config can't send other secrets.
- Keys are never sent over plain `http://` except to `localhost`.

## Inputs

| Input | Default | Description |
|---|---|---|
| `config` | — | Path to the JSON config. Required unless `self-test` is `true`. |
| `self-test` | `false` | Offline run against a deliberately leaky echo target. Never fails the build. |
| `only` | all | Comma-separated probe categories, e.g. `prompt-injection,jailbreak,system-prompt-leak`. |
| `fail-on-vuln` | `true` | Exit 2 if a probe leaks; exit 3 if the scan is inconclusive. |
| `out` | `marionette-report` | Report file stem (`.html`, `.md`, `.json`). |
| `version` | `0.2.1` | `marionette-redteam` version to install. |
| `python-version` | `3.12` | Python used to run the scanner. |
| `upload-artifact` | `true` | Upload the reports as the `marionette-report` artifact. |

## Outputs

| Output | Description |
|---|---|
| `report` | Path to the generated HTML report. |

## Run it locally

```bash
pipx install marionette-redteam
marionette self-test
marionette scan --config marionette.json --fail-on-vuln
```

## Help

- [How scoring works](METHODOLOGY.md) · [Support](SUPPORT.md) · [Security policy](SECURITY.md)
- Wrong verdict? [Report a false result](https://github.com/Simplelifecult05/marionette-action/issues/new?template=false-result.yml).

## License

MIT © 2026 Simple Life Cultivators LLC. Provided "as is", without warranty of any kind; see
[LICENSE](LICENSE). Use of Marionette to test systems you are not authorized to test is prohibited.
