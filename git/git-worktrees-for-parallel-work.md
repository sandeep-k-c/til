# Git worktrees let you work on multiple branches simultaneously

Instead of stashing and switching branches:

```bash
git worktree add ../feature-x feature-x
```

This creates a separate directory linked to the same repo but checked out on a different branch. You can run tests on `main` in one terminal and develop on `feature-x` in another.

Clean up when done:

```bash
git worktree remove ../feature-x
```

Game-changer when you need to context-switch without losing your place.
