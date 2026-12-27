# Branches

## Why do we need them?

The restaurant website works, and customers are using it. You want to add an orders page, which will take a few days.

If you work directly on the main version, your unfinished code sits next to code that already works. If your teammate also needs to fix something urgent, things get messy quickly.

You need a separate space for your work.

## What is a branch?

**A branch is a separate line of work inside the same repository.** You can commit to it without affecting the other branches.

Think of a tree. The trunk is your main version, and each branch grows out of it.

```mermaid
gitGraph
    commit id: "Add menu page"
    commit id: "Add pasta"
    branch feature/orders
    commit id: "Add orders page"
    commit id: "Add order form"
    checkout main
    merge feature/orders
```

Creating a branch doesn't make another copy of your project folder. A branch is a lightweight pointer to a commit, so creating one is fast.

## The default branch

Every repository has a main line of work, called the **default branch**.

- On GitHub, new repositories use `main`.
- In Git, `git init` has traditionally used `master`. You can change this in your settings.

## Merging

When the work on your branch is ready, you **merge** it. This brings its changes into another branch, usually `main`.

Sometimes two branches change the same lines in different ways. Git can't decide which one is right, so it reports a **merge conflict** and asks you to choose.

## Try it

Continue in the `restaurant-website` repository from the previous page.

**1. Create a branch and switch to it**

```bash
git switch -c feature/orders
```

```text
Switched to a new branch 'feature/orders'
```

You may also see `git checkout -b feature/orders`. It does the same thing.

**2. Add a new page**

Create a file named `orders.html` with this line:

```html
<h1>Order Now</h1>
```

Commit it:

```bash
git add orders.html
git commit -m "Add orders page"
```

**3. Go back to `main`**

```bash
git switch main
```

Look at your project folder. **`orders.html` is not there.** Nothing was lost. The file is safe on the other branch.

**4. Merge your work**

```bash
git merge feature/orders
```

```text
Updating 15bd7bb..f8628e4
Fast-forward
 orders.html | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 orders.html
```

Now `orders.html` is on `main` too.

**5. Delete the branch you finished**

```bash
git branch -d feature/orders
```

Its commits are already part of `main`, so you don't lose any work.

## Local and remote branches

A branch can exist on your machine, on GitHub, or in both places.

- Creating a branch on your machine **doesn't** create it on GitHub. You have to push it.
- Making a commit **doesn't** send the branch to GitHub either.
- You can create a branch without adding any new commits to it.

> [!WARNING]
> **Common mix-up:** changes you haven't committed don't belong to any branch yet. They are only in your working directory or staging area. Commit your work before you switch branches, so it is saved in the right place.

## Key points

- A branch lets you work without affecting the main version.
- `main` is the usual name of the default branch on GitHub.
- Merging brings the changes from one branch into another.
- Branches and commits stay on your machine until you push them.
---

[← How Git works](03-how-git-works.md) · [Next: Your first push →](05-first-push.md)
