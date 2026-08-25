# UNDOING MISTAKES

Q. Why does this matter?

- Mistakes are normal — wrong file staged, bad commit message, committed too early, etc.
- Git keeps history, so almost everything is reversible. Knowing HOW is what builds confidence.

---

## 1. Check what's going on first

    git status

- Always run this before undoing anything — it tells you exactly what's staged, unstaged, or committed.

---

## 2. Unstage a file (undo `git add`)

    git restore --staged file-name

- File stays changed, just moves back to "unstaged." <br>
- Older Git versions: `git reset file-name` does the same thing.

---

## 3. Discard changes in a file (undo edits, NOT staged yet)

    git restore file-name

- ⚠️ This permanently discards uncommitted changes to that file — no undo after this.

---

## 4. Fix the last commit

Wrong commit message:

    git commit --amend -m "correct message"

Forgot to add a file to the last commit:

    git add forgotten-file
    git commit --amend --no-edit

- `--amend` replaces the last commit entirely — only use it if that commit hasn't been pushed yet.

---

## 5. Undo a commit (already committed, not pushed)

Keep the changes, just remove the commit:

    git reset --soft HEAD~1

Discard the commit AND its changes completely:

    git reset --hard HEAD~1

- `--hard` is destructive — the changes are gone. Use with care.

---

## 6. Undo a commit that's already pushed / shared

    git revert commit-hash

- Creates a NEW commit that undoes the changes from `commit-hash`, keeping history intact.
- Safer than `reset` for anything already pushed or shared with others — never rewrite shared history.

---

## Quick decision guide

| Situation | Command |
|---|---|
| Wrong file staged | `git restore --staged file-name` |
| Unwanted edits, not staged | `git restore file-name` |
| Last commit message/content wrong (not pushed) | `git commit --amend` |
| Want to undo last commit, keep changes | `git reset --soft HEAD~1` |
| Want to undo last commit, discard changes | `git reset --hard HEAD~1` |
| Already pushed / shared with others | `git revert commit-hash` |

---

Golden rule: `reset` rewrites history (fine locally, risky once pushed) — `revert` adds new history (always safe to share).
