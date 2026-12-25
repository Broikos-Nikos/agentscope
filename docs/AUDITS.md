# The audits

Commit messages cite identifiers like `AGLIC-F1`. This is what they refer to.

Three audit passes and the workspace sweeps. The passes were run by a separate
agent against one assigned perspective, with no write access to this project.

**30 findings, 20 closed, 10 open**, across the 3 perspectives that produced them.

Held to the workspace queue this project is built from by
`tools/check-audit-status.mjs`, which fails if a row here says anything the
queue does not.

## `AME`, measurement

The measurement auditor: is every number reproducible, is the sample size stated,
is any comparison unfair. Filed 2026-09-26, with an appendix of hand labels for
all 108 entries added the same morning at this session's request.

5 findings, 2 closed.

| id | severity | status | finding |
|---|---|---|---|
| `AME-F1` | high | fixed, tick 191 | Nearly half the mode records are a word used in another sense |
| `AME-F2` | high | fixed, tick 191 | "All six clear the bar only from entry 80" is decided by a false positive and a byte count |
| `AME-F3` | medium | open | "With a run" is true of 85 of 108 entries and is not tied to the mode |
| `AME-F4` | medium | open | "108 entries across 107 ticks, to tick 104" |
| `AME-F5` | low | open | The claims gate holds the table and the headline, not the prose around them |

## `AHS`, hostile stranger

The hostile stranger: somebody who did not build this, on a phone, on a slow
connection, with the keyboard, trying to make it fall over. Filed 2026-09-26.

4 findings, 2 closed.

| id | severity | status | finding |
|---|---|---|---|
| `AHS-F1` | high | fixed, tick 193 | On a phone a mark is 2.3 pixels wide, so nobody can open the entry they mean |
| `AHS-F2` | medium | open | A second click while the log is downloading can open the wrong entry |
| `AHS-F3` | medium | open | When the log fails to download, the panel says "fetching the log" for the rest of the visit |
| `AHS-F4` | medium | fixed, tick 193 | From the keyboard, an opened entry is 645 Tab presses away |

## `ARC`, recruiter

The recruiter: ten seconds on the page, then two minutes if the ten seconds
earned them. Filed 2026-09-26.

4 findings, 1 closed.

| id | severity | status | finding |
|---|---|---|---|
| `ARC-F1` | high | fixed, tick 194 | Nothing a recruiter reads in ten seconds says the agent is an AI |
| `ARC-F2` | medium | open | Between the headline and the picture sits the project's private vocabulary |
| `ARC-F3` | medium | open | The picture cannot be read on a phone, and it opens below the headline |
| `ARC-F4` | medium | open | Nothing is written for the About box |

## `self`, swept from elsewhere (not an audit pass)

Not a perspective and not an agent. Findings raised against this project while
a class found somewhere else in the workspace was being swept across all eight,
kept here because commit messages cite them like any other.

16 findings, 14 closed.

| id | severity | status | finding |
|---|---|---|---|
| `ASRC-F1` | medium | fixed, tick 269 | The live page has no link to the repository it is about. Measured on all sixteen live pages at tick 258, after the auditor corrected an eleven that was the number of published audit lists rather than of live pages: five have no link to the repository, and four of those five carry no anchor at all. agentscope, chunkline, evalkit and watch-it-think have none; tokenlab has one anchor and it is not to GitHub. A visitor who arrives from a card or a search result cannot reach the code the page is an argument about. Fixed tick 269: the link is written into index.html rather than by the script, because the script sets the footer's textContent and a reader without JavaScript needs it most. Measured at 1280, 390 and 360, the same at all three: the anchor is 242.89 by 17 inline and 242.89 by 26.59 with 0.3rem of vertical padding, which is what carries it over the 24 by 24 of WCAG 2.5.8 AA. Inline and not inline-block, which is semcache's BH3-A2: with the rule stripped inside the page every line of the footer sits exactly where it sits with it, 0 of 4, 6 and 6 moved, and the footer is the same height either way. The footer's text is now inside a `<p>` so the link can be its sibling, and that paragraph's default margin is zeroed: the auditor measured it moving every line of that text down by 12 pixels, 34 from the footer top to 46, and held the push until it was put back. Held by `tools/check-repo-link.mjs` from tick 269. It reads the page's markup with comments, `script`, `noscript` and `template` taken out, and and walks the tags from there, so it asks where an anchor sits rather than whether a string is present. It refuses one inside `script`, `noscript` or `template`, inside an element carrying `hidden`, or inside an element whose `data-` hook that project's own source overwrites with `textContent`, `innerHTML` or `replaceChildren`. Nine breaks fail it: the anchor deleted, commented out, emptied of text, reduced to `&nbsp;`, moved into the paragraph the script rewrites, moved into a different one the same script rewrites, left only in `noscript`, left only inside a `script` string, and nested two deep inside `hidden`. Five pages that are fine pass it: `aria-hidden="false"` on the paragraph, `data-footer-note` on the footer, a `title` with the word hidden in it, an icon link with no text before a good one, and the link inside a `data-` element no script writes to. The first version of the gate got the last five wrong, because matching text answers a question about structure badly. What it reads is markup and not a built page in a browser, so a link hidden by CSS, or removed by a script that does not use a `data-` hook, is outside what it can see. |
| `AREL-F1` | high | fixed, tick 195 | The project due to publish had neither a Pages workflow nor a publish document |
| `ACAP-F1` | medium | fixed, tick 223 | capture.mjs hands the committed GIF to ffmpeg and closes its browser outside a finally |
| `ACON-F1` | medium | fixed, tick 176 | Six mode buttons are bounded at 1.27:1 |
| `AGLIC-F1` | medium | fixed, tick 118 | The README claims MIT and the repository carries no LICENSE file and no gate holding the claim |
| `AGRP-F1` | medium | fixed, tick 182 | serve.mjs kills a process group the spawn never creates, so cleanup off Windows leaves the server running |
| `AHEAD-F1` | medium | fixed, tick 224 | The h1 ships empty and is written by script, so a slow or blocked load has no headline at all |
| `ASIZE-F1` | medium | fixed, tick 227 | The README says the entry text is 319 KB and the file is 326 KB, and nothing measures it |
| `APRE-F2` | medium | fixed, tick 173 | Picking a mode rebuilt every mark on the page to change three attributes and one sentence |
| `AGIF-F1` | low | open | The loop runs 6.88 seconds, above the five and a half tokenlab settled on |
| `ALAB-F1` | low | fixed, tick 191 | The page headline and the README counted different things and nothing compared them |
| `APRE-F1` | low | fixed, tick 165 | npm run verify started a server and handed the same missing browser to every gate in turn |
| `AREACH-F1` | low | fixed, tick 193 | The new list put data-entry on every row, which is the entry panel own hook |
| `AFF-F1` | low | fixed, tick 226 | npm run capture resolves ffmpeg off PATH and asks for it only after the browser has launched |
| `AHEAD-F2` | low | fixed, tick 236 | The headline in index.html is held against the build and against nothing else |
| `AFOLD-F1` | medium | open | The grid is 63 pixels onto the first screen at 1280 and off it at 390 |

## Auditor round 6, 2026-12-25: every count disagreed with its own rows

1 finding, 1 closed.

| id | severity | status | finding |
|---|---|---|---|
| `ACNT-F1` | low | fixed, tick 262 | The header said 29 findings, 17 closed, 12 open and the rows under it were 29, 18 closed and 11 open, and the section counts were out as well. Every count here was prose nobody read: `check-audit-status` matched each row to the queue and never looked at the sentence above them. Found by the auditor across six published lists at once, none of which agreed with itself. The gate computes every count from the rows it stands over now, and fails on a header off by one, a section count off by one, and a row moved between sections. |
