# 🧪 Git Basics & SSH Setup Guide

This guide covers the fundamental Git concepts, daily workflows, and how to set up Git with SSH for both GitHub and GitLab.

## ✅ 1. Git Basics

### 🔄 Common Git Commands

| Command | Description |
|--------|-------------|
| `git init` | Initialize a local git repo |
| `git clone <url>` | Clone a repo to local |
| `git status` | Show current branch and changes |
| `git add <file>` | Stage file(s) for commit |
| `git commit -m "message"` | Commit staged changes |
| `git pull` | Fetch and merge changes from remote |
| `git push` | Push committed changes to remote |
| `git fetch` | Fetch changes from remote without merging |
| `git diff` | Show changes not yet staged |
| `git log` | View commit history |
| `git branch` | List branches |
| `git checkout -b <branch>` | Create and switch to a new branch |
| `git switch <branch>` | Switch to an existing branch |
| `git merge <branch>` | Merge a branch into current branch |
| `git stash` | Temporarily save uncommitted changes |
| `git rebase` | Reapply commits on top of another base tip |

### 🔁 Recommended Workflow

```bash
# 1. Pull the latest changes
$ git pull origin main

# 2. Create a feature branch
$ git checkout -b feature/your-feature-name

# 3. Stage and commit changes
$ git add .
$ git commit -m "feat: implement your feature"

# 4. Push your branch
$ git push origin feature/your-feature-name
```

## 🔐 2. Set up SSH for GitHub & GitLab

SSH allows secure access to repositories without entering username/password every time.

### 🛠️ Step-by-step Setup

#### 1. Check for Existing Keys

```bash
ls -al ~/.ssh
```

Look for `id_rsa` and `id_rsa.pub` (or similar).

#### 2. Generate SSH Key

```bash
ssh-keygen -t ed25519 -C "your-email@example.com"
```

- Press Enter to accept default path
- Optionally enter a passphrase

#### 3. Start SSH Agent

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

#### 4. Add Public Key to GitHub/GitLab

```bash
cat ~/.ssh/id_ed25519.pub
```

Copy the key.

##### GitHub

- Go to: https://github.com/settings/keys
- Click New SSH key, paste it, and save.

##### GitLab

- Go to: https://gitlab.com/-/profile/keys
- Paste and save your key.

#### 5. Test SSH

```bash
ssh -T git@github.com
ssh -T git@gitlab.com
```

#### 6. Set Remote URL to SSH

If your repo was cloned using HTTPS, change it to SSH:

```bash
git remote set-url origin git@github.com:your-org/your-repo.git
```

Or for GitLab:

```bash
git remote set-url origin git@gitlab.com:your-org/your-repo.git
```

#### 7. Optional: Configure SSH Config File

To simplify SSH usage with multiple keys or aliases:

Create or edit `~/.ssh/config`:

```properties
Host github.com
  HostName github.com
  PreferredAuthentications publickey
  IdentityFile ~/.ssh/github_key

Host gitlab.com
  HostName gitlab.com
  PreferredAuthentications publickey
  IdentityFile ~/.ssh/gitlab_key
```

In Linux, make sure your `.ssh/config` file has proper permissions:

```bash
chmod 600 ~/.ssh/config
```

## 🤠 Tips

- Always work in a **feature branch**.
- Use **descriptive commit messages**.
- Sync often with `git pull` before pushing.
- Use `.gitignore` to avoid committing local or secret files.
- Protect `main` or `master` branches via PR/MR approvals.
