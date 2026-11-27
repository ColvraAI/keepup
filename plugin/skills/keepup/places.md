# Filling in the form

## Finding the AI-related places

A place is one spot in the code where the product uses AI. Look for:

- calls to a model provider's SDK or HTTP API (chat, messages, completions, responses, generate), and wrappers the repo builds around them;
- embeddings, vector stores, search indexes and rerankers;
- agents: a loop that gives a model tools and acts on its answers;
- speech, voice and image calls.

Start from the dependency manifests (package.json, requirements.txt, pyproject.toml, go.mod and the like) to see which providers are in use, then search the source for those imports and the calls made with them. If the repo routes every call through one wrapper, the places are the callers of that wrapper, each with its own job, not the wrapper itself. A test file, a fake or a script that only builds data is not a place. Read each place with enough around it to know what it does and what the code does with the answer.

## Answering

- **yes-no**: true or false.
- **one**: exactly one of the `choices`. Use `other` when none fits, rather than stretching one.
- **many**: a list of `choices`; `none` alone when it is none.
- **count**: a whole number you counted or read, not a guess. For a count the code cannot show, such as documents held in production, use what the repo states (a README, a config).
- **text**: plain words, within `max` characters. The summary says what the product does for its users. A place's note says what that place does. Its label is what the person would call it, starting with "the": the chat reply, the search, the ticket router. It is the words after "for" on the screen. None of them holds a name from the code, a path, or a product, company, customer or person name.

The door needs every question answered but one marked `optional`, which you leave out when the code does not show its answer. For the others, when the code does not show the answer, give the one that claims least, and mark it as not shown in your notes:

- **yes-no**: false, since the code does not show it doing that.
- **one** and **many**: `none` when the thing is not in the repo and `none` is a choice; otherwise `other`.
- **count**: what the repo holds, such as the documents it ships; 0 when it holds none.

A guess that claims more sends the person a lever that does not fit.

## A few that are easy to get wrong

- `repo.source_files`: count with `git ls-files` (or by listing files, outside git), leaving out lockfiles, vendored and generated files, and data such as articles or fixtures.
- `repo.dependencies`: the entries the manifests declare directly, dev ones included, not what a lockfile pins. A requirements file made from pip freeze is a lockfile: count only what it says is direct, or else what the code imports.
- `repo.industry`: the industry of the company that owns the repo, from its README, its own pages or its code. It is optional: leave it out when they do not show it. A company that sells software to other businesses is in software.
- `repo.host`: from the host in the git remote's address. Read it with `git remote`, for the remotes' names, and then `git remote get-url '<name>' | sed -E 's#://[^/]*@#://#'`, which drops any user name or token from the address before it is printed; never with `git remote -v`, which prints the address as it is, a token included. None when there is no remote. A .github folder alone does not show where the repo is hosted.
- `repo.help_desk` and `repo.support_ai`: the support of the company that owns the repo, for its own customers. A help-desk product answers none and no for what it offers others.
- `repo.payments`: refunds through a payment service count, even when the product never charges.
- `repo.checks`: what the repo can actually run: test, type check, lint and build scripts, and a CI file that runs them.
- `repo.coding_agents` and `repo.agent_setup`: only what the repo holds, from files such as CLAUDE.md, AGENTS.md, .claude/, .codex/, .cursor/ and review bots in CI; never this machine's own settings, plugins or connectors. Do not count yourself: you are running here because the person invoked keepup, not because the team set you up.
- `place.job` and `place.answer`: what the code does with the answer decides these. A call whose reply is matched against a fixed list is `decide` with a `decision` answer, even if the model writes text. A pick that comes with a written reason is a `structured` answer.
- `place.model`: the exact model id from the code or its config; `other` when it is not in the list or is set only outside the repo.
- `place.tools`: count the tools the agent is actually given on a call, not the handlers that exist.
