# How we commit

Each person commits the work they did, from their own GitHub account.

## First time

Set your own name and the email linked to your GitHub account, inside this repository:

```
git config user.name "Your Name"
git config user.email "your-github-email"
```

This repository is public, so commit emails are visible. To hide yours, use the `noreply` address shown in GitHub under Settings > Emails.

On a shared laptop, check `git config user.name` before each commit. It must name the person who did the work.

## Each change

1. Update and branch: `git switch main && git pull && git switch -c short-topic`
2. Commit in small steps, with a message that says what changed.
3. Push and open a pull request. Ask someone who uses your part to review it.
4. Tick the finished task in your file under `docs/tasks` in the same pull request.

Aim for at least one pull request a week.

## Work done together

If two people really did the work together, end the commit message with a line for the other person. GitHub then credits both.

```
Co-authored-by: Their Name <their-github-email>
```
