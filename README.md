# keepup

keepup finds the new tools, models, agents and techniques that fit your repo, each with a number and where that number comes from.
Your own coding agent reads the repo on your machine and sends keepup only facts and counts, never code.
When you pick one, keepup makes the change on its own branch, as a draft pull request for you to review.

This repo is keepup's plugin for Claude Code: instructions for your coding agent, and the address of keepup's server. There is no program to install or run, and you can read every file in [plugin/](plugin/).

keepup is by invite for now. You need an invite key, which starts with `kup_`, from the person who invited you. Without one, keepup shows you nothing. Signing in with GitHub is off while keepup is by invite.

## Install

### Claude Code

Inside a Claude Code session:

```
/plugin marketplace add ColvraAI/keepup
/plugin install keepup@colvra
```

Then enter your invite key with `/plugin configure keepup@colvra`, and start a new session.

Or, in your shell:

```
claude plugin marketplace add ColvraAI/keepup
claude plugin install keepup@colvra
```

and then enter the key in a session with `/plugin configure keepup@colvra`, and start a new session.

To update: `claude plugin update keepup@colvra`. Or turn on auto-update for the colvra marketplace in `/plugin`, under Marketplaces. It is off until you turn it on.

### Codex

keepup has never been run in Codex. This repo holds the files Codex reads, but they send no invite key, so while keepup is by invite it shows nothing in Codex. Use Claude Code for now.

## Run it

In your repo, type `/keepup` in Claude Code (or `/keepup:keepup` if another plugin uses that name). Only you can start it, and typing it is your go-ahead: your agent reads the repo, sends keepup only the facts listed below, and at the end shows you the levers that fit. It takes about 5 to 10 minutes, changes nothing in your code, and may ask you a few short questions.

keepup calls each new tool, model, agent or technique a lever. For each lever that fits, it shows what it is, its number with the exact words and the link the number came from, and where in your repo it fits.

To make a change, type what the end of that screen tells you, such as `/keepup-change 1` (or `/keepup:keepup-change 1`). Before it touches anything, it shows every command it will run, every page it will read and every package it will install, with exact versions. It works in a separate copy of your repo on its own branch, never in the folder you work in, and, for some changes, in an empty scratch folder in your system's temporary folder. It removes that folder when it is done, and the file that holds the pull request's description as soon as the pull request is open. It runs your repo's own checks before and after, and asks you twice: before the change, and before it pushes the branch and opens a draft pull request. It never merges, never pushes to your default branch, never force-pushes, and never writes a key.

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

## Your invite key

Enter it with `/plugin configure keepup@colvra`. Claude Code keeps it in the macOS Keychain, and on Linux and Windows in `~/.claude/.credentials.json`, a file only your user can read; never in a settings file. It sends the key to keepup's server with every call. With a key, you are signed in: there is no browser step and no token, you see every lever that fits, and keepup can make a change.

Your invite key is yours alone: anyone who has it is you to keepup. If it gets out, tell the person who invited you. They switch it off and send you a new one.

## Is this the real keepup?

- The only source of this plugin is [github.com/ColvraAI/keepup](https://github.com/ColvraAI/keepup).
- `claude plugin marketplace list` shows where each marketplace you added comes from. For colvra, it should be ColvraAI/keepup.
- keepup's server is at `https://uillxssopyeklnhlrkfj.supabase.co/functions/v1/door`, as [plugin/.mcp.json](plugin/.mcp.json) has it. Your invite key goes there and nowhere else.
- Never enter your `kup_` key into another plugin, and never paste it into a chat.

## Sign-in

Signing in with GitHub is off while keepup is by invite. When it is on, you ask keepup to sign you in. Your agent shows a link and a short code. You open the link, sign in with GitHub, check that the page shows the same code, and approve. Your agent then tells you which GitHub account approved, and asks if it is yours. The code lasts ten minutes, and the sign-in lasts eight hours.

keepup writes nothing of its own to your disk; your invite key is kept by Claude Code, as above. A change you approve is made in a separate copy of your repo, which stays until you remove it; where no pull request can be opened, a patch file and a summary are left beside that copy. Your coding tool does keep its own record of each conversation on your machine. With GitHub sign-in, that record keeps the sign-in token's text, which stops working eight hours after you sign in.

keepup limits how many levers' changes one account gets a day.

## What keepup keeps

A call with no invite key is refused. Without sign-in, keepup keeps counts only, and, to limit calls, a hash of your network address, made with a key keepup holds. When you are signed in, by invite or with GitHub, keepup keeps, for each repo you run it on:

- the facts and counts your session sent about the repo, never its code, and any figure you gave it, such as tickets a month;
- your session's answers to each lever's fit questions, and your own yes or no where it asked you one, so a later run reads again only what changed;
- the repo's first commit id, which tells your repos apart, with the hash that tells a subfolder apart when keepup reads one, the commit id the facts were made at, and a random id for each run and each record;
- which levers fit, with their numbers, so the next run can say what changed, and which levers you were shown;
- which of their changes keepup gave your session, and what happened to each: a branch made, a draft pull request opened, with its link, a patch written, or stopped;
- the date and time of each of these.

To sign you in with GitHub, it keeps the GitHub user name that approved the code and a sign-in token, with when each runs out, and clears them some time after. It keeps the code and the token only in a scrambled form that cannot be turned back into them. To keep its limits, it counts your calls over the last minute.

All of it is tied to your sign-in account, which holds what GitHub shares when you sign in, such as your GitHub user name and email address. If you were invited, your account holds the email you were invited at, and keepup keeps an id for your invite, the email you were invited at, your invite key only in a scrambled form that cannot be turned back into it, when you were invited, and when your invite was turned off, if it was. Supabase, which runs keepup's sign-in, also keeps a record of each sign-in in its own logs for a time; keepup cannot delete that record. The hash of your network address is kept the same way whether or not you are signed in. It is not tied to your account, so asking keepup to forget you does not reach it. It goes at the first call anyone makes to keepup once about a day has passed since your last call.

## Deleting it

In a Claude Code session with your invite key entered, ask your agent to use keepup's forget tool. It deletes your account, your invite and everything tied to them, on every repo, and your invite key stops working. The hash of your network address goes by itself, as above.

## Security, issues and pull requests

To report a security problem, see [SECURITY.md](SECURITY.md); please do not open a public issue for it.

This repo is written out from keepup's own source, so a pull request here cannot be merged. An issue is welcome.

## Licence

MIT. See [LICENSE](LICENSE).
