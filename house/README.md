# House standards

A dictionary and a house list answer two different questions. Keep them
apart.

- **The dictionary** (`dict/`, `wordlist/`) answers *does this word exist in
  Bengali?* It is upstream hunspell data. It carries no house opinion, and
  nothing in this folder is mixed into it.
- **A house list** answers *this publisher writes it which way?* Both
  spellings already exist and are both real Bengali. The list records a
  preference, not a correction.

Treating the second as the first is how a spell checker starts reporting
correct prose as wrong.


## The two files

| File | Standard |
|---|---|
| `PB.txt` | House standard PB |
| `MB.txt` | House standard MB |

Two Bengali publishing-house preference sets. They agree on six rules and
differ on three:

| | PB | MB |
|---|---|---|
| | বড় | বড়ো |
| | ছোট | ছোটো |
| | হতো | হত |

Neither column is an error. Each is correct for its own books. MB rules on
seven further words (কোনও, রং, সংগীত, ভয়ংকর, অলংকার, দু-পাশে, দু-ধারে) that
PB leaves open.


## How to use them

**Load exactly one house file per manuscript, chosen by which house the book
is for.** Running the wrong one does not fail loudly — it inverts three rules
and produces confident nonsense, rewriting বড়ো to বড় throughout a book whose
house wants বড়ো. There is nothing in the text itself that will tell a checker
which list applies. A human has to say.

Do not merge the two files. Do not fall back from one to the other.


## Format

One rule per line:

```
preferred ← variant
```

UTF-8, NFC-normalised. `#` starts a comment; blank lines are ignored. Rules
are grouped under comment headers into the ones both houses agree on, the
three where they split, and — in `MB.txt` — the ones only MB rules on. A
parser that ignores comments and reads the arrow lines gets the whole list;
a parser that reads the section headers too can tell a house disagreement
from a settled rule, which is worth doing.


## Two things that break naive checkers

**Context.** Several entries are homographs and must not be rewritten on
sight. হত meaning "killed, নিহত" stays হত and must never become হতো — this
matters most in `PB.txt`, where হত sits on the flagged side of a rule while
হত meaning "killed" is perfectly correct. মত meaning "opinion" stays; only
মত meaning "like/as" becomes মতো. ভাল meaning "forehead" stays. The formal
noun জিজ্ঞাসা stays. Sadhu-bhasha passages, song lyrics and quoted older
texts are left alone entirely, and the book's own apostrophe character is
kept. Each file repeats this in full.

**Tokenisation.** ক’দিন carries an apostrophe; দু-পাশে and দু-ধারে carry a
hyphen. A naive word-list lookup splits them and reports the halves as
unknown. None of the three is in either bundled dictionary, which is
expected, not a gap.


## Adding your own

Bengali house standards are set per publisher and they disagree. If yours
differs, add a file in the same shape — two initials, the same `preferred ←
variant` lines, the same context warning. The three-word split is the first
place to check.
