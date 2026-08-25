# CREATING NEW REPOSITORIES

"git" is a version control system, used to track changes/modifications and manage a code base.

Q. What is a repository?

- repository acts as a warehouse for your codes to be tracked by git

- A repository is a folder that git tracks — it stores your code and every change ever made to it, so you can go back to any earlier version.

---

## 1. CREATE A NEW repository IN GitHub FOR YOUR project

Easy method:
i.
[https://github.com/ladridam/new](https://github.com/ladridam/new)<br>
![repoScreenSnap](image-1.png)

---

## 2. On your computer where the project is sitting locally

1. Initialize git <br>
   `git init`
2. Add files <br>
   `git add "file-name.extension" "another-file"`
   or add all files using `.` <- stands for all
   `git add .`
3. Commit them <br>
   `git commit -m "post a valid message related to updates, changes"`
   - [Optional: rename default branch to main] <br>
     `git branch -M main`
4. !! NOTE: `STEP-4` IS REQUIRED ONLY THE FIRST TIME <br>
   Connect local repo to github repo <br>
   `git remote add origin https://github.com/your-username/your-project-repo-name.git`
5. Push request <br>
   It means to commit all the changes to the `main` repo you have created
   `git push -u origin main` <br>
   here -u stands for --set-upstream

It tells Git to link your local branch to the remote branch you’re pushing to, so Git remembers the relationship for next time. Concretely, `git push -u origin main` pushes `main` to the `origin` remote and records `origin/main` as the upstream (tracking) branch for your local `main`.

The payoff is on future commands. Once the upstream is set, you can just run:

- ‎`git push` instead of ‎`git push origin main`

- ‎`git pull` instead of ‎`git pull origin main`

- ‎`git status` will also show how far ahead/behind you are relative to ‎`origin/main`

You typically only need ‎`-u` once per branch — the first time you push it. After that the tracking link persists.

### Here's how the above would look like for the first time

    git init
    git add .
    git commit -m "Initial commit"
    git remote add origin https://github.com/ladridam/project-name.git
    git push -u origin main
