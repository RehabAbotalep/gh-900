# Version control

## Why do we need version control?

Imagine you are building a website for a restaurant. The first version works. Now you want to add an ordering feature, but you are afraid of breaking what you have. So you make a copy first.

A few weeks later, your folder looks like this:

```text
restaurant-website/
restaurant-website-orders/
restaurant-website-orders-fixed/
restaurant-website-final/
restaurant-website-final-2/
```

Now try to answer these questions:

- Which copy is the latest?
- Which one has the bug fix?
- What exactly changed between two copies?

Then a teammate joins the project. You both edit the same file on your own machines. Whose version do you keep?

Copying folders doesn't scale. We need a system that does this work for us.

## What is version control?

**Version control is a system that records changes to your files over time, so you can go back to any recorded version later.**

For every recorded change, it can answer four questions:

| Question | Example |
|----------|---------|
| **Who** made the change? | Rehab |
| **What** changed? | Added the orders page |
| **When** did it change? | Thursday at 6:00 PM |
| **Why** did it change? | Customers need to order online |

The system records who, what, and when. **Why** comes from the message you write, so good messages matter.

## Benefits

- **History:** Every version is recorded, not just the latest.
- **Undo:** Go back to any point before things broke.
- **Collaboration:** Many people work on one project, without overwriting each other's work.
- **Traceability:** Know who changed every line and why.

## How version control evolved

Each type solved a problem in the one before it.

### 1. Local

A tool on your machine stores the versions in a local database.

- **Solved:** no more manual copies.
- **Still a problem:** everything is on one machine, and you can't easily work with others.
- **Example:** RCS

### 2. Centralized

The history moves to one central server. Everyone connects to it to get changes and send new ones.

- **Solved:** a team can work together.
- **Still a problem:** the server is a **single point of failure**. While it is down, nobody can record changes or get updates. If its data is lost and there is no backup, the history is lost too.
- **Examples:** Subversion (SVN), Team Foundation Version Control (TFVC)

### 3. Distributed

Every developer has a full copy of the repository, **including its history**. Teams usually still share their work through a server, but the server no longer holds the only copy.

- **Solved:** you can work offline, and the history exists in many places.
- **Examples:** Git, Mercurial

```mermaid
flowchart LR
    A["Local<br/>One machine"] --> B["Centralized<br/>One server holds the history"] --> C["Distributed<br/>Everyone has the full history"]
```

### Centralized vs. distributed

| | Centralized | Distributed |
|---|---|---|
| **Where is the full history?** | On the server | On every developer's machine |
| **Can you commit offline?** | No | Yes |
| **What if the server is down?** | You can edit files, but you can't commit | You can commit, and share your work later |
| **Example** | SVN, TFVC | Git |

## Key points

- Version control records changes so you can review them, undo them, and work with others.
- In a centralized system, the server holds the full history.
- In a distributed system, every developer has the full history.
- Git is a distributed version control system.

[← Domain 1](README.md) · [Next: Git vs. GitHub →](02-git-vs-github.md)