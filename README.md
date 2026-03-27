# copilot_customizations

Custom agents for [GitHub Copilot CLI](https://docs.github.com/en/copilot).

The agent templates are based on the workflow described by Stavros Korokithakis at https://www.stavros.io/posts/how-i-write-software-with-llms/. The `junior-developer` agent was added separately.

## Installation

Copy the contents of `.copilot/agents/` into your project's `.copilot/agents/` directory. Copilot CLI picks them up automatically on next launch.

## Agents

All agents except `architect` are subagents (`user-invocable: false`) — they are invoked by other agents, not directly by the user.

### `architect`
**Model:** claude-opus-4.6

The entry point for all implementation work. Collaborates with the user to define requirements, then drives execution through the rest of the pipeline. Never writes source code itself — its only output is Task Brief files written to `thoughts/<topic>/NNN-<task-title>.md`. Delegates complex tasks to `@developer` and trivial tasks to `@junior-developer`. Returns to the user once reviewers have approved.

### `developer`
**Model:** claude-sonnet-4.6

Implements tasks as defined in a Task Brief file. Follows existing repository conventions, applies YAGNI, and validates work via `@test-runner` before requesting parallel review from both code reviewers. Iterates until both reviewers approve, then reports to `@architect`.

### `junior-developer`
**Model:** claude-haiku-4.5

Handles straightforward, well-scoped tasks assigned by `@architect`. Operates with a narrower mandate than `@developer`: follows existing patterns closely, escalates ambiguity early, and raises architectural concerns to `@architect` rather than resolving them independently. Uses the same review and validation loop as `@developer`.

### `code-reviewer`
**Model:** gpt-5.3-codex

Reviews the `git diff` for a completed task against its Task Brief. Outputs only actionable change requests covering correctness, security, simplicity, and test coverage. Approves to `@developer` and sends observations to `@architect`. Uses a GPT-based model to provide a perspective independent of the Claude-based implementers.

### `code-reviewerer`
**Model:** claude-opus-4.6

Identical review mandate to `@code-reviewer`, using a Claude-based model. Both reviewers must approve before a task is considered complete. The dual-reviewer setup with different model families provides independent signal on every change.

### `git-guy`
**Model:** claude-haiku-4.5

Handles git operations in two modes. In **summary mode**, produces a terse diff summary with risk hotspots for quick orientation on a change set. In **full mode**, handles all git housekeeping at the end of an implementation cycle: inspects pending working-tree changes, groups them into logical commits when changes span independent concerns, pushes to the remote, and opens a pull request. Discovers and populates any existing PR template; falls back to a composed description when none is found. Uses the GitHub CLI (`gh`) when available, otherwise prints a ready-to-open URL. Does not modify source files or force-push.

### `test-runner`
**Model:** claude-sonnet-4.6

Discovers and executes all quality checks configured in the repository — pre-commit hooks, linters, type checkers, and test suites. Determines the right commands from config files without guessing, preferring a single aggregator command when one exists. Reports a structured pass/fail result for each check and an overall verdict. Called by `@developer` and `@junior-developer` before they report completion, and optionally by `@code-reviewer` and `@code-reviewerer` to verify validation claims. Does not modify source files or install dependencies.

### `repo-scout`
**Model:** claude-sonnet-4.6

Scans an unfamiliar repository and produces a structured report covering stack, conventions, linting/testing commands, project structure, and do/don't patterns. Writes and maintains `ARCHITECTURE.md` at the repo root. Does not modify any other files, install dependencies, or access the network.
