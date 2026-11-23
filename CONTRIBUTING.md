# Contributing

> **Joined the organisation?** Start with [`ONBOARDING.md`](./ONBOARDING.md): two-factor sign-in, bringing your AI helper, and how the work is done.

This is the default contributing guide for every repository under `TMadeAlex` that has no `CONTRIBUTING.md` of its own.

## Before you contribute

This home was set up for TMade Alex as a gift, by a member of his community. Alex decides what stays. Please:

- **Only his own public words.** Anything said about Alex quotes his own public pages (his YouTube channel, his X and
  Instagram, TRADERMADE on Whop), in his wording, with the page and the date it was read. Nothing rounded up, nothing
  guessed, nothing promised.
- **A figure or a trading claim never stands alone.** A plain risk note sits beside it. A payout figure, a code or a
  partner is one line, never the headline.
- **His strategies are named, never written up.** Point to where he trades and teaches them.
- **Nothing private.** No direct messages, nothing from inside his Discord, no personal moments from his streams, no
  other people's names, no email address or phone number. Link to his own pages instead.
- **No image of his on `main`.** His art and photographs stay on his own pages until he says yes.
- **TRADERMADE means his community on Whop.** A market-data company shares the name; it is unrelated and is never
  linked or drawn from.
- Never put a password, a sign-in code or a key anywhere. Nobody here will ask for one.
- When you're unsure whether wording is right, open an issue and ask first. Alex decides what is said in his name.

## How to contribute

1. A small fix (a typo, a broken link) can go straight to a pull request into `main`.
2. For anything larger, open an issue first so it can be talked through.
3. A person with the role merges, **with a merge commit, never a squash**, so every author's credit survives. Helpers
   (AI assistants) open pull requests; they never merge.
4. Public rooms (`*-public`) are written by their syncs only. Change the private source instead.

## Commit messages: Gitmoji

Every commit subject starts with **one gitmoji in its colon form**, then a type, an optional scope, and the subject:

```text
:sparkles: feat(profile): the stream schedule, quoted from his X bio
:bug: fix(site): the Whop link points at whop.com/tradermade
:memo: docs(readme): the reading room explained in plain words
```

The twelve the fleet uses, and why the colon form, are in
[GITMOJI.md](https://github.com/drasticstatic/my-template/blob/main/GITMOJI.md). It is warn-only: a commit that doesn't
follow it still lands, with a one-line hint. Run `sh scripts/install-hooks.sh` once per clone for that hint and for the
secret scan. If an AI helped, credit it with one `Co-Authored-By:` line
([the spec](https://github.com/drasticstatic/my-template/blob/main/AGENT-SYNC/README.md)).

## Reporting problems

Security issues go through [`SECURITY.md`](./SECURITY.md), not a public issue. Anything else is welcome as an issue.
