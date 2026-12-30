<img src="assets/matribhasa-logo.png" alt="Matribhasa" width="420">

# Matribhasa Bengali Spell Checker (West Bengal Edition)

Bengali spelling data for checking manuscripts against the **West Bengal
standard** (`bn_IN`). Data only: dictionaries, word lists, and house-spelling
lists kept separate from them. There is no program in this repository.

West Bengal and Bangladesh are two different written standards. This repository
represents the West Bengal one. The Bangladesh dictionary is included in a
clearly marked secondary folder for coverage comparison only.


## Contents

| Path | What it is |
|---|---|
| `dict/bn_IN.dic`, `dict/bn_IN.aff` | The primary dictionary. hunspell Bengali (India), upstream bytes, unmodified. |
| `dict/COPYING`, `dict/Copyright.upstream.txt`, `dict/README.upstream.txt` | The upstream licence, copyright notice and README, verbatim. |
| `dict/secondary/bn_BD/` | Bangladesh-standard hunspell dictionary. Supplementary. Not the standard this repository represents. |
| `wordlist/bn_IN.words.txt` | Plain one-word-per-line list extracted from `bn_IN.dic`. **264,747 lines.** |
| `wordlist/bn_BD.words.txt` | The same treatment applied to `bn_BD.dic`. **80,169 lines.** |
| `house-checker/PB.md`, `house-checker/MB.md` | Two house standards, as `preferred ← variant` rules. Kept out of the dictionary data. |
| `house-checker/README.md` | Short guide to the folder. Full specification is below. |
| `LICENSE`, `NOTICE` | Licence text and per-file attribution. |

`wordlist/bn_IN.words.txt` is the file intended for hand-editing.


## Sources

**`dict/bn_IN.*`** — Fedora source package `hunspell-bn`.

- Package page: https://packages.fedoraproject.org/pkgs/hunspell-bn/hunspell-bn
- Tarball: https://src.fedoraproject.org/repo/pkgs/hunspell-bn/bn_in.1.0.0.tar.gz/6c2d223ea285bd564a9e156af847b9da/bn_in.1.0.0.tar.gz
- MD5 `6c2d223ea285bd564a9e156af847b9da`, verified on download.
- Retrieved 2026-12-30.

The word list behind it is the Ankur / bengalinux Bengali list by Taneem Ahmed
and Dr Abhijit Das, converted to hunspell by Laszlo Nemeth; the affix rules in
`bn_IN.aff` were added by Anish Patil. Full attribution is in `NOTICE`.

**`dict/secondary/bn_BD/`** — https://github.com/LibreOffice/dictionaries/tree/master/bn_BD,
retrieved 2026-12-30.


## Counts

Measured on the files in this repository, not quoted from upstream.

| | `bn_IN` | `bn_BD` |
|---|---|---|
| Entries declared on the `.dic` count line | 266,742 | 87,639 |
| Entry lines in the `.dic` | 266,742 | 87,639 |
| Unique words after stripping affix flags and NFC-normalising | 264,747 | 80,169 |
| Affix rule lines in the `.aff` | 104 `SFX` (52 suffix classes), 0 `PFX` | 1,026 `SFX`, 1,019 `PFX` |

Comparing the two normalised word lists:

- in both: **52,088**
- `bn_IN` only: 212,659
- `bn_BD` only: 28,081
- union: **292,828**

So the two standards agree on well under a fifth of their combined vocabulary.
Neither is a superset of the other, and the differences are not only
orthographic — each holds a large body of words the other simply lacks.

A caution about that gap, from sampling it: the words unique to either side
are not mostly core vocabulary. A large share are proper nouns and
transliterations (হেনরিক, ডেনসো on one side, পিএনবি on the other), alongside
genuine entries the other list lacks — আঁকিতে and উৎরতে in `bn_IN`, সমঝদারি
and যেমনি in `bn_BD`. Do not read the union as 292,828 useful words.


## Unicode normalisation — read this before writing a lookup

**54,868 of the 266,742 `bn_IN` entries (20.6%) are not NFC-normalised.** A
naive exact-match lookup against the raw `.dic` will silently fail on a fifth
of the dictionary.

The cause is the Bengali nukta letters ড় (U+09DC), ঢ় (U+09DD) and য় (U+09DF).
The `.dic` stores them precomposed: ড় appears in 14,260 entries, য় in 40,673,
ঢ় in 144. Those three code points are on the Unicode composition exclusion
list, so NFC does **not** produce them — NFC decomposes them into base letter
plus U+09BC NUKTA. Text typed on an ordinary Bengali keyboard, and text that
has been through any NFC-normalising pipeline, is therefore in the decomposed
form, while the dictionary is in the precomposed form. The strings look
identical on screen and never compare equal.

বড় is the standard example: as it sits in `bn_IN.dic` it is `U+09AC U+09DC`;
NFC-normalised it is `U+09AC U+09A1 U+09BC`.

Normalise both sides to NFC before comparing. `wordlist/bn_IN.words.txt` is
already NFC-normalised, which is the main reason it exists.


## Why affix handling matters

`bn_IN.aff` carries 104 suffix rule lines in 52 classes — the Bengali case,
plural, classifier and verb-tense endings (`-র`, `-কে`, `-ের`, `-গুলো`, `-ছিলেন`
and so on). Entries in the `.dic` are tagged with the flags that apply to them,
so the dictionary's real coverage is far larger than its 266,742 stems.

The difference is not academic. Run over a 135,000-word Bengali manuscript,
exact matching against the stem list flagged **43.7%** of word types as unknown.
With affix stripping, that fell to **12.5%**. A checker built on plain word-list
membership will bury the real errors under tens of thousands of false
positives. Use a hunspell engine, or implement the `.aff` rules.


## The house-checker stage

This section is the specification. It is written so that someone — or some
agent — arriving with no prior context and no way to ask a question can
implement the stage correctly and use the same nomenclature.

### 1. Why this stage exists, and what it is not

A dictionary answers one question: **is this a word?** It cannot answer the
other one: **which of two real spellings does this publisher prefer?**

`bn_IN` accepts ভাল and ভালো, মত and মতো, বড় and বড়ো. Every one of those is
correct Bengali. Choosing between them is an editorial decision, and in
Bengali trade publishing it is settled per house, differently by different
houses. No dictionary can make that choice, and a dictionary that is edited
to make it stops being a dictionary.

So the choice lives in its own stage, with its own files, in
`house-checker/`.

**A house file is not a list of errors.** Both sides of every rule in it are
real words. It records a preference. Any tool that reports a house variant to
a user as a "spelling mistake" is misrepresenting it; the correct wording is
a house variant, or a house difference.

### 2. Nomenclature

```
house-checker/<CODE>.md
```

- `house-checker/` — the folder. One per repository.
- `<CODE>` — a **two-letter uppercase** house code: `PB`, `MB`, and so on.
- `.md` — Markdown, so each file carries its warnings as prose next to its
  rules.
- One file per publishing house. One house per file. Never two houses in one
  file.

A code is an **opaque label**. It identifies a house and tells you nothing
else. A reader must not expect to learn from this repository which publisher
a code refers to, and must not guess. Treat `PB` and `MB` as arbitrary
identifiers that happen to be stable.

The two files present are [`house-checker/PB.md`](house-checker/PB.md) and
[`house-checker/MB.md`](house-checker/MB.md).

### 3. Selection

The house is chosen by a parameter. Call it `house`; as a command-line flag,
`--house`. Its accepted values are the house codes available in
`house-checker/`, matched case-insensitively and normalised to uppercase.

| Parameter | Behaviour |
|---|---|
| `--house PB` | Load `house-checker/PB.md`. Apply it. |
| `--house MB` | Load `house-checker/MB.md`. Apply it. |
| *(not given)* | Load **no** house file. Run house-agnostic. |

**There is no default house.** If no house is named, the run does not fall
back to one, does not pick the first file in the folder, and does not merge
the files. It goes straight to the dictionary and the remaining checks, and
its report must state plainly that **no house standard was applied**.

**Exactly one house loads per run.** Houses are never combined. Two houses
disagree on three words; merging them would mean holding both sides of the
same rule at once.

A run with no house named is a legitimate run: a generic Bengali spell check.
A run that names a house is a house check. They are different jobs and their
reports should say which one was done.

### 4. Precedence

When a house file is loaded:

1. **The house stage runs first.** Every rule in the file is applied to the
   text before any other check sees it.
2. **The house stage supersedes.** A word the house file rules on is decided
   there. No later stage may re-open that decision — not the dictionary, not
   affix matching, not suggestion ranking, not a frequency heuristic.
3. **Everything else runs afterwards**, on what the house stage did not
   rule on.

The reason is that the dictionary accepts both sides of every house rule. If
the dictionary ran first, or were allowed a second opinion, it would mark
both forms acceptable and the house rule would never take effect.

### 5. Failure

| Condition | Required behaviour |
|---|---|
| `house-checker/` is missing or contains no house files, and a house was named | **Stop.** Error naming the folder. |
| A house was named and `house-checker/<CODE>.md` does not exist | **Stop.** Error naming the file and listing the codes that do exist. |
| No house was named | Proceed house-agnostic, and say so in the report. |

Both failures are hard. **Never degrade quietly.** A checker that cannot find
its house file and carries on anyway produces a clean-looking report on a
book that was never checked against the standard it was supposed to be
checked against — which is worse than a checker that refuses to run, because
the refusal is visible and the clean report is not.

Note the asymmetry, and keep it: *no house named* proceeds, *a house named
but not found* refuses.

### 6. File format

Rules live in fenced code blocks. One rule per line:

```
preferred ← variant
```

The arrow is U+2190 LEFTWARDS ARROW, read as "prefer the left form over the
right". Everything outside the fenced blocks is prose for a human and may be
ignored by a parser. Files are UTF-8 and NFC-normalised. The Markdown heading
above each block says what kind of rules it holds.

Three kinds of rule, each under its own heading:

**An agreed word** — both houses rule the same way. The safest to act on.

```
ভালো ← ভাল
```

**A house-difference word** — the houses disagree. `PB.md` carries
`বড় ← বড়ো`; `MB.md` carries the same pair inverted:

```
বড়ো ← বড়
```

Neither is an error. Each is correct in its own house. These are the rules
that make running the wrong file damaging, because applying one house's
version to the other's book reverses the standard throughout.

**A word one house does not rule on** — `MB.md` settles কোনও, রং, সংগীত,
ভয়ংকর, অলংকার, দু-পাশে and দু-ধারে; `PB.md` leaves them to the editor:

```
কোনও ← কোনো
```

A rule absent from a house file means that house has no opinion. It does not
mean the variant is wrong, and it must not be filled in from another house.

**Tokenisation.** ক’দিন carries an apostrophe; দু-পাশে and দু-ধারে carry a
hyphen. A naive word-list lookup splits them and reports the halves as
unknown. Handle them as written forms, not single tokens. None of the three
is in either bundled dictionary, which is expected and not a gap.

### 7. Adding a house

1. Pick an unused two-letter uppercase code.
2. Copy the shape of an existing file: a heading, the statement that the code
   is opaque, the context warning in full, then the rule blocks.
3. List **only** the words where that house differs from plain usage, or
   where it settles a choice others leave open. A house file is a list of
   disagreements, not a dictionary. If a word is uncontested, leave it out.
4. Mark which rules are shared with other houses and which are that house's
   own, using the same headings.
5. Keep the context warning. It is not boilerplate; it is the part that stops
   the file doing damage.

Nothing else in the repository needs changing. The folder is the registry.

### 8. Standing context rule

**These files are suggestions for a human editor. They are never a
find-and-replace table.** This applies to every house, every rule, and every
run.

Several entries are homographs. Applied blindly they will corrupt correct
sentences:

| Word | Stays as it is when it means | Change only when it means |
|---|---|---|
| হত | "killed, নিহত" | "used to be" → হতো |
| মত | "opinion" | "like / as" → মতো |
| ভাল | "forehead" | "good" → ভালো |
| জিজ্ঞাসা | the formal noun | *(the verb জিজ্ঞেস → জিগ্যেস)* |
| কোনো কোনো | reduplicated, acceptable | *(single কোনো → কোনও in MB)* |

**হত deserves particular care in `PB.md`,** where it sits on the flagged side
of the rule `হতো ← হত` while হত meaning "killed" is perfectly correct and
common. A tool that cannot distinguish the senses must report the occurrence
for a human rather than change it.

Whole passages are exempt: সাধু-ভাষা passages, song lyrics, and quoted older
texts are left untouched. Follow the book's own apostrophe character rather
than imposing one.

Measured against the bundled data, the dictionary cannot stand in for any of
this: `bn_IN` accepts every variant form that `PB.md` flags, and is missing
বয়সি, which `PB.md` prefers.


## Known limitations

- Coverage of modern vocabulary, technical terms and proper nouns is thin. The
  underlying word list dates from 2004, with affix work in 2014.
- Neither dictionary can enforce a house standard; see above.
- `bn_IN.aff` has no prefix rules and no compounding rules.
- No openly-licensed Samsad (Sahitya Samsad) dictionary data exists, so none is
  included here.


## Licence

**GPL-2.0-or-later**, because that is the licence of the data this repository
carries, and it cannot be relicensed.

The hunspell `bn_IN` files are GPL-2.0-or-later. The LibreOffice `bn_BD` files
are GPL-2.0-or-later. The word lists in `wordlist/` are mechanical derivatives
of those files and inherit the same terms. `LICENSE` is the GPL-2.0 text as
shipped in the upstream `bn_IN` tarball.

Per-file copyright holders, upstream URLs and the exact derivation steps are in
`NOTICE`.

The Matribhasa logo in `assets/` is the publisher's mark and is excluded from
that grant.
