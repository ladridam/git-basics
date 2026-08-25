# .gitignore

Q. What is `.gitignore`?

- A plain text file that tells Git which files/folders to NEVER track.
- Common candidates: dependency folders, build output, secrets/env files, OS/editor junk.
- Without it, you risk committing huge folders (like `node_modules`) or leaking secrets (like `.env` with API keys).

---

## 1. Create the file

In your project's root folder (same level as `.git`):

    touch .gitignore

- Must be named exactly `.gitignore` (leading dot, no filename before it).

---

## 2. Add patterns to ignore

Open it in any text editor and add one pattern per line:

    node_modules/
    .env
    *.log
    dist/
    .DS_Store

- `folder/` -> ignores the whole folder <br>
- `*.log` -> ignores every file ending in `.log` <br>
- exact filename -> ignores that specific file

---

## 3. Commit the `.gitignore` file itself

    git add .gitignore
    git commit -m "Add .gitignore"

- Yes, you track the `.gitignore` file — it's the *rules* it points to that get skipped.

---

## 4. IMPORTANT: it only works on untracked files

- If a file was already committed BEFORE it was added to `.gitignore`, Git keeps tracking it — adding the pattern won't remove history.
- To stop tracking a file that's already committed (without deleting it locally):

      git rm --cached file-name

  then commit that removal.

---

## 5. Starter templates

- GitHub maintains ready-made `.gitignore` templates per language/framework: [github.com/github/gitignore](https://github.com/github/gitignore)
- When creating a new repo on GitHub (`github.com/new`), there's also a **"Add .gitignore"** dropdown — pick your stack and it's generated for you.

---

Tip: add `.gitignore` right at Module 2, Step 1 (right after `git init`) — before your first `git add .` — so nothing unwanted gets staged in the first place.
