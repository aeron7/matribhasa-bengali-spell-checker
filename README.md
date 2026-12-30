<img src="assets/matribhasa-logo.png" alt="Matribhasa" width="420">

# Matribhasa Bengali Spell Checker (West Bengal Edition)

Bengali spelling data for checking manuscripts against the **West Bengal
standard** (`bn_IN`). Data only: dictionaries, word lists and a house-spelling
list. There is no program in this repository.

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
| `house/matribhasa_house_spellings.txt` | The house standard: accepted forms, out-of-house forms, and the rules for applying them. |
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

Concrete cases that matter for house style: `bn_IN` has ছোট and বড়ো but not
বয়সি; `bn_BD` has বয়সি but neither ছোট nor বড়ো. This is why
`house/matribhasa_house_spellings.txt` has to override both.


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


## House spellings

A dictionary cannot enforce a house standard. `bn_IN` accepts both ভাল and
ভালো, both মত and মতো, both বড় and বড়ো — every one of them is a real Bengali
word. Choosing between them is an editorial decision, and it is made per
publisher. `house/matribhasa_house_spellings.txt` records the standard of a
Kolkata trade-publishing house: 9 accepted forms, 9 out-of-house forms, and
the mapping between them.

| Accepted | ভালো · মতো · জিগ্যেস · বড় · ছোট · বয়সি · ক’দিন · হল · হতো |
|---|---|
| **Out of house** | ভাল · মত · জিজ্ঞেস · বড়ো · ছোটো · বয়সী · কদিন · হলো · হত |

Two warnings, both of which a checker must respect or it will do more harm
than good.

**The list is not universal.** Bengali houses disagree with one another, on
exactly three words: this standard writes বড়, ছোট and হতো where other houses
write বড়ো, ছোটো and হত. Both sets are right for their own books. Merging the
two, or applying one to a manuscript that belongs to the other, corrupts the
text. Anyone forking this repository should expect to change those three
entries first.

**Every entry is applied in context, never blindly.** This is the point that
matters most. The homographs are the trap: মত meaning "opinion" stays মত, and
only মত meaning "like/as" becomes মতো; হত meaning "killed, নিহত" stays হত and
must not be rewritten to হতো; ভাল meaning "forehead" stays ভাল; the formal
noun জিজ্ঞাসা stays. Sadhu-bhasha passages, song lyrics and quoted older texts
are left alone entirely, and the book's own apostrophe character is kept. The
file is a list of suggestions for a human to judge, not a search-and-replace
table. A checker that rewrites any of the above is worse than no checker.

Measured against the bundled data: `bn_IN` is missing বয়সি, `bn_BD` is missing
ছোট, ক’দিন is in neither (it carries an apostrophe, so a word-list lookup will
split it), and `bn_IN` accepts all nine out-of-house forms. The house file has
to override both dictionaries in both directions.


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
