# Git vs. GitHub

## Why does this matter?

Many people use the two names as if they mean the same thing. They don't, and explaining the difference is one of the official exam objectives.

## The short answer

- **Git** is a version control tool that runs on your machine.
- **GitHub** is a platform, built around Git, that hosts repositories online and helps people work on them together.

**Git works without GitHub. GitHub is built on Git.**

## Side by side

| | Git | GitHub |
|---|-----|--------|
| **What is it?** | A distributed version control system | A platform for hosting and collaboration |
| **Where does it run?** | On your machine | In the cloud |
| **Do you need an account?** | No | Yes, to create repositories and contribute |
| **Does it need the internet?** | Not for local work | Yes |
| **Main job** | Track changes and history | Host repositories and support teamwork |
| **Who is behind it?** | An open source community. Linus Torvalds created it in 2005 | GitHub, a company owned by Microsoft |

## How they work together

You record changes on your machine with Git. When you want to share them, you send them to a repository on GitHub. Your teammates can then get those changes.

```mermaid
flowchart LR
    A["Your machine<br/>(Git)"] -- push --> B["GitHub"]
    B -- pull --> A
    C["Teammate's machine<br/>(Git)"] -- push --> B
    B -- pull --> C
```

GitHub is not the only choice. GitLab and Bitbucket also host Git repositories.

## GitHub is more than a place to store code

Software goes through several stages, often called the **software development life cycle (SDLC)**. GitHub has features for each stage:

| Stage | What happens | GitHub features |
|-------|--------------|-----------------|
| **Plan** | Decide what to build and split the work | Issues, Projects |
| **Code** | Write the code | Repositories, Codespaces, Copilot |
| **Review** | Teammates check the changes | Pull requests |
| **Test** | Make sure everything works | GitHub Actions |
| **Deploy** | Make it available to users | GitHub Actions, GitHub Pages |
| **Operate** | Watch for problems and fix them | Issues, Dependabot |

You don't need to know these features yet. Later domains cover them.

## Key points

- Git is the tool. GitHub is the platform.
- You can use Git without ever using GitHub.
- GitHub adds collaboration, planning, automation, and security features around Git.

[← Version control](01-version-control.md) · [Next: How Git works →](03-how-git-works.md)