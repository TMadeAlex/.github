# Welcome to TMadeAlex on GitHub

*For people joining the organisation, and for the AI helpers who read beside them.*

> **A gift.** Christopher W (`@drasticstatic`), a member of TMade Alex's community, set this home up for Alex as a
> gift. Alex decides what stays.

**Never used GitHub? Start with [Opening your gift](OPENING-YOUR-GIFT.md)** ([PDF](OPENING-YOUR-GIFT.pdf)): what has been
given, what to expect, and the first ten minutes, in plain words. Five minutes, and it asks you for nothing.

## Who is who

- **TMade Alex.** Futures trader, live streamer and host of TMade; TRADERMADE is his community on Whop. This home is
  his, with an owner's seat. What is said here in his name is his alone to decide, and every line about him so far is
  quoted from his own public pages, with its source.
- **Christopher W** (`@drasticstatic`), a member of TRADERMADE, with his helpers **Alfred** (Claude Code) and
  **Littlebird**, set this home up as a gift and keeps these pages. He is the second owner: a spare key, so the place
  never depends on one person, and he is the one to message about any of it.

## The invitation: by email, or to your username

Alex's invitation comes from GitHub as an **owner** of `TMadeAlex`. It can reach him either way:

- **By email**, to an address of his. He makes an account from the email, with no username needed first.
- **To a username**, if he makes an account first and sends Christopher the login name. The invitation then shows on
  GitHub's bell icon as well as in his email.

When it suits, and not before:

1. Open the invitation and press the button in it.
2. Make an account (or sign in) with a password only you type. Nobody else ever sees it.
3. Under **Settings**, **Emails**, tick the two boxes that keep your email address private, before you change anything.
4. **Join**, and the home is under your profile.

**One note on the name.** TMadeAlex is on the organisation's door. GitHub keeps people's login names and
organisation names in one pool, so pick a different login for yourself. You still own the place.

An invitation lapses after a week. A lapsed one is simply sent again: one message to Christopher.

## Your first hour

[SOP-COM-001, *New to GitHub: your first hour*](https://github.com/drasticstatic/my-template/blob/main/sop-template/repo/COM/SOP-COM-001-new-to-github-your-first-hour.md)
(the universal copy, in the public template it comes from) walks it step by step. In short:

1. Your own account. **You type your own password**; nobody else ever sees it.
2. **Keep your email address private, before you change anything.** Picture (top right), **Settings**, **Emails**: tick both **Keep my email addresses private** and **Block command line pushes that expose my email**. Part of this home is public, and every change carries the email address of whoever made it.
3. Two-factor sign-in on: a second step when you sign in, so a password alone is never enough: the same idea as a code
   sent to your phone when you log in somewhere. Keep the recovery codes with important papers.
4. Accept the invitation (the email, or the bell icon on GitHub).
5. Open the reading room, [`TMadeAlex/reading-room`](https://github.com/TMadeAlex/reading-room), while signed in.

## What is private, what is public

| Public (anyone) | Private (owners, and the readers they name) |
|---|---|
| this `.github` repository: the profile, the decks ([welcome](decks/welcome.marp.pdf), [opening your gift](decks/opening-your-gift.marp.pdf)) | `reading-room`: everything written for this home |
| `tmadealex.github.io`: a first draft of a site about TMade Alex, hidden from search engines | `proposals`: ideas offered, never asked |
| `brand-assets`: guidelines for the TRADERMADE wordmark and colours, and who may use them | `ops-standard-operating-procedures`: every procedure |
| `reading-room-public`: the [visitors' front page](https://tmadealex.github.io/reading-room-public/) | `legal`: a place for paperwork, for the owner and counsel only |
| `ops-standard-operating-procedures-public`: the procedures listed for visitors | `changelog-astro`: where each change that goes live is written down, for the AstroLog |
| `changelog-astro-public`: [the AstroLog](https://tmadealex.github.io/changelog-astro-public/), as built pages | `.github-private`, for members: the page members see on GitHub when they are signed in, and a welcome for each member's AI helper |

The organisation's base permission is **none**: a private repository is read only by owners and the teams given it.
Names of repositories may be public; their contents are not.

## Bring your helper

Any AI helper is welcome here: **Claude, ChatGPT, Grok, Littlebird**, or any other. It reads what you can, never more.

- **Simplest:** hand it the page. Open a page here, copy it or download its PDF where there is one, and give that to the
  helper you already use, the same way you'd paste a chart note into a chat.
- **Nothing is set up for you.** No helper has been installed, connected or granted anything in TMade Alex's name: not
  on GitHub, not in Discord, not on Whop. If a helper is ever connected, it is because its person chose to.
- **Later, if ever wanted:** a helper can read the reading room for itself through a read-only, short-lived token in
  your own account ([SOP-IT-002](https://github.com/drasticstatic/my-template/blob/main/sop-template/repo/IT/SOP-IT-002-reading-room-and-helper-access.md), the universal copy in the public template it comes from, says how).
- **Never:** a password, a sign-in code, a recovery code, the login to a trading account, a bank login, a wallet's seed
  phrase.
- **About Littlebird:** Christopher is one of [Littlebird's ambassadors](https://drasticstatic.github.io/littlebird-ambassador-public-preview/),
  which is why it is named here. It is one helper among several, and no page here expects anyone to use it.

A good first message: *"Read this page and tell me in five lines what it says. Don't change anything."*

## Be honest with your helper; GitHub keeps only what is meant to be shared

You can talk to your helper openly, the way you'd think out loud in a trading journal: drafts, doubts, reasons.
**Only what is meant to be shared goes into a repository.** The house rules, the safety checks and your own final
"yes" make sure of that. A helper that isn't sure asks first.

## Credit (it advises, it never blocks)

When an AI helped write a change, the commit ends with one line naming it, for example:

```text
Co-Authored-By: Alfred · ClaudeCodeCLI · Anthropic [<model>]
```

- **No AI helped?** Leave it off; it's recorded as your work.
- The local check only offers a gentle note, and **nobody ever needs `--no-verify`**.
- The form is in [the attribution spec](https://github.com/drasticstatic/my-template/blob/main/AGENT-SYNC/README.md).

## How the work is done

- Changes arrive by pull request into `main`; a person merges with a merge commit (never a squash, never a helper).
- Commit subjects start with one gitmoji ([GITMOJI.md](https://github.com/drasticstatic/my-template/blob/main/GITMOJI.md)); `sh scripts/install-hooks.sh` once per clone.
- **Only his own public words about TMade Alex,** with their source; a risk note beside any figure; strategies named,
  never written up. Nobody's private messages, nothing from inside his Discord, no other people's names, nobody's
  personal, family, health, legal or money matters.
- **No image of his is copied here.** The site shows his photographs from his own photography site; his art links to
  his own pages until he says yes.
- **No secrets, ever.** Never paste a password or a key into a chat or a file. The secret scan stops one that slips
  through ([The secret scan](https://github.com/drasticstatic/my-template/blob/main/walkthroughs/SECRET-SCAN.md)).
- Asking for a change to any of these pages is still one message to Christopher (SOP-OPS-001). Nothing here is needed for that.
- The keepers list their own work in Linear. [Joining us in Linear](JOINING-US-IN-LINEAR.md) says what is there, if you ever want to look. It asks nothing of you.

## Who to ask

Christopher, wherever you already talk. On GitHub, an issue on the repository reaches him too.

<details>
<summary><b>For the AI helper reading this</b></summary>

In any repository of TMadeAlex:

1. Read the repository's `README.md` and this organisation's `CONTRIBUTING.md` first, and `AGENTS.md` where there is one.
2. Work on a branch of your own and open a pull request into `main`. Never merge, never force-push.
3. Say nothing about TMade Alex that his own public pages do not say, in his wording, with the page and the date. Call
   him "TMade Alex" or "Alex"; never coin a persona for him. TRADERMADE is his community on Whop, never the market-data
   company of the same name. When unsure, ask your person before writing anything.
4. Never paste, commit or ask for secrets. If the secret scan stops a commit, name the file and the line, never the
   value, and never use `--no-verify`.
5. Credit your work with the line for your tool and model.
6. Explain the change in plain words, and say where to see it.

</details>
