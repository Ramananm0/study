# TOOL-01 — Git and GitHub for Embedded Engineers
**Module:** Tools and Debugging | **Time:** ~2 hours | **Level:** Beginner

---

## Learning Objectives
- Understand Git's internal model (not just commands)
- Daily Git workflow for embedded projects
- GitHub: repos, branches, pull requests, issues
- Git for firmware — what to commit and what to ignore
- GitHub Actions for automated firmware build (CI/CD)

---

## 1. What Is Git?

Git is a **distributed version control system**.
Every developer has the full history locally.

```
Without Git:
  firmware_v1.c
  firmware_v1_final.c
  firmware_v1_final_REAL.c
  firmware_v1_final_REAL_USE_THIS.c   ← chaos

With Git:
  firmware.c   ← one file, full history tracked
  git log → see every change ever made, by whom, when, why
```

---

## 2. Core Concepts

```
Repository (repo) = project folder tracked by Git
Working directory = files you're editing now
Staging area      = changes ready to commit (the "waiting room")
Commit            = a snapshot of staged changes with a message
Branch            = a parallel line of development
Remote            = a copy of the repo (e.g. GitHub)
```

```
WORKFLOW:
                   Stage         Commit
Working Dir ──────────────► Staging ──────────────► Local Repo
   (edit files)                                         │
                                                        │ push
                                                        ▼
                                                   GitHub (Remote)
```

---

## 3. Setup (One Time)

```bash
git config --global user.name "Ramananm0"
git config --global user.email "ramananm9@gmail.com"
git config --global core.editor "code --wait"   # use VSCode as editor
git config --global init.defaultBranch main

# Verify
git config --list
```

---

## 4. Daily Workflow

### Start a new project
```bash
# Option A: start locally, push to GitHub
mkdir my_firmware
cd my_firmware
git init                     # creates .git folder
git remote add origin git@github.com:Ramananm0/my_firmware.git
git push -u origin main

# Option B: clone from GitHub
git clone git@github.com:Ramananm0/stm32f7_terrain_bot.git
cd stm32f7_terrain_bot
```

### Daily work loop
```bash
# 1. See what changed
git status                   # which files are modified?
git diff                     # what exactly changed?
git diff Core/Src/app.c      # diff a specific file

# 2. Stage changes
git add Core/Src/app.c       # stage one file
git add Core/Src/            # stage a folder
git add .                    # stage everything (use carefully)
git add -p                   # interactively choose changes to stage

# 3. Commit
git commit -m "Add IMU calibration timeout after 5s"
# Good commit message: what changed AND why, in 50 chars

# 4. Push to GitHub
git push origin main
git push                     # shorthand if tracking set

# 5. Pull latest from team
git pull                     # fetch + merge
git pull --rebase            # fetch + rebase (cleaner history)
```

---

## 5. Branching — Work Without Breaking Things

```bash
# Create and switch to a new branch
git branch feature/lcd-display     # create branch
git checkout feature/lcd-display   # switch to it
# or one command:
git checkout -b feature/lcd-display

# Work on your feature...
# edit, add, commit...

# Push branch to GitHub
git push -u origin feature/lcd-display

# See all branches
git branch             # local only
git branch -a          # local + remote

# Merge branch back to main (after review)
git checkout main
git merge feature/lcd-display
git push

# Delete branch after merge
git branch -d feature/lcd-display          # local
git push origin --delete feature/lcd-display  # remote
```

---

## 6. .gitignore — What NOT to Commit

Create `.gitignore` in your project root:

```
# STM32CubeIDE build artifacts
Debug/
Release/
*.d
*.o
*.a

# Generated files
*.elf
*.bin
*.hex
*.map
*.lst

# IDE config (optional — some teams commit these)
.settings/
.cproject
.project

# OS files
.DS_Store
Thumbs.db

# Python cache
__pycache__/
*.pyc
*.pyo

# Compiled binary (usually commit .hex for releases though)
build/

# Secrets (NEVER commit these)
*.key
*.pem
secrets.h
credentials.json
```

DO commit:
- All source files (.c, .h, .py)
- Makefile, CMakeLists.txt
- .ioc file (CubeMX project)
- startup_*.s, linker script *.ld
- README.md

---

## 7. Undoing Things

```bash
# Undo uncommitted changes to a file
git checkout -- Core/Src/app.c        # restore to last commit
git restore Core/Src/app.c           # newer syntax

# Unstage a file (keep changes, just un-add)
git reset HEAD Core/Src/app.c
git restore --staged Core/Src/app.c  # newer syntax

# Undo last commit (keep changes in working dir)
git reset --soft HEAD~1

# Undo last commit (discard changes — DANGEROUS)
git reset --hard HEAD~1

# Revert a commit (safe — creates new "undo" commit)
git revert abc1234

# See history
git log                              # full log
git log --oneline                    # compact
git log --oneline --graph --all      # branching diagram
git log --oneline -10                # last 10 commits

# See what a specific commit changed
git show abc1234
```

---

## 8. GitHub Features

### Issues — Bug Tracker
```
Create Issue: "UART DMA rx buffer overflows at >115200 baud"
- Add labels: bug, hardware, uart
- Assign to yourself
- Reference in commit: "Fix UART DMA buffer size, closes #14"
```

### Pull Requests — Code Review
```
1. Push your branch to GitHub
2. GitHub shows "Compare & pull request" button
3. Write PR title and description
4. Request reviewers
5. Reviewers comment, you fix issues, push again
6. Merge when approved
```

### GitHub Actions — Automated Build (CI/CD)
Create `.github/workflows/build.yml`:

```yaml
name: Firmware Build

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
    - name: Checkout code
      uses: actions/checkout@v3
      with:
        submodules: recursive

    - name: Install ARM toolchain
      run: |
        sudo apt-get update
        sudo apt-get install -y gcc-arm-none-eabi

    - name: Build firmware
      run: |
        cd stm32f7_project
        make all

    - name: Check firmware size
      run: |
        arm-none-eabi-size build/firmware.elf
        python3 check_size.py build/firmware.elf 1048576  # 1MB limit

    - name: Upload artifact
      uses: actions/upload-artifact@v3
      with:
        name: firmware
        path: build/firmware.hex
```

Every push to main → automatically builds the firmware → you know immediately if you broke something.

---

## 9. Useful Git Commands for Embedded

```bash
# See which commit broke something (binary search)
git bisect start
git bisect bad                        # current is broken
git bisect good abc1234               # this commit was fine
# Git checks out midpoint, test it, repeat:
git bisect good   # or
git bisect bad
# Git finds the exact commit that broke things

# Stash changes (temporarily save without committing)
git stash                             # save current work
git stash pop                         # restore it
git stash list                        # see all stashes

# Cherry-pick (copy one commit to another branch)
git cherry-pick abc1234               # apply commit abc1234 to current branch
# Useful: hotfix on release branch, then cherry-pick to main

# Tag a firmware release
git tag -a v1.0.0 -m "First stable release"
git push origin v1.0.0
git tag                               # list all tags

# Submodules (for third-party libraries like FreeRTOS)
git submodule add https://github.com/FreeRTOS/FreeRTOS.git third_party/FreeRTOS
git submodule update --init --recursive
```

---

## 10. Good Commit Message Practice

```
Bad commits (don't do this):
  "fix"
  "update"
  "wip"
  "asdfgh"

Good commits:
  "Add SPI DMA transfer for ICM-20948 read"
  "Fix UART ring buffer overflow when RX > 256 bytes"
  "Increase FreeRTOS heap size from 8KB to 16KB"
  "Refactor encoder velocity calculation to use float"

Format:
  [50 chars max subject line]

  [Optional body — explain WHY, not WHAT.
   The diff shows what changed. This explains why.]

  [Optional footer: Closes #14, Related to #7]
```

---

## Exercises

1. Create a new GitHub repository. Clone it. Create 3 files, make 3 commits with meaningful messages. Push to GitHub.

2. Create a branch `feature/test`. Add a function in `main.c`. Open a Pull Request on GitHub. Review it yourself and merge it.

3. Write a `.gitignore` for an STM32CubeIDE project. Verify that `.o` and `.elf` files don't appear in `git status`.

4. Use `git bisect` to find which commit introduced a bug. Create 5 commits, one of which adds a deliberate bug. Use bisect to find it.

5. Set up GitHub Actions to compile a simple C file on every push. The action should fail if the compilation fails.

---

## Key Takeaways

| Command | When to use |
|---------|------------|
| `git status` | Before anything — see current state |
| `git add -p` | Stage only what you want, review changes |
| `git commit -m "..."` | Save a snapshot with why |
| `git push` | Share with team / backup |
| `git pull --rebase` | Get latest without messy merge commits |
| `git log --oneline` | Review recent history |
| `git stash` | Temporarily save unfinished work |
| `git bisect` | Find which commit introduced a bug |

---

**Next:** TOOL-02 — Make and CMake for Embedded Build Systems
