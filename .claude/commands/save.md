---
description: Save changes to Git repository (add, commit, push)
---

Perform a complete Git workflow to save and push changes to the repository:

1. Run `git status` to see what files have changed
2. Run `git diff` to see the actual changes in detail
3. Analyze the changes and automatically generate a clear, descriptive commit message based on what was modified
4. Run `git add .` to stage all changes
5. **ALWAYS ask the user for confirmation** on the generated commit message before proceeding. Show the proposed message and ask if they want to:
   - Proceed with this message
   - Edit/modify the message
   - Cancel the commit
6. Once confirmed, run `git commit` 
7. Run `git push` to push changes to the remote repository
8. Show success confirmation with commit hash and pushed branch

IMPORTANT:
- ALWAYS run `git diff` to analyze changes before generating commit message
- ALWAYS ask for user confirmation before committing
- Generate descriptive commit messages based on actual changes
- If there are no changes to commit, inform the user
- Handle any errors gracefully (e.g., merge conflicts, authentication issues)
- Never commit without user approval of the message
