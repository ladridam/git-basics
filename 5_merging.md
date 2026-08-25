# MERGING

Q. What is merging?

- Merging takes the changes from one branch and combines them into another (usually into `main`).

---

## 1. Switch to the branch you want to merge INTO

    git checkout main

- You merge changes into your current branch — always double check you're on the right one.

---

## 2. Merge the other branch

    git merge branch-name

Two outcomes:

- **Fast-forward** — `main` hasn't changed since you branched off; Git just moves `main`'s pointer forward.
- **3-way merge** — `main` has new commits too; Git creates a new merge commit combining both histories.

---

## 3. Merge conflicts (when Git can't decide)

Happens when the same lines were changed on both branches. Git will pause and mark the file:

    <<<<<<< HEAD
    (code from main)
    =======
    (code from branch-name)
    >>>>>>> branch-name

STEPS to resolve:
i. Open the file, manually pick/edit the correct code, remove the `<<<<<<<`, `=======`, `>>>>>>>` markers <br>
ii. `git add file-name` <br>
iii. `git commit` (completes the merge)

---

## 4. Push the merged result

    git push

---

## 5. Clean up

    git branch -d branch-name

- Deletes the branch locally now that it's merged.
- To remove it from GitHub too: `git push origin --delete branch-name`

---

Note: on GitHub, this is often done via a **Pull Request** (compare `branch-name` -> `main`, review, then click "Merge") instead of merging locally — worth a quick live demo alongside the terminal steps above.
