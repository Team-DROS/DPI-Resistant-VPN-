# How we commit

Each person commits the work they did, from their own GitHub account. Coding agents are never the author or co-author of a commit.

## First time

Set your own name and the email linked to your GitHub account, inside this repository:

```
git config user.name "Your Name"
git config user.email "your-github-email"
```

This repository is public, so commit emails are visible. To hide yours, use the `noreply` address shown in GitHub under Settings > Emails.

On a shared laptop, check `git config user.name` before each commit. It must name the person who did the work.

## Your branch

Each person has one branch and commits only there: `srinath`, `umasuthan`, `pranesh` or `mohalraj`. Nobody pushes straight to `main`.

Coding agents follow the same rule. Theirs are in [AGENTS.md](AGENTS.md), which most agents read on their own. Claude Code reads it through `CLAUDE.md`.

## Each change

Replace `<branch>` with yours.

1. Update: `git fetch origin && git switch <branch> && git pull --ff-only && git merge origin/main`
2. Commit in small steps, with a message that says what changed.
3. Tick the finished task in your file under `docs/tasks`.
4. Push with `git push origin <branch>`, and open a pull request into `main`.
5. Ask someone who uses your part to review it.
6. Merge with **Create a merge commit**, not squash or rebase, and **do not delete the branch**. You keep using it all semester.

Aim for at least one pull request a week.

## Work done together

If two people really did the work together, end the commit message with a line for the other person. GitHub then credits both.

```
Co-authored-by: Their Name <their-github-email>
```
