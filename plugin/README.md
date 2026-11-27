# keepup

keepup finds the new tools, models, agents and techniques that fit your repo, with a number for each and where that number comes from. When you pick one, it makes the change as a draft pull request for you to review.

Start it with `/keepup` in Claude Code (or `/keepup:keepup` if another plugin uses that name), or in Codex by running `/skills` or typing `$` and picking keepup. Only you can start it, and starting it is your go-ahead: it shows you what it read and sends only the facts and counts listed below.

## What is in this folder

Instructions for your own coding agent, and the address of keepup's server. There is no program to install or run. Your agent reads your repo, talks to the server, and makes any change with the tools it already has. You can read every file here.

- `skills/keepup/`: how your agent reads the repo and shows you what fits.
- `skills/keepup-change/`: how it makes a change you picked. Only you can start it.
- `.mcp.json` and `mcp.json`: the server's address, for Claude Code and for Codex.

## What leaves your machine

- Facts and counts about the repo: its languages, how many files and dependencies, which checks it has, whether it has sign-in, payments or user data, which coding agents you use, and which AI providers it calls.
- For each AI-related place in the code: its kind, the model and provider, counts such as how many tools an agent has, and a short note in plain words on what it is for.
- A one or two sentence summary of what the product does.
- Your agent's yes, no or unsure answers to plain questions about those places, your own yes or no where keepup asks you one, and any figure you choose to give, such as tickets a month.
- If you were invited: your invite key, which Claude Code sends on every call from the plugin's settings; keepup keeps only a hash of it.
- If you sign in: your GitHub account, the id of the repo's first commit and of the commit the answers were made at, and the links of pull requests keepup opens. If keepup reads a subfolder of a larger repo, also a hash of that subfolder's path mixed with the text of your repo's first commit, its author, date and message, which keepup is never sent, to tell your subfolders apart.

## What never leaves it

Your code, file paths, names taken from your code, your keys and secrets. Where each place is in your code stays in your agent's conversation.

keepup stores nothing of its own on your disk, the sign-in token included. An invite key you enter is kept by Claude Code in your system's secure credential store, not in a settings file. A change you approve is made in a separate copy of your repo, which stays until you remove it. Your coding tool does keep its own record of each conversation on your machine, and that record holds the token until it expires, some hours after you sign in.

## What keepup keeps

Without sign-in, only counts, and, to limit calls, a hash of your network address, made with a key keepup holds. That hash is kept the same way with sign-in. It is not tied to your account, so asking keepup to forget you does not reach it; it goes at the first call anyone makes to keepup once about a day has passed since your last call. With sign-in, or with an invite key: the answers above and the commit they were made at, your agent's yes, no and unsure answers for each place, your own yes or no where keepup asked you one, the figures you gave, the levers shown, and what happened to each change keepup gave (the pull requests opened among them), so the next run reads only what changed. If you were invited, it also keeps the email you were invited at, a hash of your key, when you were invited and whether your invite is on. Ask keepup to forget you and it deletes your account and everything tied to it, on every repo, your invite included.

## What it may do

- In your repo: read it. It changes no file in the folder you work in.
- For a change, and only after you say yes to a plan that lists every command and package: make a separate copy of the repo next to it on a new branch (git records the branch and the copy in your repo's .git folder), and, for some changes, an empty scratch folder in your system's temporary folder, which it removes when it is done; install the packages it lists at exact versions, run your repo's own checks before and after, and commit there. Any other step on your machine outside that copy gets its own yes first. If it stops early, it tells you how to remove the copy and the branch.
- After a second yes: push that branch and open a draft pull request. Without a remote or the GitHub or GitLab command-line tool, it leaves a patch file and a summary instead.
- It never merges, never pushes to your default branch, never force-pushes, and never writes a key.
