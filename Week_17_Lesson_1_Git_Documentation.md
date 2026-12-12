# Week 17 – Lesson 1: Version Control with Git

## Activity Summary

**Project:** Week 10 PHP and MySQL student-record management project  
**Local project folder:** `C:\xampp\htdocs\week10`  
**GitHub repository:** https://github.com/geahid/WST-WEEK10-LAB  
**Primary branch:** `main`  
**Feature branch:** `feature-x`

This lesson used Git to track changes in the Week 10 project, practice branching and merge-conflict resolution, and publish the project to a private GitHub repository.

## Task 1 – Initialize and Track the Project

The Week 10 project was initialized as a Git repository. The `.gitignore` file was used to exclude local configuration and other files that should not be committed. A `config.example.php` template was included so the project has a configuration example without requiring the local configuration file to be committed.

The project history was organized into meaningful commits:

| Commit | Description |
|---|---|
| `2278666` | `chore: secure configuration and add database schemas` |
| `b7e5bad` | `feat: implement database connection and authentication` |
| `f953926` | `feat: implement student record management` |
| `6cc2f2a` | `docs: add enrollment workflows and lesson documentation` |

The commit history was checked using `git log --oneline`. The local `config.php` file was confirmed to be ignored by Git.

## Task 2 – Branching and Merge Conflict Resolution

A branch named `feature-x` was created from `main`. The same heading in `students.php` was changed differently on each branch:

- On `main`, the heading was changed to **Student Records**.
- On `feature-x`, the heading was changed to **Student Directory**.

The branches were merged to produce an intentional content conflict in `students.php`. The conflict was resolved manually by keeping **Student Directory** and removing the Git conflict markers.

The resolved PHP page was saved and tested in the browser at:

`http://localhost/week10/students.php`

The page loaded successfully after correcting the placement of `declare(strict_types=1);` so that it appeared immediately after the opening PHP tag.

The merge history includes these commits:

| Commit | Description |
|---|---|
| `7c87cec` | `feat: update students page heading` |
| `6bd9119` | `feat: rename students page heading` |
| `c9a7e9d` | `merge: resolve students page heading conflict` |
| `c9a2ab6` | `merge: resolve students page heading conflict` |

The conflict markers have these meanings:

- `<<<<<<< HEAD` marks the version from the current branch.
- `=======` separates the two conflicting versions.
- `>>>>>>> feature-x` marks the incoming version from the feature branch.

The selected heading was **Student Directory**. The conflict markers were removed, and the page was tested successfully in the browser.

## Task 3 – GitHub Repository and Pull Request Workflow

The project was published to the GitHub repository:

https://github.com/geahid/WST-WEEK10-LAB

The `feature-x` branch was pushed to GitHub. The remote `main` branch initially contained separate uploaded commits, so the histories were synchronized before pushing the local `main` branch.

The synchronization commit was:

- `1eb0156` – `merge: synchronize GitHub repository`

The final terminal verification showed:

- `main` tracking `origin/main`.
- `feature-x` tracking `origin/feature-x`.
- Both branches present locally and remotely.
- The latest `main` commit synchronized with `origin/main`.

A small documentation improvement was then prepared on a separate branch:

- Branch: `docs/project-readme`
- Change: added `README.md` with project setup instructions and security notes.
- Commit message: `docs: add project setup and security guide`

**Pull request completion:** The user confirmed that the remaining GitHub requirements were completed, including creating the pull request against `main`, adding two line-specific review comments (including a security observation), and merging the pull request.

## Commands Used for Verification

The following commands were used during the activity:

```powershell
git status
git log --oneline
git log --oneline --graph --all
git branch -a
git fetch origin
git push -u origin main
git push -u origin feature-x
git check-ignore -v config.php
git ls-files
```

## Reflection

This activity demonstrated how Git records project changes through meaningful commits and how branches allow separate versions of the same code to be developed. Creating an intentional merge conflict provided practice in identifying the current-branch and incoming-branch changes, choosing the intended result, and testing the resolved file. Publishing the project to GitHub and completing a pull-request review provided experience with remote branches, code review comments, and merging reviewed changes.

## Security Reminder

The local `config.php` file was ignored and was not listed among the locally tracked files during final verification. However, during the repository synchronization process, an earlier version of the GitHub repository was found to contain `week10/config.php` in its remote history. Removing a file from the latest version does not erase it from earlier Git commits.

If that historical file contained real database credentials, those credentials should be changed. Confirm that the GitHub repository is private and that no active secrets remain exposed in the repository history.

---

**Status:** The user confirmed completion of the Week 17 Lesson 1 activities and pull-request workflow.
