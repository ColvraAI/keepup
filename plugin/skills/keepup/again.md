# A second run

`last_run` gave the form your session sent last time (`answers`), the commit it was made at, its form `version`, the levers shown then, and the pull requests keepup opened. You start from that form and read only what changed. Unless this session made the last run, its private notes are gone: you know each old place by its id, kind and note, not by its file.

keepup reuses what your session found last time at a place when two things hold: its id is not in `changed`, and its answers in the form you send are exactly the kept ones. So keep every answer of a place you did not read again exactly as it came, without rewording a note or a label or recounting, and name in `changed` everything you did read again.

1. List what changed: `git diff --name-status '<commit>' HEAD`, and add `git status --porcelain` for work not yet committed (both with `-- '<subfolder>'` when the repo is a subfolder). These lists of names are for you; they are never sent.
2. For each changed file that is source code, read the file and its diff (`git diff '<commit>' -- '<file>'`, quoted as the skill says). Find the places in it, now and before the change.
   - A place still there keeps the old id of the kept entry it was: the same kind doing the same job, judged from the diff and the old note, even when its note now reads differently. Note its file and line, and add its id to `changed`. Answer its form questions again: read the changed file and, where an answer depends on a caller or another file that did not change, just the part of it you need. An answer the diff does not bear on stays exactly the kept one.
   - A place that is new gets an id the kept form never used, and goes in `changed`.
   - A place the diff removed drops its old entry.
   - `last_run` gives no fit answers, and keepup asks every test of a place in `changed` again.
3. Re-answer a `repo` question only when a changed file bears on it: a manifest for languages and dependencies, a CI file or a script for checks, an agent setup file for the coding agents. If you re-answer any, add `"repo"` to `changed`. Recount every `count` question of the repo as places.md says: keepup leaves the repo's counts out when it decides reuse, so a new count alone does not stop it.
4. If `questions` gave a newer `version` than `last_run`, send the new one and answer each new question. A place whose answers that changes is read again and goes in `changed`.

If `last_run` lists `changes`, say in one line each, before you read, what keepup made last time: the lever, and a branch, a patch, or a pull request with its link. The change skill can bring a pull request up to date.

Go on from step 4 of the skill, sending `changed` with `repo_key` and `commit` (today's `git rev-parse HEAD`), and with `token` when there is one. Read only the places each test lists. `files_read` is the count of changed files you read this run.

The screen is the same as on a first run, and says what changed under its first line: show it as step 7 of the skill says, and add nothing of your own about what changed. When a mark names a place in `reused`, find its file by its kind and note only then, and read it there to write a `today` line.
