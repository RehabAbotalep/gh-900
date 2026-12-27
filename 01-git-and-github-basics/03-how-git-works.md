# How Git works

## Why look inside?

You can memorize `git add` and `git commit` in a minute. But when something unexpected happens, memorizing doesn't help. If you know where your changes are at each moment, the commands make sense.

## Git takes snapshots

Think of Git as a camera. Each time you commit, Git takes a picture of your whole project as it looks at that moment. This picture is called a **snapshot**.

Your project history is a series of these snapshots, in order.

Git doesn't take the picture by itself. **You decide when.**

## What is a repository?

A **repository**, or **repo**, is your project together with its full history.

Git keeps the history in a hidden folder named `.git` inside your project. If you delete that folder, your current files stay, but the local history is gone.

## The three areas

A change passes through three areas before it becomes part of the history:

```mermaid
flowchart LR
    A["Working directory<br/>You edit files here"] -- "git add" --> B["Staging area<br/>Changes ready for the next commit"]
    B -- "git commit" --> C["Repository<br/>Saved in the history"]
```

It is like shopping in a supermarket:

| Area | In the supermarket |
|------|--------------------|
| **Working directory** | You walk around and look at products |
| **Staging area** | You put the products you want in the cart |
| **Repository** | You pay, and the purchase is recorded |

**Why have a staging area?** Imagine you added the orders page and also fixed a small bug on the menu page. These are two different changes. With staging, you can commit each one separately, so the history stays clear.

## File states

| State | Meaning |
|-------|---------|
| **Untracked** | A new file. Git sees it, but doesn't track it yet |
| **Modified** | Git tracks the file, and you changed it, but the change is not staged |
| **Staged** | The change is ready for the next commit |
| **Committed** | The change is saved in the history |

> [!WARNING]
> **Common mix-up:** untracked and modified are not the same. **Untracked** describes a new file that Git has never tracked. After you commit a file once, Git keeps tracking it. If you edit it later, it becomes **modified**.

## Try it

### Set up Git

1. Install Git from [git-scm.com/downloads](https://git-scm.com/downloads). On Windows, this also installs **Git Bash**, a terminal you can use for these commands.
2. Check that it works:

   ```bash
   git --version
   ```

3. Tell Git who you are. Git adds this name and email to every commit you make:

   ```bash
   git config --global user.name "Your Name"
   git config --global user.email "you@example.com"
   ```

You only do this once on each machine. To see your settings, run `git config --list`.

Git settings have three main levels. A more specific level overrides a more general one:

| Level | Applies to |
|-------|------------|
| `--system` | Every user on the machine |
| `--global` | All repositories of the current user |
| `--local` | One repository only |

### Create a repository

```bash
mkdir restaurant-website
cd restaurant-website
git init
```

This creates the hidden `.git` folder. **It doesn't track any files yet.**

### Make your first commit

Create a file named `menu.html` with this line:

```html
<h1>Our Menu</h1>
```

Ask Git what it sees:

```bash
git status
```

```text
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        menu.html
```

Git sees the file, but doesn't track it. Add it to the staging area and check again:

```bash
git add menu.html
git status
```

```text
Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   menu.html
```

Now take the snapshot:

```bash
git commit -m "Add menu page"
```

Run `git status` once more:

```text
nothing to commit, working tree clean
```

### Change a tracked file

Add a second line to `menu.html`:

```html
<p>Pasta</p>
```

Run `git status`:

```text
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   menu.html
```

This time Git says **modified**, not untracked, because it already knows this file. Stage and commit the change:

```bash
git add menu.html
git commit -m "Add pasta to the menu"
```

### Read the history

```bash
git log
```

```text
commit 15bd7bb3e6bd9ca72b33b22fdc8730ba4ae03c54
Author: Your Name <you@example.com>
Date:   Sun Dec 27 16:00:52 2026 +0200

    Add pasta to the menu

commit 3d4818bb54d561d8f0ab5b8cd15fc6bfb236c3d6
Author: Your Name <you@example.com>
Date:   Sun Dec 27 16:00:52 2026 +0200

    Add menu page
```

The newest commit is at the top.

## What is inside a commit?

| Part | Answers | Where it comes from |
|------|---------|---------------------|
| **ID** (also called SHA or hash) | Which commit? | Git creates it. It is usually 40 characters long |
| **Author** | Who? | Your Git configuration |
| **Date** | When? | Your computer's clock |
| **Message** | Why? | You write it |
| **Snapshot** | What? | The content you staged, plus the files that didn't change |

### Write useful messages

| Avoid | Better |
|-------|--------|
| `update` | `Add opening hours to the contact page` |
| `fix` | `Fix wrong total in the order summary` |

**When should you commit?** Each time you finish one small step that makes sense by itself. Not after every line, and not only at the end of the project.

## Key points

- A commit is a snapshot of your project at a point in time.
- Changes move from the working directory, to the staging area, to the repository.
- `git init` creates a repository. It doesn't track your files by itself.
- A new file is untracked. An edited file that Git already tracks is modified.
---

[← Git vs. GitHub](02-git-vs-github.md) · [Next: Branches →](04-branches.md)
