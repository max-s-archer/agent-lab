# Validation Guide

## Purpose

Define how Phase 1 changes are checked. A command listed here is only an available or planned entry point; it is evidence only after it has actually run.

## Documentation changes

For documentation-only changes:

```text
git diff --check
```

Also inspect the changed Markdown links and confirm that bilingual counterparts describe the same behavior.

## Automated checks

For the simulated CLI implementation, run:

```text
uv run pytest
uv run ruff check .
```

The offline tests must verify request construction, successful response handling, tool declaration, missing configuration, transport failure, HTTP errors, malformed responses, and bounded tool execution without using the network.

## Real API validation

A real Model Studio call requires separate authorization. Its result must be recorded separately from offline tests. Logs and reports must not include `DASHSCOPE_API_KEY` or any API key value.

## Current evidence

### Offline checks

On 2026-10-15, the tool-calling slice was checked with:

```text
uv run pytest
uv run ruff check .
```

The environment resolved CPython 3.12.15. Pytest reported 27 passed, and Ruff reported all checks passed. Interactive and trace tests use simulated responses. Simulated responses do not open a network connection.

On 2026-11-11, the stop-status slice was checked with the same commands.
Pytest reported 31 passed, and Ruff reported all checks passed.
The added tests simulate `quit`, end of input, Ctrl+C, and one failed turn.
They do not open a network connection.

On 2026-11-11, the step-limit slice was checked with the same commands.
Pytest reported 32 passed, and Ruff reported all checks passed.
The added test reaches two model calls and expects a step-limit error.
It does not open a network connection.

### Real API smoke test

On 2026-10-15, one authorized Model Studio call was run:

```text
uv run agent-lab "Reply with exactly: pong"
```

The call used `qwen3.8-flash`, the confirmed compatible endpoint, and `DASHSCOPE_API_KEY` from the process environment. It returned `pong` with exit code 0. The credential value was not printed, logged, or committed. This direct-answer result does not replace the offline tests.

### Real tool-call smoke test

On 2026-10-15, one authorized tool-calling flow was run with the same model and credential variable. The prompt requested `calculate` to add 2 and 3.

The first model response requested `calculate` with operation `add`, left `2`, and right `3`. The local runtime returned `5`, and the second model response returned `result=5`. No credential value was recorded. This calculation result is separate from the offline tests.

### Real directory-list smoke test

On 2026-10-15, one authorized directory-list flow used `AGENT_LAB_WORKSPACE=/Users/v_zhangzheming/GitHubProjects/agent-lab`. The model requested `list_workspace_files` with relative directory `.`.

The local tool returned 11 repository-root file names and no file contents. The model's second response repeated those names. No credential value was recorded. This result is separate from the offline boundary tests.

### Real file-read smoke test

On 2026-10-15, one authorized command-line call used `AGENT_LAB_WORKSPACE=/Users/v_zhangzheming/GitHubProjects/agent-lab` and `fixtures/sample-read.txt`. The command returned the fixture text exactly and exited with code 0. It did not print a credential or read another file. This result is separate from the offline tests.

### Real interactive-session smoke test

On 2026-10-15, one authorized `agent-lab --interactive` process received two prompts and then `exit`. The first prompt supplied the code word `blue-heron`; the second asked for that code word, and the model returned `blue-heron`.

The history remained in the local process memory as a list capped at 8 messages. The process exited with code 0 and did not persist the conversation or print a credential. This result is separate from the offline tests.

### Real JSONL trace smoke test

On 2026-10-15, one authorized command returned `trace-ok` and wrote `traces/<run-id>.jsonl`. The file contained three events in order: request, response, and `run_finished` with status `completed`. Every event had the same run ID. The trace contained neither the API key nor an Authorization bearer value. The generated trace file remains gitignored and is not committed.
