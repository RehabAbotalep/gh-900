# Your first push

## Why do we need a remote?

So far, the restaurant website exists only on your machine. That leaves two problems:

- If your laptop breaks, you lose the project and its history.
- Nobody else can see your work or help you.

To solve both, you put a copy of the repository on GitHub.

## Local and remote repositories

| | Local repository | Remote repository |
|---|------------------|-------------------|
| **Where is it?** | On your machine | On a server, such as GitHub |
| **Who can use it?** | You | Anyone you give access to, or everyone if it is public |
| **What is it for?** | Doing your work | Sharing your work |

They don't update each other automatically. You move the changes yourself:

- **Push** sends your commits from the local repository to the remote.
- **Pull** gets new commits from the remote and brings them into your current branch.
- **Clone** makes a full local copy of a remote repository, including its history.

## Try it

You need a [GitHub account](https://github.com/signup) and the `restaurant-website` repository from the previous pages.

### 1. Create an empty repository on GitHub

1. Sign in to GitHub and go to [github.com/new](https://github.com/new).
2. Enter `restaurant-website` as the repository name.
3. Choose **Public** or **Private**.
4. **Don't** add a README, a `.gitignore`, or a license. You already have a project, so this repository should start empty.
5. Create the repository.

GitHub then shows you a page with commands. You need the ones for pushing an existing repository.

### 2. Connect the two repositories

Run this inside your project folder. Replace `YOUR-USERNAME` with your GitHub username:

```bash
git remote add origin https://github.com/YOUR-USERNAME/restaurant-website.git
```

| Part | Meaning |
|------|---------|
| `git remote add` | Connect this repository to a remote |
| `origin` | the default name (alias) given to a remote repository.|
| `https://...` | The address of the repository on GitHub |


### 3. Make sure your branch is named `main`

```bash
git branch -M main
```

This renames your current branch to `main`. If it already has that name, nothing changes.

### 4. Push

```bash
git push -u origin main
```

The first time, Git may open a browser window and ask you to sign in to GitHub.

The `-u` option links your local `main` to `main` on GitHub. After this, you can run `git push` without extra details.

Refresh the repository page. Your files are there, and so is your full commit history.

### 5. Push another change

Add a line to `menu.html`:

```html
<p>Pizza</p>
```

Commit it:

```bash
git add menu.html
git commit -m "Add pizza to the menu"
```

Now refresh the page on GitHub. **The change isn't there yet.** Git can tell you why:

```bash
git status
```

```text
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)
```

Push it:

```bash
git push
```

Refresh again, and the change appears.

> [!WARNING]
> **Common mix-up:** a commit saves your work on your machine. A push shares it. You need both before your team can see a change.

> [!CAUTION]
> Never commit passwords, tokens, or other secrets. Deleting them in a later commit doesn't remove them from the history.

## Command summary

| Command | What it does |
|---------|--------------|
| `git init` | Creates a new local repository |
| `git status` | Shows the state of your files |
| `git add` | Moves changes to the staging area |
| `git commit` | Saves the staged changes in the history |
| `git log` | Shows the history |
| `git switch -c` | Creates a branch and switches to it |
| `git merge` | Brings another branch into the current one |
| `git remote add` | Connects the local repository to a remote |
| `git push` | Sends commits to the remote |
| `git pull` | Gets commits from the remote and brings them into your branch |
| `git clone` | Makes a full local copy of a remote repository |

## Key points

- A local repository is on your machine. A remote repository is on a server such as GitHub.
- `origin` is the usual name for the remote.
- Commits stay local until you push them.
---

[← Branches](04-branches.md) · [Back to Domain 1](README.md)
