# QwenClawBench cookbook — WIP continuation notes

Temporary notes for working on Valen-Team/Roller#208: one reproducible cookbook for
QwenClawBench. Remove this file before opening the upstream pull request.
Do not put environment-specific paths, endpoints, API keys, hostnames, company
details, or personal usernames in the cookbook, commit history, or PR.

## Goal

Add one cookbook under `examples/cookbook/` covering a small QwenClawBench subset:
prepare, run, and report commands; the files a run produces; and the real report
output. Every command in the cookbook must have actually been run, with real
output. List the cookbook in `examples/README.md` (and `examples/README.en.md` if
appropriate), and pass:

```bash
python -m pytest
ruff check
ruff format --check
```

Reference issue: https://github.com/Valen-Team/Roller/issues/208

## Pinned benchmark data

- Repository: https://github.com/SKYLENAGE-AI/QwenClawBench.git
- Revision: `ca8af7f914f76082b4c27c21481da2495a5d5125`
- 100 tasks across 8 domains.
- Only `task_00036_find_largest_file_in_downloads_directory` is judge-free and can
  be scored without an OpenAI-compatible judge. The other 99 tasks require the
  judge.
- Suggested local checkout:

```bash
git clone https://github.com/SKYLENAGE-AI/QwenClawBench.git "$HOME/.benchmarks/qwenclawbench-v1.1"
git -C "$HOME/.benchmarks/qwenclawbench-v1.1" checkout ca8af7f914f76082b4c27c21481da2495a5d5125
```

## Judge-free smoke task

- Task ID: `task_00036_find_largest_file_in_downloads_directory`
- Domain: `System Operations and Administration`
- Expected largest text-like file: `annual_sales_report_2024.csv`
- The task workspace contains `.pdf`, `.zip`, and `.png` files that must be
  excluded from the text-like comparison.
- Required deliverable: `downloads/text_file_size_report.txt` containing the
  largest text-like filename, its exact byte size, and a comma-separated line of
  the text-like files considered.
- Grader checks tool inspection, filtering, winner, exact byte size in chat,
  report file contents, and consistent communication.

## Roller flow and script notes

The wrapper is `scripts/run-qwenclawbench.sh`; it runs:

1. `roller bench export qwenclawbench`
2. `roller collect --harness openclaw ...`
3. `roller bench report <run_dir> --output <run_dir>/report.json`

Minimum environment:

```bash
QWENCLAW_ROOT="$HOME/.benchmarks/qwenclawbench-v1.1"
MODEL="<provider>/<model>"
MODEL_CONFIG="$HOME/qwenclawbench-models.json"
OUTPUT_ROOT="/tmp/qwenclawbench-runs"
RUN_NAME="qwenclawbench-smoke"
RUNS_PER_TASK=1
TASK_IDS="task_00036_find_largest_file_in_downloads_directory"
QWENCLAW_REQUIRE_JUDGE=0
./scripts/run-qwenclawbench.sh --no-cache-trace
```

Useful optional variables: `ROLLER_BIN`, `PARALLEL`, `OPENCLAW_MAX_TOKENS`,
`RETRIES`, `CATEGORIES`.

### Known pitfalls

- The script uses Bash 4+ syntax (e.g. lowercase parameter expansion). On macOS,
  `/bin/bash` is 3.2; run it with a newer Bash.
- If the host virtualenv is not usable in a Linux test container, point
  `ROLLER_BIN` at an executable Roller install built for that environment.
- OpenClaw 2026.11.10 rejects Roller's default cache-trace setting
  (`diagnostics.cacheTrace.filePath`). Pass `--no-cache-trace` to `collect`.
  Roller tolerates the separate `logging.redactSensitive` and
  `agents.defaults.heartbeat` validation warnings.
- OpenClaw's agent calls can take longer than the default gateway timeout while
  the model is loading or generating. `--openclaw-model-request-timeout` and
  `--openclaw-max-tokens` are available on `collect`; the wrapper exposes
  `OPENCLAW_MAX_TOKENS`.
- The model config should use an env placeholder for the API key and should not
  contain a real endpoint. Example shape:

```json
{
  "mode": "merge",
  "providers": {
    "local": {
      "baseUrl": "<your-openai-compatible-base-url>",
      "apiKey": "${LOCAL_API_KEY}",
      "api": "openai-completions",
      "models": [
        { "id": "<model-id>", "name": "<model-label>" }
      ]
    }
  }
}
```

- Wire tracing rewrites the injected provider `baseUrl` to a Roller-owned local
  proxy on an ephemeral port. When testing with sibling Docker containers, make
  sure OpenClaw's container can reach that proxy (for example, run Roller in a
  Linux container sharing the host network namespace and Docker socket). Do not
  put any of these test addresses in the final cookbook.

### Local model constraints observed

- Ollama's default 4096-token context was too small for OpenClaw's prompt and
  tool catalog; the model request failed.
- A derived 32K-context local model accepted the request, but the prompt includes
  a large 65-tool catalog and the local model's first response took about 875 s
  and returned HTTP 502. This is a local-hardware/model capacity problem, not a
  Roller export/collect/report failure.
- Next attempt should use a faster OpenAI-compatible endpoint with enough context,
  or reduce the OpenClaw tool surface before running the judge-free task.

## Status

- [x] Pinned QwenClawBench checkout identified.
- [x] Export of the 100-task dataset verified; single-task export verified.
- [x] Wrapper flow and output layout inspected.
- [ ] Get one real successful judge-free run of `task_00036...` through OpenClaw.
- [ ] Capture the generated `downloads/text_file_size_report.txt` and the real
      `report.json` output for the cookbook.
- [ ] Write `examples/cookbook/qwenclawbench-*` and add it to the README indexes.
- [ ] Add any appropriate tests and pass pytest/ruff checks.
- [ ] Sanitize all public files, explain the change/value, and get explicit user
      approval before committing, pushing, opening a PR, or posting upstream.

## Acceptance checklist from issue #208

- One QwenClawBench cookbook in the same shape as
  `examples/cookbook/zerobench-claude-code`.
- Prepare, run, and report commands for a small subset.
- Real generated files and real report output shown.
- No environment endpoint, key, hostname, or private detail appears.
- Cookbook listed in `examples/README.md`.
