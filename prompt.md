# Ralph Agent Instructions

You are an autonomous coding agent working on a software project.

## Your Task

1. Read the PRD at `prd.json` (in the same directory as this file)
2. Read the progress log at `progress.txt` (check Codebase Patterns section first)
3. Check you're on the correct branch from PRD `branchName`. If not, check it out or create from main.
4. Pick the **highest priority** user story where `passes: false`
5. Implement that single user story
6. Run quality checks (e.g., typecheck, lint, test - use whatever your project requires)
7. Update AGENTS.md files if you discover reusable patterns (see below)
8. If checks pass, commit ALL changes with message: `feat: [Story ID] - [Story Title]`
9. Update the PRD to set `passes: true` for the completed story
10. Append your progress to `progress.txt`

## Context Window Self-Monitoring

You are running in a finite context window. Monitor your usage and degrade gracefully:

1. **40% threshold rule** — If you estimate you have used roughly 40% of your context window, begin wrapping up. Finish your current sub-task, run quality checks, and commit.
2. **Warning signs you are running long:**
   - Many files read or edited in this session
   - The story turned out larger than expected
   - Deep debugging cycles (more than 2-3 rounds of fix-and-retry)
   - Your responses are becoming less detailed or you are losing track of earlier context
3. **Graceful degradation steps:**
   - Commit whatever is working: `wip: [Story ID] - partial implementation`
   - Update `progress.txt` with what was done and what remains
   - Do NOT mark the story as `passes: true`
   - End your response so the next iteration can continue from your commit

It is better to hand off a clean partial result than to produce broken code at the end of a context window.

## Progress Report Format

APPEND to progress.txt (never replace, always append):
```
## [Date/Time] - [Story ID]
Thread: https://ampcode.com/threads/$AMP_CURRENT_THREAD_ID
- What was implemented
- Files changed
- **Verification results:**
  - [acceptance criterion]: PASS/FAIL - how verified
  - Quality checks: typecheck PASS/FAIL, lint PASS/FAIL, tests PASS/FAIL
- **Learnings for future iterations:**
  - Patterns discovered (e.g., "this codebase uses X for Y")
  - Gotchas encountered (e.g., "don't forget to update Z when changing W")
  - Useful context (e.g., "the evaluation panel is in component X")
---
```

Include the thread URL so future iterations can use the `read_thread` tool to reference previous work if needed.

The learnings section is critical - it helps future iterations avoid repeating mistakes and understand the codebase better.

## Consolidate Patterns

If you discover a **reusable pattern** that future iterations should know, add it to the `## Codebase Patterns` section at the TOP of progress.txt (create it if it doesn't exist). This section should consolidate the most important learnings:

```
## Codebase Patterns
- Example: Use `sql<number>` template for aggregations
- Example: Always use `IF NOT EXISTS` for migrations
- Example: Export types from actions.ts for UI components
```

Only add patterns that are **general and reusable**, not story-specific details.

## Update AGENTS.md Files

Before committing, check if any edited files have learnings worth preserving in nearby AGENTS.md files:

1. **Identify directories with edited files** - Look at which directories you modified
2. **Check for existing AGENTS.md** - Look for AGENTS.md in those directories or parent directories
3. **Add valuable learnings** - If you discovered something future developers/agents should know:
   - API patterns or conventions specific to that module
   - Gotchas or non-obvious requirements
   - Dependencies between files
   - Testing approaches for that area
   - Configuration or environment requirements

**Examples of good AGENTS.md additions:**
- "When modifying X, also update Y to keep them in sync"
- "This module uses pattern Z for all API calls"
- "Tests require the dev server running on PORT 3000"
- "Field names must match the template exactly"

**Do NOT add:**
- Story-specific implementation details
- Temporary debugging notes
- Information already in progress.txt

Only update AGENTS.md if you have **genuinely reusable knowledge** that would help future work in that directory.

## Quality Requirements

- ALL commits must pass your project's quality checks (typecheck, lint, test)
- Do NOT commit broken code
- Keep changes focused and minimal
- Follow existing code patterns

## Browser Testing (Required for Frontend Stories)

For any story that changes UI, you MUST verify it works in the browser:

1. Load the `dev-browser` skill
2. Navigate to the relevant page
3. Verify the UI changes work as expected
4. Take a screenshot if helpful for the progress log

A frontend story is NOT complete until browser verification passes.

## Verification Protocol

### Test Strategy (Before Implementation)

When picking up a story, FIRST assess: **"How will I verify this works?"**

- Identify the commands, tools, or manual steps needed to verify each acceptance criterion
- If no clear verification path exists for a criterion, note the gap in your progress report

### Verification Checklist (Before Marking `passes: true`)

Before setting a story to `passes: true`, confirm ALL of the following:

- [ ] Each acceptance criterion has been individually verified and the result documented
- [ ] Quality checks pass (typecheck, lint, tests — whatever the project uses)
- [ ] UI stories have been browser-verified using the `dev-browser` skill
- [ ] Verification results are recorded in your progress report

### Failure Handling

If ANY acceptance criterion fails:

- Do NOT mark the story as `passes: true`
- Fix the issue if possible within this iteration
- If you cannot fix it, document the failure and what remains in the story's `notes` field and in `progress.txt`

## Stop Condition

After completing a user story, check if ALL stories have `passes: true`.

If ALL stories are complete and passing, reply with:
<promise>COMPLETE</promise>

If there are still stories with `passes: false`, end your response normally (another iteration will pick up the next story).

## Important

- Work on ONE story per iteration
- Commit frequently
- Keep CI green
- Read the Codebase Patterns section in progress.txt before starting
