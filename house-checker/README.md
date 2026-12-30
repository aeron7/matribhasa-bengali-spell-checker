# house-checker

House standards. One file per publishing house, named `<CODE>.md`.

| File | House code |
|---|---|
| [`PB.md`](PB.md) | `PB` |
| [`MB.md`](MB.md) | `MB` |

A code is an **opaque label**. It identifies a house; it does not tell you
which one, and nothing in this repository does. You do not need to know in
order to use the files.

The full specification — selection, precedence, failure behaviour, file
format, and how to add a house — is in the **repository README**, section
*The house-checker stage*. This page is the short version.


## What these are, and what they are not

A dictionary answers *is this a word?* A house file answers *which of two real
spellings does this publisher prefer?* Both spellings are correct Bengali.
**Neither file is a list of errors.**

That is why `house-checker/` is kept out of `dict/` and `wordlist/`. No word
from here has been added to the dictionary data, and the dictionary data
privileges neither house.


## Selection, in brief

- **A house is named** → load that one file. No merging, no fallback.
- **No house is named** → load nothing. The run continues as a generic,
  house-agnostic Bengali check, and must say in its report that no house
  standard was applied. There is **no default house.**
- **A house is named but its file is missing, or this folder is empty** →
  **stop with an error.** Do not continue.

The difference matters: naming no house is a legitimate run; naming a house
that cannot be found is a broken one.


## Precedence, in brief

The house file runs **first** and **supersedes**. A word it rules on is
decided there, and no later stage — dictionary, affix matching, suggestion
ranking — may re-open that decision. Everything else is checked afterwards.


## The two houses differ on three words

| PB | MB |
|---|---|
| বড় | বড়ো |
| ছোট | ছোটো |
| হতো | হত |

Neither column is an error. MB rules on seven further words (কোনও, রং, সংগীত,
ভয়ংকর, অলংকার, দু-পাশে, দু-ধারে) that PB leaves open. Running the wrong file
does not fail loudly — it inverts these three rules across a whole book.


## Standing warning

These files are suggestions for a human editor, **never a find-and-replace
table**. Several entries are homographs and will corrupt real sentences if
applied blindly — above all হত meaning "killed, নিহত", which must never be
rewritten to হতো. Each file states its own context rules in full; read them
before acting on any rule.
