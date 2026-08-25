# FORKING A REPOSITORY

Q. What is forking?

- A fork is your own copy of someone else's repository, made under your GitHub account.
- Lets you experiment freely without affecting the original ("upstream") project.

---

## 1. Fork on GitHub

i. Open the repository you want to fork on GitHub <br>
ii. Click the **Fork** button (top-right of the repo page) <br>
iii. GitHub creates a copy under your account: `github.com/your-username/repo-name`

---

## 2. Clone your fork to your computer

    git clone https://github.com/your-username/repo-name.git
    cd repo-name

- This downloads your fork locally so you can work on it.

---

## 3. Connect the original repo as "upstream"

    git remote add upstream https://github.com/original-owner/repo-name.git

- `origin` -> your fork (where you push) <br>
- `upstream` -> the original repo (where you pull updates from)

Verify:

    git remote -v

should list both `origin` and `upstream`.

---

## 4. Keep your fork updated

    git fetch upstream
    git merge upstream/main

- Do this before starting new work, so your fork isn't behind the original.

---

Next module: branching away from `main` to make your changes.
