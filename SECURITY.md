# Security

## Report a problem privately

If you find a security problem in keepup, report it privately: open this repo's Security tab on GitHub and choose "Report a vulnerability". The report goes to the people who look after this repo, not to the public. Please do not open a public issue for it.

## What is in scope

- The plugin's instructions in [plugin/](plugin/): anything in them that could make a coding agent send keepup code, a path, a key or a secret, run a command it should not, or change files outside the copy of the repo it makes.
- keepup's server, the door, at https://uillxssopyeklnhlrkfj.supabase.co/functions/v1/door: anything that gets a caller past what it should refuse, or lets one person read what keepup keeps for another.
- The sign-in page, at https://keepup.colvra.ai/sign-in/.

## Keep keys and personal data out

Never put an invite key, a sign-in token, any other key or anyone's personal data in a public issue or pull request. If a report needs one to show the problem, say so in the private report and leave the key out.
