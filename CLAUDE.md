# Project Instructions

## Committing

- **Commit proactively, without being asked.** After you finish a logical unit of work, create a commit immediately. Do not wait for me to request it.
- A "logical unit of work" means: a feature or sub-feature is working, a bug is fixed, a refactor is complete, or tests for a change are passing. When in doubt, commit the smaller unit.
- Stage only the files relevant to that unit. Do not `git add .` blindly, check `git status` first and exclude unrelated changes.
- Use conventional commit messages: `feat:`, `fix:`, `refactor:`, `docs:`, `test:`, `chore:`. Keep the subject line under ~72 characters; add a body when the change needs explanation.
- **Never push to the remote unless I explicitly ask.** Local commits only.
- If a change touches unrelated concerns, split it into separate commits.
