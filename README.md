# Installing and Configuring Git on Kali Linux

A quick reference guide to installing, verifying, and configuring Git on Kali Linux using the APT package manager.

## Prerequisites

- A running instance of Kali Linux
- Terminal access with `sudo` privileges
- An active internet connection

## 1. Update Package Lists and Install Git

Most standard Kali Linux installations include Git by default. Running the commands below ensures you have the latest available version installed.

Open your terminal (`Ctrl + Alt + T`) and run:

```bash
sudo apt update
sudo apt install git -y
```

> **Optional:** To install all Git subpackages and graphical tools (such as `gitk` and `git-gui`), install the meta-package instead:
> ```bash
> sudo apt install git-all -y
> ```

## 2. Verify the Installation

Confirm that Git is properly installed by checking its version:

```bash
git --version
```

## 3. Initial Configuration

Set your global username and email address so your commits are properly attributed:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Verify your configuration settings:

```bash
git config --list
```

## 4. Basic Usage Quick Reference

| Action | Command |
| :--- | :--- |
| Clone a repository | `git clone <repository-url>` |
| Check repository status | `git status` |
| Stage all changes | `git add .` |
| Commit staged changes | `git commit -m "Your commit message"` |
| Push changes to remote | `git push origin mai
