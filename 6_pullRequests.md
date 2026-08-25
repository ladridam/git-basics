# PULL REQUESTS (PRs)

Q. What is a Pull Request?

- A PR is a request to merge changes from one branch (often on your fork) into another repo's branch (often the original's `main`).
- It's how you propose changes for review before they get merged — the standard way to contribute on GitHub.
- Different from `git merge`: merge happens locally on your machine; a PR happens on GitHub and lets others review, comment, and approve first.

---

## 1. Push your branch first

    git push -u origin branch-name

- PRs are opened from a branch that already exists on GitHub — push it before opening one.

---

## 2. Open the PR on GitHub

i. Go to your repo (or your fork) on GitHub <br>
ii. GitHub usually shows a **"Compare & pull request"** banner right after a push — click it <br>
iii. Or manually: **Pull requests** tab -> **New pull request**

---

## 3. Set base and compare

- **base**: the branch you want to merge INTO (e.g. `original-owner/repo:main`)
- **compare**: your branch with the changes (e.g. `your-username/repo:branch-name`)

- For a fork -> original repo PR, GitHub auto-detects this direction — double-check it before submitting.

---

## 4. Add details and submit

i. Write a clear title + description (what changed, why) <br>
ii. Click **Create pull request**

---

## 5. Review and merge

- Reviewers can comment, request changes, or approve.
- Once approved (and checks pass, if any): click **Merge pull request** on GitHub.
- GitHub offers 3 merge styles: **Merge commit**, **Squash and merge**, **Rebase and merge** — Merge commit is the default and closest to what `git merge` does locally.

---

## 6. After merging

    git checkout main
    git pull
    git branch -d branch-name

- Sync your local `main` and clean up the now-merged branch.

---

Note: this is the GitHub-side counterpart to Module 5 (Merging) — same end result, but with a review step in between.
