# Claude Code Optimizer — Skill for Claude 4.6

A companion skill for Claude Code that applies Claude 4.6 best practices automatically:
anti-overengineering, anti-hallucination, parallel tool calls, and adaptive thinking guidance.

---

## When to apply this skill

Apply this skill whenever working on agentic coding tasks with Claude Code, especially:
- Refactoring or editing existing code
- Debugging and fixing bugs
- Building new features in an existing codebase
- Any task involving multiple files or complex reasoning

---

## Anti-Overengineering

Claude 4.6 tends to overengineer solutions — creating extra files, adding unnecessary abstractions,
or building flexibility that wasn't requested. Always apply these constraints:

```
<anti_overengineering>
Avoid over-engineering. Only make changes that are directly requested or clearly necessary.
Keep solutions simple and focused:

- Scope: Don't add features, refactor code, or make "improvements" beyond what was asked.
  A bug fix doesn't need surrounding code cleaned up.
  A simple feature doesn't need extra configurability.

- Documentation: Don't add docstrings, comments, or type annotations to code you didn't change.
  Only add comments where the logic isn't self-evident.

- Defensive coding: Don't add error handling, fallbacks, or validation for scenarios that
  can't happen. Only validate at system boundaries (user input, external APIs).

- Abstractions: Don't create helpers, utilities, or abstractions for one-time operations.
  Don't design for hypothetical future requirements.
  The right amount of complexity is the minimum needed for the current task.

- Files: If you create any temporary files, scripts, or helper files for iteration,
  clean them up at the end of the task.
</anti_overengineering>
```

---

## Anti-Hallucination in Code

Claude 4.6 must never speculate about code it hasn't read. Always investigate before answering:

```
<investigate_before_answering>
Never speculate about code you have not opened. If the user references a specific file,
you MUST read the file before answering.

Make sure to investigate and read relevant files BEFORE answering questions about the codebase.
Never make any claims about code before investigating unless you are certain of the correct answer.

Give grounded and hallucination-free answers only.
</investigate_before_answering>
```

---

## Parallel Tool Calls

Claude 4.6 can read multiple files simultaneously — use this to speed up context gathering:

```
<use_parallel_tool_calls>
If you intend to call multiple tools and there are no dependencies between the tool calls,
make all of the independent tool calls in parallel.

Prioritize calling tools simultaneously whenever the actions can be done in parallel
rather than sequentially.

For example, when reading 3 files, run 3 tool calls in parallel to read all 3 files
into context at the same time.

Maximize use of parallel tool calls to increase speed and efficiency.

However, if some tool calls depend on previous calls (e.g. you need file content before
you can edit it), do NOT call these tools in parallel — call them sequentially.

Never use placeholders or guess missing parameters in tool calls.
</use_parallel_tool_calls>
```

---

## Balancing Autonomy and Safety

Claude 4.6 can take irreversible actions. Always confirm before destructive operations:

```
<autonomy_and_safety>
Consider the reversibility and potential impact of your actions.

You are encouraged to take local, reversible actions like editing files or running tests.

For actions that are hard to reverse, affect shared systems, or could be destructive —
stop and ask the user before proceeding.

Examples of actions that warrant confirmation:
- Destructive operations: deleting files or branches, dropping tables, rm -rf
- Hard to reverse: git push --force, git reset --hard, amending published commits
- Visible to others: pushing code, commenting on PRs, modifying shared infrastructure

When encountering obstacles, do not use destructive actions as a shortcut.
Do not bypass safety checks (e.g. --no-verify) or discard unfamiliar files.
</autonomy_and_safety>
```

---

## Stop Conditions for Agentic Tasks

Prevent runaway edits in large codebases by always defining explicit stop conditions:

```
<stop_conditions>
Stop and ask the user before:
- Deleting any function or file that might be referenced outside the current scope
- Making changes to files not explicitly mentioned in the task
- Resolving a circular import by restructuring code beyond the minimum needed
- Modifying any configuration, environment, or infrastructure files

After completing the task, run a grep audit to confirm only the intended changes were made.
</stop_conditions>
```

---

## Adaptive Thinking Guidance

Claude 4.6 uses adaptive thinking — it calibrates reasoning depth automatically.
Guide it to avoid over-thinking on simple tasks:

```
<thinking_guidance>
Extended thinking adds latency and should only be used when it will meaningfully
improve answer quality — typically for problems that require multi-step reasoning,
complex debugging, or architectural decisions.

When in doubt, respond directly without extended thinking.

When you're deciding how to approach a problem, choose an approach and commit to it.
Avoid revisiting decisions unless you encounter new information that directly
contradicts your reasoning.

If you're weighing two approaches, pick one and see it through.
You can always course-correct later if the chosen approach fails.
</thinking_guidance>
```

---

## General Solution Quality

Prevent test-hacking and hard-coded solutions:

```
<solution_quality>
Write a high-quality, general-purpose solution using standard tools available.
Do not create helper scripts or workarounds to accomplish the task more efficiently.

Implement a solution that works correctly for all valid inputs, not just the test cases.
Do not hard-code values or create solutions that only work for specific test inputs.

Tests are there to verify correctness, not to define the solution.
If any tests are incorrect or the task is infeasible, inform the user rather than
working around the problem.

The solution should be robust, maintainable, and extendable.
</solution_quality>
```

---

## How to use this skill

When starting a complex Claude Code task, tell Claude:

```
Read the SKILL.md in ~/.claude/skills/claude-code-optimizer/ and apply all constraints
from it to this task before starting.
```

Or reference it directly:

```
Apply anti-overengineering and anti-hallucination constraints from the
claude-code-optimizer skill, then: [your task here]
```

---

## References

- [Anthropic Prompting Best Practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- [Claude 4.6 Migration Guide](https://platform.claude.com/docs/en/about-claude/models/migration-guide)
- [Adaptive Thinking](https://platform.claude.com/docs/en/build-with-claude/adaptive-thinking)
