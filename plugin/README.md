# keepup

keepup finds the new tools, models, agents and techniques that fit your repo, with a number for each and where that number comes from. When you pick one, it makes the change as a draft pull request for you to review.

keepup is by invite for now: without an invite key it shows you nothing, and signing in with GitHub is off. Your key starts with `kup_`; enter it with `/plugin configure keepup@colvra`, then start a new session.

Start it with `/keepup` in Claude Code (or `/keepup:keepup` if another plugin uses that name). Only you can start it, and starting it is your go-ahead: your agent reads the repo, sends keepup only the facts listed below, and at the end shows you the ones that fit.

keepup has never been run in Codex. This folder holds the files Codex reads, but they send no invite key, so while keepup is by invite it shows nothing in Codex.

## What is in this folder

Instructions for your own coding agent, and the address of keepup's server. There is no program to install or run. Your agent reads your repo, talks to the server, and makes any change with the tools it already has. You can read every file here.

- `skills/keepup/`: how your agent reads the repo and shows you what fits.
- `skills/keepup-change/`: how it makes a change you picked. Only you can start it.
- `.mcp.json` and `mcp.json`: the server's address, for Claude Code and for Codex.

## What keepup is sent

- Facts and counts about the repo: the industry of the company that owns it, when the repo shows it; its languages; how many files, lines and dependencies it has; which checks and security checks it runs; whether it has sign-in, payments, user data or screens people use; which coding agents your team uses and how they are set up in the repo; where it is hosted and whether changes go through pull requests; which help desk and design tool it points to, and whether an AI agent already answers your customers; and which AI providers it calls.
- For each AI-related place in the code: an id your agent makes up, such as p1; its kind; a short note in plain words on what it is for, and a short label such as "the chat reply"; its provider, model and family of models; for a model call, the job it does and the kind of answer the code uses; and yes or no answers and counts on how it works, such as how many tools an agent has, how many documents a search holds, and whether it reads content from outside, takes actions or remembers its users.
- A one or two sentence summary of what the product does.
- Your agent's yes, no or unsure answers to plain questions about those places, the counts and choices a lever's number needs, such as about how many tokens a call sends, your own yes or no where keepup asks you one, any figure you choose to give, such as tickets a month, and how many files your agent read.
- If you were invited: your invite key, which Claude Code sends on every call from the plugin's settings; keepup keeps only a hash of it.
- When you are signed in, by invite or with GitHub: the id of the repo's first commit and of the commit the answers were made at, which places your agent read again on a later run, and what happened to each change keepup gave you, with the link of any pull request it opened. If keepup reads a subfolder of a larger repo, also a hash of that subfolder's path mixed with the text of your repo's first commit, its author, date and message, which keepup is never sent, to tell your subfolders apart. With GitHub sign-in, also your GitHub account.
- Your network address, as with any web request, which keepup keeps only as a hash for its limits, and your coding tool's name and version, which it sends when it connects.

## What keepup is never sent

Your code, file paths, names taken from your code, and any key or secret in your repo or on your machine other than your invite key. Where each place is in your code stays in your agent's conversation.

Your coding agent sends what it reads to its own model provider, as it always does; keepup does not change that.

keepup writes nothing of its own to your disk. Claude Code keeps your invite key in the macOS Keychain, and on Linux and Windows in `~/.claude/.credentials.json`, a file only your user can read; never in a settings file. Never enter the key into another plugin, and never paste it into a chat. If it gets out, tell the person who invited you: they switch it off and send you a new one. A change you approve is made in a separate copy of your repo, which stays until you remove it. With GitHub sign-in, which is off for now, your coding tool's own record of the conversation keeps the sign-in token's text, which stops working eight hours after you sign in.

## What keepup keeps

Without sign-in, only counts, and, to limit calls, a hash of your network address, made with a key keepup holds. That hash is kept the same way with sign-in. It is not tied to your account, so asking keepup to forget you does not reach it; it goes at the first call anyone makes to keepup once about a day has passed since your last call. With sign-in, or with an invite key: the answers above and the commit they were made at, your agent's yes, no and unsure answers for each place, your own yes or no where keepup asked you one, the figures you gave, the levers shown, and what happened to each change keepup gave (the pull requests opened among them). If you were invited, it also keeps the email you were invited at, a hash of your key, when you were invited and whether your invite is on. To delete all of it, ask your agent, in a Claude Code session with your invite key entered, to use keepup's forget tool: it deletes your account and everything tied to it, on every repo, your invite included, and your key stops working.

## What it may do

- In your repo: read it. It changes no file in the folder you work in.
- For a change, and only after you say yes to a plan that lists every command, page and package: fetch your remote's default branch, read the maker's pages the plan lists, make a separate copy of the repo next to it on a new branch (git records the branch and the copy in your repo's .git folder), and, for some changes, an empty scratch folder in your system's temporary folder, which it removes when it is done; install the packages it lists at exact versions, run your repo's own checks before and after, and commit there. Any other step on your machine outside that copy gets its own yes first. If it stops early, it tells you how to remove the copy and the branch.
- After a second yes: push that branch and open a draft pull request, from a description it writes to a file in the scratch folder or the system's temporary folder and removes once the pull request is open. Without a remote or the GitHub or GitLab command-line tool, it leaves a patch file and a summary instead.
- It never merges, never pushes to your default branch, never force-pushes, and never writes a key.
