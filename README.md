# keepup

keepup finds the new tools, models, agents and techniques that fit your repo, each with a number and where that number comes from.
Your own coding agent reads the repo on your machine and sends keepup only facts and counts, never code.
When you pick one, keepup makes the change on its own branch, as a draft pull request for you to review.

This repo is keepup's plugin for Claude Code and Codex: instructions for your coding agent, and the address of keepup's server. There is no program to install or run, and you can read every file in [plugin/](plugin/).

## Install

### If you were invited while this repo is private

1. Accept the invitation GitHub emailed you, or open https://github.com/ColvraAI/keepup and accept it there.
2. Let git on your machine read private repos without asking. With the GitHub CLI, run `gh auth login` and then `gh auth setup-git`, once. An SSH key for GitHub that works without a passphrase prompt does the same.
3. Install for Claude Code as below. If it says it cannot clone the repo, run `export CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1` and install again.
4. Open your own repo in Claude Code and type `/keepup`. It takes about 5 to 10 minutes and changes nothing in your code. It may ask you one or two short questions. To see every lever that fits, and to let keepup make a change, ask it to sign you in.

### Claude Code

In your shell:

```
claude plugin marketplace add ColvraAI/keepup
claude plugin install keepup@colvra
```

Or, inside a session, on Claude Code 2.1.275 or later: `/plugin install keepup --marketplace ColvraAI/keepup`. Then start a new session, or run `/reload-plugins`.

To update: `claude plugin update keepup@colvra`. Or turn on auto-update for the colvra marketplace in `/plugin`, under Marketplaces. It is off until you turn it on.

### Codex

In your shell:

```
codex plugin marketplace add ColvraAI/keepup
codex plugin add keepup@colvra
```

Or, once the marketplace is added, run `/plugins` in Codex and install keepup from colvra. Then start a new session. The Codex IDE extension does not support plugins.

To update: run `codex plugin marketplace upgrade colvra`, which refreshes the colvra marketplace. Then remove keepup and add it again, so the new copy replaces the one you installed: `codex plugin remove keepup@colvra`, then `codex plugin add keepup@colvra`. Then start a new session.

## Run it

In your repo, type `/keepup` in Claude Code (or `/keepup:keepup` if another plugin uses that name). In Codex, run `/skills` or type `$`, and pick keepup. Only you can start it, and typing it is your go-ahead: your agent reads the repo, shows you what it understood, and sends only the facts and counts listed below.

keepup calls each new tool, model, agent or technique a lever. It answers with the levers that fit best: what each is, its number, the exact words and the link the number came from, and where in your repo it fits.

To make a change, sign in, pick a lever and a place, and type `/keepup:keepup-change` in Claude Code, or pick keepup-change the same way in Codex. Before it touches anything, it shows every command it will run and every package it will install, with exact versions. It works in a separate copy of your repo on its own branch, never in the folder you work in, and, for some changes, in an empty scratch folder in your system's temporary folder, which it removes when it is done. It runs your repo's own checks before and after, and asks you twice: before the change, and before it pushes the branch and opens a draft pull request. It never merges, never pushes to your default branch, never force-pushes, and never writes a key.

## What leaves your machine

- Facts and counts about the repo: its languages, how many files and dependencies, which checks it has, whether it has sign-in, payments or user data, which coding agents you use, and which AI providers it calls.
- For each AI-related place in the code: its kind, the model and provider, counts such as how many tools an agent has, and a short note in plain words on what it is for.
- A one or two sentence summary of what the product does.
- Your agent's yes, no or unsure answers to plain questions about those places, your own yes or no where keepup asks you one, and any figure you choose to give, such as tickets a month.
- If you were invited: your invite key, which Claude Code sends on every call from the plugin's settings; keepup keeps only a hash of it.
- If you sign in: your GitHub account, the id of the repo's first commit and of the commit the answers were made at, and the links of pull requests keepup opens. If keepup reads a subfolder of a larger repo, also a hash of that subfolder's path mixed with the text of your repo's first commit, its author, date and message, which keepup is never sent, to tell your subfolders apart.

## What never leaves it

Your code, file paths, names taken from your code, your keys and secrets. Where each place is in your code stays in your agent's conversation.

## By invite

keepup is by invite for now. If you were invited, you got an invite key that starts with `kup_`. In Claude Code, run `/plugin marketplace add ColvraAI/keepup`, then `/plugin install keepup@colvra`, and enter the key when it asks. To enter it later, or to change it, run `/plugin configure keepup@colvra`. Claude Code keeps the key in your system's secure credential store, not in a settings file, and sends it to keepup's server with every call. With a key, you are signed in: there is no browser step and no token, and everything below about a signed-in person holds for you. If you have no key, leave it empty. While keepup answers only the people it invited, it tells you so and shows nothing more; when it is open to everyone, it shows the three levers that fit best without a key.

Your invite key is yours alone: anyone who has it is you to keepup. If it gets out, ask for a new one, and the old one stops working.

## Sign-in

Signing in is optional. Without it, keepup shows the three levers that fit best, at most one of them in full. With it, you see each in full and can ask for every lever that fits, keepup can make a change, and the next run reads only what changed.

Ask keepup to sign you in. Your agent shows a link and a short code. Open the link, sign in with GitHub, check that the page shows the same code, and approve. Your agent then tells you which GitHub account approved, and asks if it is yours. The code lasts ten minutes, and the sign-in lasts eight hours.

keepup stores nothing of its own on your disk, the sign-in token included. A change you approve is made in a separate copy of your repo, which stays until you remove it. Your coding tool does keep its own record of each conversation on your machine, and that record holds the token until it runs out.

keepup limits how many levers' changes one account gets a day.

## What keepup keeps

Without sign-in, keepup keeps counts only, and, to limit calls, a hash of your network address, made with a key keepup holds. When you are signed in, keepup keeps, for each repo you run it on:

- the facts and counts your session sent about the repo, never its code, and any figure you gave it, such as tickets a month;
- your session's answers to each lever's fit questions, and your own yes or no where it asked you one, so a later run reads again only what changed;
- the repo's first commit id, which tells your repos apart, with the hash that tells a subfolder apart when keepup reads one, the commit id the facts were made at, and a random id for each run and each record;
- which levers fit, with their numbers, so the next run can say what changed, and which levers you were shown;
- which of their changes keepup gave your session, and what happened to each: a branch made, a draft pull request opened, with its link, a patch written, or stopped;
- the date and time of each of these.

To sign you in, it keeps the GitHub user name that approved the code and a sign-in token, with when each runs out, and clears them some time after. It keeps the code and the token only in a scrambled form that cannot be turned back into them. To keep its limits, it counts your calls over the last minute.

All of it is tied to your sign-in account, which holds what GitHub shares when you sign in, such as your GitHub user name and email address. If you were invited, your account holds the email you were invited at, and keepup keeps an id for your invite, the email you were invited at, your invite key only in a scrambled form that cannot be turned back into it, when you were invited, and when your invite was turned off, if it was. Supabase, which runs keepup's sign-in, also keeps a record of each sign-in in its own logs for a time; keepup cannot delete that record. The hash of your network address is kept the same way whether or not you are signed in. It is not tied to your account, so asking keepup to forget you does not reach it. It goes at the first call anyone makes to keepup once about a day has passed since your last call.

## Deleting it

Sign in to keepup in your terminal, or use your invite key, then ask it to forget you. It deletes your account and everything tied to it, on every repo, your invite included, and your sign-in token or invite key stops working. The hash of your network address goes by itself, as above.

## Licence

MIT. See [LICENSE](LICENSE).
