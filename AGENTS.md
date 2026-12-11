# Rules for this repository

This repository is Kesh's design memory. When he says "save the element" about something on one of his sites, it is added here.

## Saving an element
- One folder per element under `elements/`, named in one or two plain words (`cursor`, `skills-row`).
- Copy the element out of the site so it works without the site: no imports from the site's code, no site-only class names, no build step unless the element cannot exist without one. Plain HTML, CSS and JS first.
- Keep it exactly as it behaves on the site at the moment he saves it. Do not improve it on the way in.
- Each folder has three things: the element, a `README.md`, and a `demo.html` that opens in a browser with nothing installed.
- The element's `README.md` says, in this order: what it is in one sentence, how it behaves (every state), how to install it (the shortest way first), how to adjust it, how to remove it, and where it came from.
- Add a row for it to the table in the top `README.md`.
- If an element is saved again later, update its folder in place and say what changed in the commit subject.

## Writing
- Plain words, short sentences, no sales language. No em dashes or en dashes.
- Every install instruction must be tested before it is committed.

## Commits
- Plain imperative subject lines. No co-author lines and no mention of any AI tool in commits or files.
