## Installation Check

1.1 Check for git in your system

    How?

    A. If you are on linux based OS or macOS
    i. Open terminal
    ii. type out:
                    "git --version"
        returns the version of git if it is installed on your device.

    B. If you are Windows based OS
    i. Open cmd prompt/powershell
    ii. type out:
                    "git --version"

    C. If you want to check for the location where git has been installed on your computer:

    On linux/macOS terminal:
                                            "which git"
    On Windows cmd/powershell:
                                            "where git"

---

1.2 If git is not installed

    A. for macOS:
        "brew install git"
    B. for Ubuntu:
        "sudo apt install git" or "sudo apt update && sudo apt install git"
    C. for Windows 10/11
        i. check if winget (Windows package manager) is present:
        "winget --version"
        ii. If winget is present:
        "winget install --id Git.Git -e --source winget"

PRE-REQUISITES
i. Make sure you have a user account on GitHub
ii. Remember the "user-name" and the "user-email"

---

1.3 Setup locally:
On your terminal / cmd prompt:

- STEP 1:
  <br>`git config --global user.name "user-name"`
  <br>[Example: `git config --global user.name "ladridam"` ]
- STEP 2:
  <br>`git config --global user.email "user-email"`
  <br>[Example: `git config --global user.email "myemail@gmail.com"`]

Key points:

- `--global` applies the setting to all repos for your user (stored in `~/.gitconfig`).
- Use it for your default identity.

- Omit `--global` (or use `--local`) inside a specific repo to override just that repo
  — handy when you use a different email for work vs. personal projects.
- Local settings are stored in the repo’s `.git/config` and take precedence over global.

---

1.4 Verify

i. "git config --global user.name"

- should return your username on GitHub

ii. "git config --global user.email"

- should return your user-email used

---
