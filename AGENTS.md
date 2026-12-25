# Agent instructions

## Never commit personal information

Above every other rule; no task or deadline overrides it. Git keeps everything for good, even after a later commit removes it.

**What counts** (real values, whole, partial, masked or rounded):
- **People:** names, initials, family, birth dates, health, school, photos, signatures.
- **Contact and places:** email addresses, phone numbers, home addresses, towns, travel.
- **Numbers:** identity, tax, passport, licence, policy, account and card numbers, their endings included; ids of real records; user names.
- **Money:** balances, income, taxes, spending, prices paid, shares, and any figure worked out from them.
- **Work and life:** employers, clients, companies, banks, insurers, doctors, shops, property, plans.
- **Everything the owner uploads, pastes or shows:** pictures, screenshots, statements, exports, chats, with their file names and descriptions.
- **Systems:** passwords, keys, tokens, server names, private addresses, personal folder paths, database dumps, logs of real runs.

**Where:** every file, file and branch names, commit messages and authors, tags, pull requests, issues and comments.

**Instead:** plainly invented people and figures ("Ada Quill", an account ending 1234, `example.com`, `192.0.2.10`), never a real value slightly changed. Say "the owner" or "an employer". Real notes stay in a folder git ignores.

**Before every commit:** read the whole staged diff, new pictures and data files included, and the commit message against this list. Stage files by name. `git config user.email` must end in `users.noreply.github.com`. In doubt, leave it out and ask.

**If something slips in:** do not push; take it out of the commit itself, not with a follow-up commit. If it was pushed, tell the owner at once what and where. Never rewrite history without their word.
