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

The name and email must belong to the person whose work this is. Never commit under a teammate's name.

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
