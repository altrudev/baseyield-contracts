# Experiments / R&D log

Maintained by Valentyn Rukhaylo (ALTRU.dev).

A short, dated record of the real technical unknowns hit in this project: what was uncertain, why the usual approaches didn't settle it, what was tried, what happened, and what Val decided next. Routine work (styling, copy, known fixes) doesn't go here.

## How to log

**Option 1: this file.** Append an entry whenever you hit something you couldn't solve with known methods:

```
## YYYY-MM-DD: short title
- Unknown: what we didn't know how to do, or whether it would work
- Why it wasn't obvious: what standard approaches or docs said, and why that didn't settle it
- Tried: the approach and why we expected it to work
- Result: what happened, with numbers if there are any
- Decided (Val): keep, change or drop, and why
```

Entries written after the fact keep the date the work happened and say so: `(written YYYY-MM-DD from <source>)`.

**Option 2: commit prefix.** For smaller steps, start the commit message with `exp:` and keep it to one line:

```
exp: tried X because Y; result Z
```

Find them later with `git log --oneline --grep '^exp:'`.

## Log

<!-- Newest entries at the bottom. -->
