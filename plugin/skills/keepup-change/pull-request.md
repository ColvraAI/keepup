# What the pull request says

A reviewer reads it to decide whether to merge, so it is short, plain and honest about what was not checked. Everything about the lever, its number and its source comes from the door's `lever` result; never add to it.

**Title:** what changes and the number, in one line, such as "Route new tickets with <lever name> · <the number's headline>".

**Body**, in this order:

- **Where:** the file and line of each place changed.
- **What is new:** the lever's name, what it is, and since when it is available.
- **Why it fits:** one or two lines on this place, from your reading.
- **What changes:** what the new path does, the switch that turns it on, and that it starts off with today's path as the fallback.
- **The number:** its headline, whose number it is, the exact words and the link it came from, and the date read. For a number worked out for this repo, its steps. For keepup's own number, its label and how it was reached.
- **Risks:** from the lever.
- **Undo:** from the lever.
- **What was run:** each check, before and after, with its result.
- **What was not checked:** every check you could not run and why, what the lever's own test could not check (`tested.not_checked`), and that the new path was not tried against the live service.
- **Packages added:** each with its exact version. An item that a file in the repo only pins, and that keepup did not install, is named as pinned, not added.
- **Other places that fit:** places the brief showed as fits that this pull request does not change, by file and line, for a follow-up.
- **For you to do:** a checklist of what only a person can do, from the lever's needs, such as creating an account, adding a key to the environment, or an admin setting. Never a key's value.
- A last line: "Made by keepup. A draft: a person reviews and merges it."
