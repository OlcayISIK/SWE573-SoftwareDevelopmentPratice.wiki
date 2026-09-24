# Basic Git Commands

A quick reference for the Git commands I use most often in day-to-day development.

## Setup

- `git init`: Create a new, empty Git repository in the current folder.
- `git clone <url>`: Copy (clone) an existing repository to your machine.

## Checking status and history

- `git status`: Show which files are changed, staged, or untracked.
- `git log`: Show the commit history.
- `git diff`: Show line-by-line changes that haven't been staged yet.

## Saving changes

- `git add <file>`: Stage a file so it will be included in the next commit (use `git add .` to stage everything).
- `git commit -m "message"`: Save the staged changes as a new commit with a message describing what changed.

## Working with branches

- `git branch`: List local branches.
- `git branch <name>`: Create a new branch.
- `git checkout <branch>` / `git switch <branch>`: Switch to a different branch.
- `git checkout -b <name>` / `git switch -c <name>`: Create a new branch and switch to it in one step.
- `git merge <branch>`: Merge another branch into the current one.

## Working with remotes

- `git pull`: Fetch changes from the remote repository and merge them into the current branch.
- `git push`: Upload your local commits to the remote repository.
- `git fetch`: Download changes from the remote without merging them.

## Undoing things

- `git restore <file>`: Discard uncommitted changes in a file.
- `git reset <file>`: Unstage a file without discarding its changes.
- `git stash`: Temporarily set aside uncommitted changes so you can switch context, then bring them back later with `git stash pop`.

## Further reading

I keep the official [Git Cheat Sheet](https://git-scm.com/cheat-sheet) bookmarked and refer back to it regularly in my day-to-day professional work: it's a handy one-page reference for commands beyond the basics above.
