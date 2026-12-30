# House standard PB

House code: `PB`. This house is loaded only when a run names it explicitly.
**There is no default house.** A run that names none applies no house file at
all.

`PB` is an opaque label for one Bengali publishing house. Do not infer from it
whose standard this is; nothing in this repository says, and a reader does not
need to know in order to use the file.

This file is one of two house standards here, `PB` and `MB`. They agree on six
rules and differ on three. Neither is more correct than the other. Each is
correct for its own books. Load exactly one per manuscript — see
[`README.md`](README.md) in this folder, and the specification in the
repository README.

---

## Warning: apply in context, never blindly

**This is the most important section of the file.** Every rule below is a
suggestion for a human editor to judge. None is a find-and-replace
instruction. A checker that rewrites these words on sight will corrupt
correct prose.

### Homographs that must be left alone

| Word | Leave it alone when it means | Change it only when it means |
|---|---|---|
| হত | "killed, নিহত" — **never** rewrite this to হতো | "used to be" → হতো |
| মত | "opinion" | "like / as" → মতো |
| ভাল | "forehead" | "good" → ভালো |
| জিজ্ঞাসা | the formal noun — it stays as it is | (the verb জিজ্ঞেস → জিগ্যেস) |

**হত is the critical one in PB.** PB puts হত on the flagged side of a rule, but
হত meaning "killed" is perfectly correct and common. A checker that applies
`হতো ← হত` without reading the sentence will rewrite correct Bengali into
nonsense. If a tool cannot tell the two senses apart, it must report the
occurrence for a human rather than change it.

### Passages that are exempt entirely

সাধু-ভাষা passages, song lyrics, and quoted older texts are left untouched.
Follow the book's own apostrophe character rather than imposing one.

---

## Rules

Format: `preferred ← variant`. See the repository README for the full format
specification.

### Agreed — both PB and MB rule the same way

The safest entries to act on.

```
ভালো ← ভাল
মতো ← মত
জিগ্যেস ← জিজ্ঞেস
বয়সি ← বয়সী
ক’দিন ← কদিন
হল ← হলো
```

### House difference — PB and MB disagree

**These are not errors.** PB prefers the form on the left; MB prefers the form
on the right. Applying this section to an MB manuscript inverts that house's
standard throughout the book.

```
বড় ← বড়ো
ছোট ← ছোটো
হতো ← হত
```

### Not ruled on by PB

MB settles seven further words — কোনও, রং, সংগীত, ভয়ংকর, অলংকার, দু-পাশে,
দু-ধারে. PB does not rule on them. For a PB manuscript they are left to the
editor. Do not import MB's preferences here.

---

## Tokenisation note

ক’দিন carries an apostrophe, so a naive word-list lookup will split it and
report both halves as unknown. Handle it as a written form, not as a single
token. It is in neither bundled dictionary, which is expected and not a gap.
