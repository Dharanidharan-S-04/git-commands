# 📝 Git Commands Cheatsheet (Basic → Advanced)

A handy reference guide for Git commands with explanations.

---

## 🔧 Basic Git Setup
```bash
git config --global user.name "Your Name"       # Set your Git username
git config --global user.email "your@example.com"  # Set your Git email
git config --list                               # Show all Git configurations
```

---

## 📂 Initialize / Clone Repositories
```bash
git init                                        # Create a new Git repository
git clone <repo_url>                            # Clone a remote repository
git status                                      # Show status of working directory
```

---

## ✍️ Add / Commit Changes
```bash
git add <file>                                  # Stage a specific file
git add .                                       # Stage all modified files
git commit -m "Your message"                    # Commit changes with a message
```

---

## 🌿 Branching
```bash
git branch                                      # List all branches
git branch <new_branch>                         # Create a new branch
git checkout <branch>                           # Switch to a branch
git switch <branch>                             # Modern way to switch branches
git switch -c <new_branch>                      # Create and switch to a new branch
```

---

## 🌍 Remote Operations
```bash
git remote -v                                   # Show remotes
git remote add origin <url>                     # Add a new remote origin
git push -u origin main                         # Push changes and set upstream
git fetch                                       # Fetch changes from remote (no merge)
git pull                                        # Fetch and merge changes from remote
```

---

## 🔀 Merging & Conflict Resolution
```bash
git merge <branch>                              # Merge a branch into current branch
git mergetool                                   # Launch merge conflict resolution tool
```

---

## 📜 View Commit History
```bash
git log                                         # Show full commit history
git log --oneline                               # Condensed log (short hash + message)
git log --oneline --graph                       # Log with branch graph
git log --oneline --graph --all                 # Graph log of all branches
git log <file>                                  # Show commit history for a file
git log --author="Your Name"                    # Filter by author
git log --since="2 weeks ago"                   # Filter by date
git log --grep="bugfix"                         # Filter by commit message content
```

---

## 🔎 Compare Changes
```bash
git diff                                        # Show unstaged changes
git diff <branch1> <branch2>                    # Show difference between branches
```

---

## ↩️ Undo / Revert
```bash
git reset HEAD <file>                           # Unstage a file
git checkout -- <file>                          # Discard changes in a file
git reset --hard HEAD                           # Revert working directory and index to last commit
```

---

## 🍒 Cherry-pick a Commit
```bash
git cherry-pick <commit_hash>                   # Apply a specific commit to current branch
git cherry-pick --continue                      # Continue after resolving conflicts
git cherry-pick --abort                         # Cancel the cherry-pick operation
```

---

## 📦 Stash Changes
```bash
git stash                                       # Stash changes for later use
git stash list                                  # View stashed changes
git stash apply                                 # Reapply last stashed changes
git stash drop                                  # Delete last stash
git stash pop                                   # Reapply and remove last stash
```

---

## 🏷️ Tags
```bash
git tag                                         # List tags
git tag v1.0                                    # Create a new tag
git push origin v1.0                            # Push tag to remote
```

---

## 🧹 Clean Untracked Files
```bash
git clean -n                                    # Show files to be removed (dry run)
git clean -f                                    # Remove untracked files
```

---

## ✏️ Rewriting History
```bash
git commit --amend                              # Edit the last commit
git rebase -i HEAD~3                            # Interactively rebase last 3 commits
git rebase <branch>                             # Reapply commits on top of another branch
```

---

## 🛠️ Advanced Tools
```bash
git blame <file>                                # Show who changed each line of a file
git reflog                                      # Show history of HEAD movements
git bisect start                                # Start binary search to find bug commit
git worktree list                               # Manage multiple working directories
```

---

## 🖥️ GUI Tools (Optional)
```bash
gitk                                            # Launch Git GUI (if installed)
```

---

✅ This cheatsheet covers **basic → advanced Git commands** with short explanations.
