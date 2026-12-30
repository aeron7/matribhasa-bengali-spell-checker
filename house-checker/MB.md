# House standard MB

House code: `MB`. This house is loaded only when a run names it explicitly.
**There is no default house.** A run that names none applies no house file at
all.

`MB` is an opaque label for one Bengali publishing house. Do not infer from it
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
| হত | "killed, নিহত" — **never** rewrite this to হতো | (MB already prefers হত; see below) |
| মত | "opinion" | "like / as" → মতো |
| ভাল | "forehead" | "good" → ভালো |
| জিজ্ঞাসা | the formal noun — it stays as it is | (the verb জিজ্ঞেস → জিগ্যেস) |
| কোনো কোনো | the reduplicated form is acceptable and is not changed | (single কোনো → কোনও) |

On হত: MB prefers হত for the past habitual, so this house will not rewrite হত
away. The error to guard against here is the reverse — do not "correct" a হত
that already means "killed", and do not let the rule `হত ← হতো` pull a হতো
into a sentence where the sense is wrong.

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

**These are not errors.** MB prefers the form on the left; PB prefers the form
on the right. Applying this section to a PB manuscript inverts that house's
standard throughout the book.

```
বড়ো ← বড়
ছোটো ← ছোট
হত ← হতো
```

### MB only — PB does not rule on these

Seven further words MB settles and PB leaves open. Do not apply this section
to a PB manuscript.

```
কোনও ← কোনো
রং ← রঙ
সংগীত ← সঙ্গীত
ভয়ংকর ← ভয়ঙ্কর
অলংকার ← অলঙ্কার
দু-পাশে ← দুপাশে
দু-ধারে ← দুধারে
```

---

## Tokenisation note

ক’দিন carries an apostrophe, and দু-পাশে and দু-ধারে carry a hyphen, so a
naive word-list lookup will split them and report the halves as unknown.
Handle them as written forms, not as single tokens. None of the three is in
either bundled dictionary, which is expected and not a gap.
