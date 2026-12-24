# Contributing

*How a change gets into `TMadeAlex`'s repositories.*

## In short

- Anyone may suggest a change. Nothing is accepted until a person with the role has read it.
- A small fix (a typo, a broken link): open a pull request. Anything bigger: open an issue first.
- Never put private or personal details, a password or a key into git.
- A security problem does not go in an issue: see [SECURITY.md](https://github.com/TMadeAlex/.github/blob/main/SECURITY.md).

> **Joined the organisation?** Start with [ONBOARDING.md](https://github.com/TMadeAlex/.github/blob/main/ONBOARDING.md): two-factor sign-in, connecting your AI helper, and how the work is done.

GitHub shows this page on every repository under `TMadeAlex` that has no `CONTRIBUTING.md` of its own.

## Words used here

- **Repository** ("repo"): a folder of files, with its whole history.
- **Issue**: a note on a repository: a question, a mistake, an idea. On a public repository anyone can read it.
- **Branch**: a separate line of work, so the shared copy stays as it is while you change things.
- **Commit**: one saved step of work, with a short message saying what changed.
- **Pull request**: a change laid out so a person can read every line before it goes anywhere.
- **Merge**: accepting that change into the shared copy.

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

## How a change travels

1. **Talk first** if it is bigger than a typo: open an issue on that repository.
2. **Make a short branch** and keep it to one change. Not a member? "Fork" the repository first: that makes your
   own copy to change.
3. **Open a pull request into `main`.** Say what changed and why. If there is an issue about it, name it.
4. **A person with the role merges, with a merge commit, never a squash** (a squash folds all the commits into one
   and drops who did what). AI helpers may open pull requests; they never merge.
5. Repositories ending in `-public` are filled by an automatic copy from a private one. Change the private source,
   not the public copy.

## Commit messages

Start each commit subject with one gitmoji (a short picture code) and a type, then plain words:

```text
:memo: docs(readme): the reading room explained in plain words
:sparkles: feat(profile): the welcome deck linked from the front page
:bug: fix(site): the map link
```

[GITMOJI.md](https://github.com/drasticstatic/my-template/blob/main/GITMOJI.md) lists the twelve these repositories use, and why they are written as `:name:`. It is a hint:
a commit that does not follow it still goes through. In your own copy, run `sh scripts/install-hooks.sh` once
(where the repository has that script) to get the hint and the secret scan.

## If an AI helped

Say so at the end of the commit message, on two lines ([the full spec](https://github.com/drasticstatic/my-template/blob/main/AGENT-SYNC/README.md)):

```text
Co-Authored-By: <helper> · <tool> · <company> [<model>]
<Platform>-Session: <link or id of the session>
```

## Where to ask

Open an issue on the repository, or look in [CONTACTS.md](https://github.com/TMadeAlex/.github/blob/main/CONTACTS.md).

## Licences

What you may reuse, and how, is explained in plain words in [LICENSE-NOTE.md](https://github.com/TMadeAlex/.github/blob/main/LICENSE-NOTE.md).
