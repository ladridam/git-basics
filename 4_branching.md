# BRANCHING

Q. What is a branch?

- A branch is an independent line of development.
- `main` is the default/production branch — you don't edit it directly.
- Create a new branch for every feature/fix, so `main` stays clean and working.

---

## 1. Create a new branch

    git branch branch-name

[Example: `git branch add-login-page`]

---

## 2. Switch to the branch

    git checkout branch-name
        or (newer syntax)
    git switch branch-name

Shortcut — create AND switch in one step:

    git checkout -b branch-name

---

## 3. Check which branch you're on

    git branch

- current branch is marked with `*`

---

## 4. Work normally, then push the branch

    git add .
    git commit -m "message"
    git push -u origin branch-name

- `-u` sets upstream, so future pushes just need `git push`.

---

## 5. Delete a branch (once merged)

    git branch -d branch-name

- Use `-D` (capital) to force-delete an unmerged branch — be careful, this discards its commits.

---

Next module: merging your branch back into `main`.
