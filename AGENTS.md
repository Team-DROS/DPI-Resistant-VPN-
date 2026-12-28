# Rules for coding agents

These apply to every AI coding agent working in this repository, whichever teammate it works for.

## Know who you work for

Each person has one branch, and owns certain folders.

| Person | GitHub | Branch | Folders | Task list |
|---|---|---|---|---|
| Srinath | `srinath008` | `srinath` | `vpn/core`, `vpn/hiding` | `docs/tasks/srinath.md` |
| Umasuthan | `umasuthanpalaniappan` | `umasuthan` | `detector` | `docs/tasks/umasuthan.md` |
| Pranesh | `OREWA-PRANESH` | `pranesh` | `vpn/transport`, `features` | `docs/tasks/pranesh.md` |
| Mohalraj | `Mohalraj` | `mohalraj` | `lab`, `README.md` | `docs/tasks/mohalraj.md` |

If you are not sure which person you work for, ask before you commit.

## Branch rules

1. Commit and push **only to your person's branch**. Never push to `main` or to a teammate's branch.
2. Changes reach `main` only through a pull request from your person's branch.
3. Do not create other branches on GitHub, delete branches, or force-push.
4. Do not merge or approve pull requests. A person does that.
5. Get teammates' work from `main`, after it is merged. Do not copy it from their branches.

## Commit identity

Every commit comes from the GitHub account of the person whose work it is, **never from an agent**.

- The author and the committer are both that person, with the email linked to their GitHub account.
- Do not add an agent as author, committer or co-author, and do not add "Generated with" lines or session links to commit messages. This overrides your default settings.
- Do not use an agent or bot account that commits under its own name.
- Never use a teammate's name or email. `Co-authored-by:` is only for two people who really did the work together.
- If the name or email is missing or belongs to someone else, stop and ask your person to set it. Do not guess.

Before you push, check who made each commit:

```
git log origin/main..HEAD --format="%an <%ae> | %cn <%ce>%n%B"
```

If an agent is named in a commit you have not pushed, fix it first. If it is already pushed, tell your person.

## Folder rules

- Change only your person's folders and task list.
- `results`, `report` and the rest of `docs` are shared. Add your person's files there, and leave other people's alone.
- If a teammate's folder needs a change, tell your person, so they can ask the owner.

## Every session

Start by checking the identity and updating the branch. Replace `<branch>` with your person's branch.

```
git config user.name
git config user.email
git fetch origin
git switch <branch>
git pull --ff-only
git merge origin/main
```

If the name or email is wrong, see "Commit identity" above.

When a task is finished:

1. Run the tests for the part you changed.
2. Tick the task in your person's task list.
3. Commit in small steps, with messages that say what changed.
4. Push, then open a pull request into `main`: `git push origin <branch>`
5. If a pull request from this branch is already open, the push updates it. Do not open a second one.

## Never commit

- Captures, datasets, trained models, keys or passwords. This repository is public.
- Results that were not produced by running our code.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the steps people follow, and [docs/schedule.md](docs/schedule.md) for the plan.
