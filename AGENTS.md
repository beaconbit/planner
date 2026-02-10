# Session: Planning

## Context
- Directory: /home/ubuntu/Planning
- Created: Tue 10 Feb 2026 06:32:41 PM NZDT
- Session ID: Planning

## Workflow
1. Check available work: `bd ready`
2. Create new tasks: `bd create "Task title" -t task -p 1 --description "Details"`
3. Update status: `bd update <id> --status in_progress`
4. Close when done: `bd close <id>`
5. End session: `<leader>bl` or `:BeadsLand`

## Current Focus
Describe what you're working on here...

## Notes
- Use `<leader>br` to see available tasks
- Use `<leader>bc` to add new tasks
- Use `<leader>bs` to change sessions

## Landing the Plane (Session Completion)

**When ending a work session**, you MUST complete ALL steps below. Work is NOT complete until `git push` succeeds.

**MANDATORY WORKFLOW:**

1. **File issues for remaining work** - Create issues for anything that needs follow-up
2. **Run quality gates** (if code changed) - Tests, linters, builds
3. **Update issue status** - Close finished work, update in-progress items
4. **PUSH TO REMOTE** - This is MANDATORY:
   ```bash
   git pull --rebase
   bd sync
   git push
   git status  # MUST show "up to date with origin"
   ```
5. **Clean up** - Clear stashes, prune remote branches
6. **Verify** - All changes committed AND pushed
7. **Hand off** - Provide context for next session

**CRITICAL RULES:**
- Work is NOT complete until `git push` succeeds
- NEVER stop before pushing - that leaves work stranded locally
- NEVER say "ready to push when you are" - YOU must push
- If push fails, resolve and retry until it succeeds
