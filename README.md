# 📌 Git Basic Commands – Quick Cheat Sheet

🔹 **`git init`**  
Initializes a new Git repository in the current project folder (creates the `.git` directory).

🔹 **`git config --global user.name "Your Name"`**  
Sets your name globally so Git can attach it to your commits.

🔹 **`git config --global user.email "your@email.com"`**  
Sets your email globally so Git can attach it to your commits.

🔹 **`git add <file_name>`**  
Adds a specific file to the staging area for the next commit.

**Example:**
```bash
git add main.c
```

🔹 **`git add .`**  
Adds all modified and new files in the current directory to the staging area.

🔹 **`git commit -m "message"`**  
Creates a snapshot (commit) of the staged files with a descriptive message.

**Example:**
```bash
git commit -m "Fixed login bug"
```

🔹 **`git reset <file_name>`**  
Removes a file from the staging area (unstage) but keeps changes in the working directory.

**Example:**
```bash
git reset main.c
```

🔹 **`git reset <commit_hash>`**  
Moves the current branch pointer to a specific commit (changes commit history depending on mode).

**Example:**
```bash
git reset a1b2c3d
```

🔹 **`git reset HEAD~1`**  
Moves the branch back by one commit but keeps the changes in the working directory (uncommits the last commit).

🔹 **`git reset --hard <commit_hash>`**  
Resets the branch to a specific commit and discards all changes after that commit (dangerous – deletes changes).

**Example:**
```bash
git reset --hard a1b2c3d
```

🔹 **`git reset --hard HEAD~1`**  
Moves the branch back by one commit and deletes the latest commit permanently.