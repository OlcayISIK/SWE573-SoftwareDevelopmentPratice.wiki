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

## Worked example: a typical feature from start to finish

1. Check what's changed:
   ```
   $ git status
   On branch main
   Changes not staged for commit:
     modified:   src/app.js
   ```

2. Create a branch for the work:
   ```
   $ git switch -c feature/login-page
   Switched to a new branch 'feature/login-page'
   ```

3. Stage and commit:
   ```
   $ git add src/app.js
   $ git commit -m "Add login page skeleton"
   [feature/login-page 4a1b2c3] Add login page skeleton
    1 file changed, 20 insertions(+)
   ```

4. Push the branch and open a pull request:
   ```
   $ git push -u origin feature/login-page
   ```

5. After the PR is merged, sync `main` and clean up the branch:
   ```
   $ git switch main
   $ git pull
   $ git branch -d feature/login-page
   ```

## Further reading

I keep the official [Git Cheat Sheet](https://git-scm.com/cheat-sheet) bookmarked and refer back to it regularly in my day-to-day professional work: it's a handy one-page reference for commands beyond the basics above.
