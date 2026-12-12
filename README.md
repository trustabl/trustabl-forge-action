# Trustabl Forge: pre-coding reliability skill

Keep a pre-coding reliability skill in your repo, up to date with Trustabl's rules. [Trustabl Forge](https://github.com/trustabl/agent-reliability-skills) reads your dependency manifests (`package.json`, `pyproject.toml`, `requirements.txt`, `go.mod` and others), finds the agent SDKs you use and writes a `SKILL.md` built from Trustabl's detection rules for exactly those SDKs. Coding agents such as Claude Code then follow those rules while they write code.

Supported SDKs include the Claude Agent SDK, OpenAI Agents SDK, Google ADK, MCP, LangChain/LangGraph, CrewAI, Pydantic AI, Vercel AI SDK and AutoGen. It makes no model call and needs no API key.

## Usage

Refresh the skill every week and open a pull request when the rules change:

```yaml
name: Forge
on:
  schedule:
    - cron: "0 3 * * 1"
  workflow_dispatch:

permissions:
  contents: write
  pull-requests: write

jobs:
  forge:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: trustabl/trustabl-forge-action@v0.1.1
        id: forge
      - if: steps.forge.outputs.changed == 'true'
        uses: peter-evans/create-pull-request@v7
        with:
          branch: trustabl-forge
          title: Update the Trustabl pre-coding skill
          commit-message: Update the Trustabl pre-coding skill
          body: "Covers: ${{ steps.forge.outputs.sdks }}. Rules: ${{ steps.forge.outputs.rules-version }}."
```

The skill goes to `.claude/skills/trustabl-pre-coding/SKILL.md`. Set `output` to write it somewhere else.

### SDKs not in a manifest yet

```yaml
      - uses: trustabl/trustabl-forge-action@v0.1.1
        with:
          policy: mcp,openai_sdk
          lang: python,typescript
```

## Your own skill is safe

Forge stamps every file it writes (`<!-- generated: ... -->`). If the output path already holds a file without that stamp, the action leaves it alone and fails with a message, so a hand-written skill is never overwritten.

## Inputs

| Input | Default | Description |
|---|---|---|
| `path` | `.` | Repository directory to read manifests from. |
| `policy` | | Extra SDK categories, comma separated (for example `mcp,openai_sdk`). |
| `lang` | | Extra languages, comma separated (`python`, `typescript`, `go`). |
| `output` | `<path>/.claude/skills/trustabl-pre-coding/SKILL.md` | Where to write the skill. |
| `fail-on-no-sdk` | `true` | Fail when no supported agent SDK is found. `false` only warns. |
| `version` | `latest` | Trustabl analyzer release to run (Forge is `trustabl forge`). `latest` resolves the newest release at run time; set an exact tag such as `v0.1.18` to pin one. |

## Outputs

| Output | Description |
|---|---|
| `skill-path` | Path of the written `SKILL.md`. |
| `sdks` | SDKs the skill covers. |
| `rules-version` | Rules version the skill was built from. |
| `changed` | `true` when the content differs from the file that was there (the generated date is ignored). |

## How it installs Forge

By default (`version: latest`) the action runs the newest [Trustabl analyzer](https://github.com/trustabl/agent-reliability-analyzer/releases) release, so new releases are picked up automatically with no change to this action. `latest` is resolved at run time from the redirect at `.../releases/latest`, not the GitHub API, so it is not subject to API rate limits, and it never picks a prerelease. The resolved version is printed in the step log (`Trustabl version: v0.1.18 (resolved from latest)`). If `latest` cannot be resolved the step fails with a clear message.

The download is checked against that release's `checksums.txt` before it runs. A mismatch stops the job. It runs on Linux, macOS and Windows runners.

To pin the analyzer for reproducible results, set the version:

```yaml
      - uses: trustabl/trustabl-forge-action@v0.1.1
        with:
          version: v0.1.18
```

## Related

- [Trustabl](https://github.com/marketplace/actions/trustabl-fix-agent-reliability-issues): scan agent, tool and MCP-server code for reliability issues.
- [Trustabl Probe](https://github.com/trustabl/trustabl-probe-action): network allow list and readiness check for agent tools.
- [trustabl.ai](https://trustabl.ai)

## License

Apache-2.0
