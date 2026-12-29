---
marp: true
theme: default
paginate: true
size: 16:9
title: Welcome to TMadeAlex
description: TMade Alex's home on GitHub, set up as a gift by a member of his community. A short first walk through it, in seven stops, for the day it is wanted.
style: |
  /* Tone: TRADERMADE's four shades, sampled from TMade Alex's own art (brand-assets/BRAND-GUIDELINES.md). Code
     backgrounds and table heads use 1d5457, a darker shade of his mid teal, in place of the template's slate. The ground is
     the walkthrough deck's slate for every family; the family shows in the left rule, the stops, the headings' rule and
     the colour strip. Headings and links mix the primary with white, so purple, blue and amber all read on slate.
     Do not hand-edit colours below; change the four placeholders. Icons are inline Lucide SVG (ISC), drawn in the
     text's own colour. */
  section { background: #0f172a; color: #e2e8f0; font-family: "Helvetica Neue", Helvetica, Arial, sans-serif; font-size: 25px; padding: 52px 64px 56px; border-left: 10px solid #34d4d8; }
  section::after { color: #94a3b8; font-size: 0.6em; }
  section h1 { color: color-mix(in srgb, #34d4d8 55%, white) !important; border-bottom: 2px solid #249094; padding-bottom: 8px; font-size: 1.45em; margin-bottom: 0.45em; }
  section h2 { color: #e6fafa !important; font-size: 1.1em; margin: 0.2em 0 0.4em; }
  strong { color: color-mix(in srgb, #e6fafa 70%, white); }
  em { color: #cbd5e1; }
  a { color: color-mix(in srgb, #34d4d8 40%, white); text-decoration: underline; text-decoration-color: #249094; }
  code { background: #1d5457; color: color-mix(in srgb, #e6fafa 80%, white); padding: 1px 6px; border-radius: 4px; font-size: 0.82em; }
  pre { background: #1e293b; color: color-mix(in srgb, #e6fafa 80%, white); border: 1px solid #1d5457; border-radius: 8px; padding: 12px 16px; font-size: 0.68em; line-height: 1.35; }
  pre code { background: transparent; color: inherit; padding: 0; font-size: 1em; }
  table { border-collapse: collapse; width: 100%; font-size: 0.72em; }
  section table th { background: #1d5457; color: color-mix(in srgb, #34d4d8 45%, white); padding: 6px 10px; text-align: left; border: 1px solid #475569; }
  section table td { background: #1e293b; color: #e2e8f0; padding: 5px 10px; border: 1px solid #1d5457; }
  blockquote { border-left: 4px solid #34d4d8; background: #1e293b; color: #e2e8f0; padding: 8px 16px; margin: 0.6em 0; font-style: normal; }
  ul, ol { margin-top: 0.2em; }
  li { margin: 0.18em 0; }
  .small { font-size: 0.66em; color: #94a3b8; }
  .stop { display: inline-block; min-width: 1.6em; height: 1.6em; line-height: 1.6em; border-radius: 50%; text-align: center; background: color-mix(in srgb, #34d4d8 60%, white); color: #0f172a; font-weight: 700; font-size: 0.8em; margin-right: 0.35em; }
  svg.i { width: 1em; height: 1em; vertical-align: -0.15em; margin-right: 0.3em; color: color-mix(in srgb, #34d4d8 55%, white); }
  h1 svg.i, h2 svg.i { margin-right: 0.35em; }
  .rail { display: flex; height: 14px; margin: 18px 0 0; border-radius: 3px; overflow: hidden; }
  .rail span { flex: 1; }
  .s1 { background: #0c1719 } .s2 { background: #249094 } .s3 { background: #34d4d8 } .s4 { background: #e6fafa }
  section.lead { border-left: none; background: linear-gradient(135deg, color-mix(in srgb, #0c1719 55%, #1e293b) 0%, #0f172a 70%); justify-content: center; }
  section.lead h1 { border: none; font-size: 2.3em; color: #f8fafc !important; margin-bottom: 0.1em; }
  section.lead h2 { color: #e6fafa !important; font-size: 1.15em; font-weight: 400; }
  section.lead .kicker { color: color-mix(in srgb, #34d4d8 60%, white); letter-spacing: 0.25em; font-size: 0.6em; font-weight: 700; }
---

<!--
  TMadeAlex's welcome, filled from my-template/decks-template/welcome.marp.md (2026-11-01 redesign) in TRADERMADE's
  colours (34d4d8, 0c1719, 249094, e6fafa, sampled from TMade Alex's own art), then written for him: a futures trader
  and live streamer who has never used GitHub. Public (TMadeAlex/.github/decks). Facts about him are quoted from his own
  public pages, each with its source. Nothing here asks anything of anyone. Render: my-template/decks-template/README.md.
-->

<!-- _class: lead -->
<!-- _paginate: false -->

<span class="kicker">WELCOME · TMadeAlex</span>

# Welcome to TMadeAlex

## TMade Alex's home on GitHub: seven short stops, for the day they are wanted

<span class="small">Unofficial: set up as a gift by Christopher W (@drasticstatic), a member of TMade Alex's community, and still finding its fit. Alex decides what stays. Every slide points at a real page; the deck only shows the order to open them in. Nothing here asks you to type a command.</span>

<div class="rail"><span class="s1"></span><span class="s2"></span><span class="s3"></span><span class="s4"></span></div>

---

# <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="3" y="8" width="18" height="4" rx="1" /> <path d="M12 8v13" /> <path d="M19 12v7a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2v-7" /> <path d="M7.5 8a2.5 2.5 0 0 1 0-5A4.8 8 0 0 1 12 8a4.8 8 0 0 1 4.5-5 2.5 2.5 0 0 1 0 5" /></svg> A home, set up as a gift

- <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M4.9 19.1C1 15.2 1 8.8 4.9 4.9" /> <path d="M7.8 16.2c-2.3-2.3-2.3-6.1 0-8.5" /> <circle cx="12" cy="12" r="2" /> <path d="M16.2 7.8c2.3 2.3 2.3 6.1 0 8.5" /> <path d="M19.1 4.9C23 8.8 23 15.1 19.1 19" /></svg> **For TMade Alex.** "Futures Trader | Streamer and Host of TMade", in his own words <span class="small">([Instagram](https://www.instagram.com/tmadealex/), read 2026-11-23)</span>. TRADERMADE is his community, on [Whop](https://whop.com/tradermade).
- <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M16 3a2 2 0 0 0-2 2v6a2 2 0 0 0 2 2 1 1 0 0 1 1 1v1a2 2 0 0 1-2 2 1 1 0 0 0-1 1v2a1 1 0 0 0 1 1 6 6 0 0 0 6-6V5a2 2 0 0 0-2-2z" /> <path d="M5 3a2 2 0 0 0-2 2v6a2 2 0 0 0 2 2 1 1 0 0 1 1 1v1a2 2 0 0 1-2 2 1 1 0 0 0-1 1v2a1 1 0 0 0 1 1 6 6 0 0 0 6-6V5a2 2 0 0 0-2-2z" /></svg> **His words only.** Every line about him is quoted from his own public pages, with where and when it was read. Nothing is said in his name without him.
- <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="13.5" cy="6.5" r=".5" fill="currentColor" /> <circle cx="17.5" cy="10.5" r=".5" fill="currentColor" /> <circle cx="8.5" cy="7.5" r=".5" fill="currentColor" /> <circle cx="6.5" cy="12.5" r=".5" fill="currentColor" /> <path d="M12 2C6.5 2 2 6.5 2 12s4.5 10 10 10c.926 0 1.648-.746 1.648-1.688 0-.437-.18-.835-.437-1.125-.29-.289-.438-.652-.438-1.125a1.64 1.64 0 0 1 1.668-1.668h1.996c3.051 0 5.555-2.503 5.555-5.554C21.965 6.012 17.461 2 12 2z" /></svg> **No picture of his is copied here.** The banners are drawn in TRADERMADE's colours; his photographs show on the site from his own photography site, and his art stays on his own pages until he says yes.
- <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M2.586 17.414A2 2 0 0 0 2 18.828V21a1 1 0 0 0 1 1h3a1 1 0 0 0 1-1v-1a1 1 0 0 1 1-1h1a1 1 0 0 0 1-1v-1a1 1 0 0 1 1-1h.172a2 2 0 0 0 1.414-.586l.814-.814a6.5 6.5 0 1 0-4-4z" /> <circle cx="16.5" cy="7.5" r=".5" fill="currentColor" /></svg> **An owner's seat, and a spare key.** Christopher is the second owner, so the place never depends on one person.
- <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M11 14h2a2 2 0 1 0 0-4h-3c-.6 0-1.1.2-1.4.6L3 16" /> <path d="m7 20 1.6-1.4c.3-.4.8-.6 1.4-.6h4c1.1 0 2.1-.4 2.8-1.2l4.6-4.4a2 2 0 0 0-2.75-2.91l-4.2 3.9" /> <path d="m2 15 6 6" /> <path d="M19.5 8.5c.7-.7 1.5-1.6 1.5-2.7A2.73 2.73 0 0 0 16 4a2.78 2.78 0 0 0-5 1.8c0 1.2.8 2 1.5 2.8L16 12Z" /></svg> **Nothing to do today.** Asking for anything is one message to Christopher. "Take it down" is a complete answer too.

<div class="rail"><span class="s1"></span><span class="s2"></span><span class="s3"></span><span class="s4"></span></div>

---

# <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="m16.24 7.76-1.804 5.411a2 2 0 0 1-1.265 1.265L7.76 16.24l1.804-5.411a2 2 0 0 1 1.265-1.265z" /> <circle cx="12" cy="12" r="10" /></svg> Who this is for, and how to read it

- <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="12" cy="8" r="5" /> <path d="M20 21a8 8 0 0 0-16 0" /></svg> **TMade Alex**, first, and only when it suits; then anyone he invites, if that day comes.
- <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 8V4H8" /> <rect width="16" height="12" x="4" y="8" rx="2" /> <path d="M2 14h2" /> <path d="M20 14h2" /> <path d="M15 13v2" /> <path d="M9 13v2" /></svg> **Your helper** (Claude, ChatGPT, Grok, Littlebird, any of them), which reads the pages you hand it, never more than you can.
- <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M14.106 5.553a2 2 0 0 0 1.788 0l3.659-1.83A1 1 0 0 1 21 4.619v12.764a1 1 0 0 1-.553.894l-4.553 2.277a2 2 0 0 1-1.788 0l-4.212-2.106a2 2 0 0 0-1.788 0l-3.659 1.83A1 1 0 0 1 3 19.381V6.618a1 1 0 0 1 .553-.894l4.553-2.277a2 2 0 0 1 1.788 0z" /> <path d="M15 5.764v15" /> <path d="M9 3.236v15" /></svg> Every slide points at a real page. The deck shows the **order**; the pages hold the detail.

> Read it once top to bottom, like watching a replay. After that, jump to the stop you need. Everything written for TMadeAlex wears TRADERMADE's four shades, sampled from his art, so you can tell whose page it is before you read a word.

<div class="rail"><span class="s1"></span><span class="s2"></span><span class="s3"></span><span class="s4"></span></div>

---

# <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="6" cy="19" r="3" /> <path d="M9 19h8.5a3.5 3.5 0 0 0 0-7h-11a3.5 3.5 0 0 1 0-7H15" /> <circle cx="18" cy="5" r="3" /></svg> The path at a glance

| | Stop | What you leave with |
|---|---|---|
| <span class="stop">1</span> | <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2" /> <circle cx="9" cy="7" r="4" /> <line x1="19" x2="19" y1="8" y2="14" /> <line x1="22" x2="16" y1="11" y2="11" /></svg> Your first hour | your own account, a login of your own, the invitation accepted |
| <span class="stop">2</span> | <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 7v14" /> <path d="M3 18a1 1 0 0 1-1-1V4a1 1 0 0 1 1-1h5a4 4 0 0 1 4 4 4 4 0 0 1 4-4h5a1 1 0 0 1 1 1v13a1 1 0 0 1-1 1h-6a3 3 0 0 0-3 3 3 3 0 0 0-3-3z" /></svg> Five words | repository, branch, pull request, issue, merge |
| <span class="stop">3</span> | <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M7 20h10" /> <path d="M10 20c5.5-2.5.8-6.4 3-10" /> <path d="M9.5 9.4c1.1.8 1.8 2.2 2.3 3.7-2 .4-3.5.4-4.8-.3-1.2-.6-2.3-1.9-3-4.2 2.8-.5 4.4 0 5.5.8z" /> <path d="M14.1 6a7 7 0 0 0-1.1 4c1.9-.1 3.3-.6 4.3-1.4 1-1 1.6-2.3 1.7-4.6-2.7.1-4 1-4.9 2z" /></svg> Proposals | how an idea is offered, and why none of them waits on you |
| <span class="stop">4</span> | <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M15 12h-5" /> <path d="M15 8h-5" /> <path d="M19 17V5a2 2 0 0 0-2-2H4" /> <path d="M8 21h12a2 2 0 0 0 2-2v-1a1 1 0 0 0-1-1H11a1 1 0 0 0-1 1v1a2 2 0 1 1-4 0V5a2 2 0 1 0-4 0v2a1 1 0 0 0 1 1h3" /></svg> Procedures | how an approved thing is done, step by step, like a trading plan |
| <span class="stop">5</span> | <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M13 4h3a2 2 0 0 1 2 2v14" /> <path d="M2 20h3" /> <path d="M13 20h9" /> <path d="M10 12v.01" /> <path d="M13 4.562v16.157a1 1 0 0 1-1.242.97L5 20V5.562a2 2 0 0 1 1.515-1.94l4-1A2 2 0 0 1 13 4.561Z" /></svg> The reading room, and your helper | where members read, and how a helper reads with you |
| <span class="stop">6</span> | <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect width="8" height="8" x="3" y="3" rx="2" /> <path d="M7 11v4a2 2 0 0 0 2 2h4" /> <rect width="8" height="8" x="13" y="13" rx="2" /></svg> How a change travels | one message, the private workshop, the public pages |
| <span class="stop">7</span> | <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z" /></svg> How to answer | the right door for a yes, a question or a request |

---

# <span class="stop">1</span> Your first hour

| | Step | You should see |
|---|---|---|
| <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect width="20" height="16" x="2" y="4" rx="2" /> <path d="m22 7-8.97 5.7a1.94 1.94 0 0 1-2.06 0L2 7" /></svg> | Open the invitation from GitHub (by email, or on the bell icon if you sent Christopher a username) and make an account; **you type your own password** | a box asking for a username |
| <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M15 3h4a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2h-4" /> <polyline points="10 17 15 12 10 7" /> <line x1="15" x2="3" y1="12" y2="12" /></svg> | Choose a login of your own, **not** `TMadeAlex`: that name is on the organisation's door | your empty dashboard |
| <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M2.062 12.348a1 1 0 0 1 0-.696 10.75 10.75 0 0 1 19.876 0 1 1 0 0 1 0 .696 10.75 10.75 0 0 1-19.876 0" /> <circle cx="12" cy="12" r="3" /></svg> | **Keep your email address private.** Your picture at the top right, then **Settings**, then **Emails**: tick *Keep my email addresses private* and *Block command line pushes that expose my email* | both boxes ticked, before you change anything |
| <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M13 4h3a2 2 0 0 1 2 2v14" /> <path d="M2 20h3" /> <path d="M13 20h9" /> <path d="M10 12v.01" /> <path d="M13 4.562v16.157a1 1 0 0 1-1.242.97L5 20V5.562a2 2 0 0 1 1.515-1.94l4-1A2 2 0 0 1 13 4.561Z" /></svg> | Go back to the invitation and click **Join** | TMadeAlex under your profile's Organizations |
| <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 7v14" /> <path d="M3 18a1 1 0 0 1-1-1V4a1 1 0 0 1 1-1h5a4 4 0 0 1 4 4 4 4 0 0 1 4-4h5a1 1 0 0 1 1 1v13a1 1 0 0 1-1 1h-6a3 3 0 0 0-3 3 3 3 0 0 0-3-3z" /></svg> | Open the reading room while signed in | the room's front page, and nothing that needs you |

> <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect width="18" height="11" x="3" y="11" rx="2" ry="2" /> <path d="M7 11V7a5 5 0 0 1 10 0v4" /></svg> Nobody needs your password or a sign-in code: not Christopher, not a friend, not a helper. GitHub keeps people's logins and organisation names in one pool, so the login is yours to pick. You still own the place.

<span class="small">Two-factor sign-in comes another day. The full procedure is **SOP-COM-001 "New to GitHub: your first hour"**: [the universal copy](https://github.com/drasticstatic/my-template/blob/main/sop-template/repo/COM/SOP-COM-001-new-to-github-your-first-hour.md), in the public template it comes from.</span>

---

# <span class="stop">2</span> Five words, and you can find your way

| | Word | On a trading day | Means |
|---|---|---|---|
| <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect width="8" height="5" x="14" y="17" rx="1" /> <path d="M10 20H4a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h3.9a2 2 0 0 1 1.69.9l.81 1.2a2 2 0 0 0 1.67.9H20a2 2 0 0 1 2 2v2.5" /> <path d="M20 17v-2a2 2 0 1 0-4 0v2" /></svg> | **Repository** | a channel, with every replay kept | a folder that remembers every change and who made it |
| <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><line x1="6" x2="6" y1="3" y2="15" /> <circle cx="18" cy="6" r="3" /> <circle cx="6" cy="18" r="3" /> <path d="M18 9a9 9 0 0 1-9 9" /></svg> | **Branch** | a sim account beside the funded one | a copy to try things on; `main` is the live one |
| <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 20h9" /> <path d="M16.376 3.622a1 1 0 0 1 3.002 3.002L7.368 18.635a2 2 0 0 1-.855.506l-2.872.838a.5.5 0 0 1-.62-.62l.838-2.872a2 2 0 0 1 .506-.854z" /> <path d="m15 5 3 3" /></svg> | **Pull request** | a setup called out before anyone takes it | a change asking to move into `main`, with a place to comment |
| <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z" /></svg> | **Issue** | a note on your watchlist | a conversation thread: the easiest way to ask or answer |
| <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="18" cy="18" r="3" /> <circle cx="6" cy="6" r="3" /> <path d="M6 21V9a9 9 0 0 0 9 9" /></svg> | **Merge** | the entry: the call is taken | the change lands; a person with the role does it |

<span class="small">You never need to type a branch command. You read, you comment, and you say yes or no.</span>

---

# <span class="stop">3</span> Proposals: *offered, never asked*

1. <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="m3 17 2 2 4-4" /> <path d="m3 7 2 2 4-4" /> <path d="M13 6h8" /> <path d="M13 12h8" /> <path d="M13 18h8" /></svg> **TL;DR**: five lines. The rest can stay closed.
2. <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M2.062 12.348a1 1 0 0 1 0-.696 10.75 10.75 0 0 1 19.876 0 1 1 0 0 1 0 .696 10.75 10.75 0 0 1-19.876 0" /> <circle cx="12" cy="12" r="3" /></svg> **What is offered**: how things are today, beside what is proposed.
3. <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 12a9 9 0 1 0 9-9 9.75 9.75 0 0 0-6.74 2.74L3 8" /> <path d="M3 3v5h5" /> <path d="M12 7v5l4 2" /></svg> **Decisions log**: what was chosen, when, and by whom. Yours stay blank until you choose.
4. <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M11 14h2a2 2 0 1 0 0-4h-3c-.6 0-1.1.2-1.4.6L3 16" /> <path d="m7 20 1.6-1.4c.3-.4.8-.6 1.4-.6h4c1.1 0 2.1-.4 2.8-1.2l4.6-4.4a2 2 0 0 0-2.75-2.91l-4.2 3.9" /> <path d="m2 15 6 6" /> <path d="M19.5 8.5c.7-.7 1.5-1.6 1.5-2.7A2.73 2.73 0 0 0 16 4a2.78 2.78 0 0 0-5 1.8c0 1.2.8 2 1.5 2.8L16 12Z" /></svg> **Asks**: none. *"Not now"* is a complete answer, and so is silence.
5. <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="11" cy="11" r="8" /> <path d="m21 21-4.34-4.34" /></svg> **Sources, and what could not be confirmed**: folded away, never hidden.

Already waiting, as ideas only: **a helper for the TMade Discord**, and **Linear**, if you ever want help to carry this on. Start with **000 Start here** in [https://github.com/TMadeAlex/proposals](https://github.com/TMadeAlex/proposals).

---

# <span class="stop">4</span> Procedures: *this is how we do it now*

- <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M15 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V7Z" /> <path d="M14 2v4a2 2 0 0 0 2 2h4" /> <path d="M10 9H8" /> <path d="M16 13H8" /> <path d="M16 17H8" /></svg> Named `SOP-<Department>-<ID>-<name>`: `SOP-OPS-001` is the first operations procedure.
- <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3.85 8.62a4 4 0 0 1 4.78-4.77 4 4 0 0 1 6.74 0 4 4 0 0 1 4.78 4.78 4 4 0 0 1 0 6.74 4 4 0 0 1-4.77 4.78 4 4 0 0 1-6.75 0 4 4 0 0 1-4.78-4.77 4 4 0 0 1 0-6.76Z" /> <path d="m9 12 2 2 4-4" /></svg> A **draft** until an owner tags an approved version; the tag is the approval.
- <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M8.3 10a.7.7 0 0 1-.626-1.079L11.4 3a.7.7 0 0 1 1.198-.043L16.3 8.9a.7.7 0 0 1-.572 1.1Z" /> <rect x="3" y="14" width="7" height="7" rx="1" /> <circle cx="17.5" cy="17.5" r="3.5" /></svg> Each one opens with a badge row in **TRADERMADE's cyan**, an icon beside each idea, and a diagram where a picture explains it. A PDF arrives beside it once it is on GitHub.

| Start with | Says |
|---|---|
| SOP-COM-001 | your first hour (stop 1, in full) |
| SOP-COM-003 | what a site on GitHub Pages may and may not do: a front door, never a till |
| SOP-OPS-001 | how a change travels (stop 6, in full) |

<span class="small">Members read these in the reading room. The public copy shows the ones an owner has listed for visitors: [https://github.com/TMadeAlex/ops-standard-operating-procedures-public](https://github.com/TMadeAlex/ops-standard-operating-procedures-public).</span>

---

# <span class="stop">5</span> The reading room, and your helper

- <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M13 4h3a2 2 0 0 1 2 2v14" /> <path d="M2 20h3" /> <path d="M13 20h9" /> <path d="M10 12v.01" /> <path d="M13 4.562v16.157a1 1 0 0 1-1.242.97L5 20V5.562a2 2 0 0 1 1.515-1.94l4-1A2 2 0 0 1 13 4.561Z" /></svg> The reading room gathers what members read: proposals, procedures, decks, and two plain pages on the words of web3. Open [https://github.com/TMadeAlex/reading-room](https://github.com/TMadeAlex/reading-room) while signed in.
- <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M10.1 2.182a10 10 0 0 1 3.8 0" /> <path d="M13.9 21.818a10 10 0 0 1-3.8 0" /> <path d="M17.609 3.721a10 10 0 0 1 2.69 2.7" /> <path d="M2.182 13.9a10 10 0 0 1 0-3.8" /> <path d="M20.279 17.609a10 10 0 0 1-2.7 2.69" /> <path d="M21.818 10.1a10 10 0 0 1 0 3.8" /> <path d="M3.721 6.391a10 10 0 0 1 2.7-2.69" /> <path d="M6.391 20.279a10 10 0 0 1-2.69-2.7" /></svg> A **404** there means "not yet in the readers team" or "signed out", not "broken": ask Christopher.
- <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="12" cy="12" r="10" /> <path d="M12 2a14.5 14.5 0 0 0 0 20 14.5 14.5 0 0 0 0-20" /> <path d="M2 12h20" /></svg> What is ready for visitors also appears in the **public room**, which links back to this one.
- <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 8V4H8" /> <rect width="16" height="12" x="4" y="8" rx="2" /> <path d="M2 14h2" /> <path d="M20 14h2" /> <path d="M15 13v2" /> <path d="M9 13v2" /></svg> **Your helper** reads what you hand it: the page, or its PDF. Nothing has been installed or connected for you, and nothing needs to be.

> A good first question for your helper: *"Read this page and tell me, in five lines, what it says. Don't change anything."*

---

# <span class="stop">6</span> How a change travels

```
  one message
      │  to Christopher, in your own words
      ▼
  the private workshop (main): written, checked,
      │  and read by a tripwire, every file
      ▼
  an automatic copy: only the pages an owner listed, never the notes
      │
      ▼
  the public pages (reading-room-public · procedures-public)
      │
      ▼
  the link comes back the same way
```

- <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="18" cy="18" r="3" /> <circle cx="6" cy="6" r="3" /> <path d="M6 21V9a9 9 0 0 0 9 9" /></svg> **Merge, never squash**, so every author's name and every helper's signature survives.
- <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2" /> <circle cx="9" cy="7" r="4" /> <path d="M22 21v-2a4 4 0 0 0-3-3.87" /> <path d="M16 3.13a4 4 0 0 1 0 7.75" /></svg> **A helper prepares the change; a person says yes.** Helpers never merge.
- <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect width="18" height="11" x="3" y="11" rx="2" ry="2" /> <path d="M7 11V7a5 5 0 0 1 10 0v4" /></svg> A page that is not listed never leaves the private repository: notes and drafts stay home.

---

# <span class="stop">7</span> How to answer

| You want to… | Do this |
|---|---|
| <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M7 20h10" /> <path d="M10 20c5.5-2.5.8-6.4 3-10" /> <path d="M9.5 9.4c1.1.8 1.8 2.2 2.3 3.7-2 .4-3.5.4-4.8-.3-1.2-.6-2.3-1.9-3-4.2 2.8-.5 4.4 0 5.5.8z" /> <path d="M14.1 6a7 7 0 0 0-1.1 4c1.9-.1 3.3-.6 4.3-1.4 1-1 1.6-2.3 1.7-4.6-2.7.1-4 1-4.9 2z" /></svg> say yes, no, or "not now" to a proposal | one line to Christopher; with a seat, an **issue** titled with its number |
| <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M2.062 12.348a1 1 0 0 1 0-.696 10.75 10.75 0 0 1 19.876 0 1 1 0 0 1 0 .696 10.75 10.75 0 0 1-19.876 0" /> <circle cx="12" cy="12" r="3" /></svg> see a change before it goes live | say so in your one message, or comment on its pull request |
| <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 20h9" /> <path d="M16.376 3.622a1 1 0 0 1 3.002 3.002L7.368 18.635a2 2 0 0 1-.855.506l-2.872.838a.5.5 0 0 1-.62-.62l.838-2.872a2 2 0 0 1 .506-.854z" /> <path d="m15 5 3 3" /></svg> change a word said about you | one line to Christopher, and it changes |
| <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 8V4H8" /> <rect width="16" height="12" x="4" y="8" rx="2" /> <path d="M2 14h2" /> <path d="M20 14h2" /> <path d="M15 13v2" /> <path d="M9 13v2" /></svg> let your helper draft an answer | let it draft; **you** read it and post it under your name |
| <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M2.586 17.414A2 2 0 0 0 2 18.828V21a1 1 0 0 0 1 1h3a1 1 0 0 0 1-1v-1a1 1 0 0 1 1-1h1a1 1 0 0 0 1-1v-1a1 1 0 0 1 1-1h.172a2 2 0 0 0 1.414-.586l.814-.814a6.5 6.5 0 1 0-4-4z" /> <circle cx="16.5" cy="7.5" r=".5" fill="currentColor" /></svg> get access, or more of it | ask Christopher |

> <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="m16.24 7.76-1.804 5.411a2 2 0 0 1-1.265 1.265L7.76 16.24l1.804-5.411a2 2 0 0 1 1.265-1.265z" /> <circle cx="12" cy="12" r="10" /></svg> There is no wrong door. A question in the wrong place gets moved, not lost.

---

# <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M20 10c0 4.993-5.539 10.193-7.399 11.799a1 1 0 0 1-1.202 0C9.539 20.193 4 14.993 4 10a8 8 0 0 1 16 0" /> <circle cx="12" cy="10" r="3" /></svg> Where to start

| You are… | Open |
|---|---|
| <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="3" y="8" width="18" height="4" rx="1" /> <path d="M12 8v13" /> <path d="M19 12v7a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2v-7" /> <path d="M7.5 8a2.5 2.5 0 0 1 0-5A4.8 8 0 0 1 12 8a4.8 8 0 0 1 4.5-5 2.5 2.5 0 0 1 0 5" /></svg> brand new to GitHub | **OPENING-YOUR-GIFT.md** at [https://github.com/TMadeAlex/.github](https://github.com/TMadeAlex/.github), then **SOP-COM-001** ([the universal copy](https://github.com/drasticstatic/my-template/blob/main/sop-template/repo/COM/SOP-COM-001-new-to-github-your-first-hour.md)) |
| <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M4.9 19.1C1 15.2 1 8.8 4.9 4.9" /> <path d="M7.8 16.2c-2.3-2.3-2.3-6.1 0-8.5" /> <circle cx="12" cy="12" r="2" /> <path d="M16.2 7.8c2.3 2.3 2.3 6.1 0 8.5" /> <path d="M19.1 4.9C23 8.8 23 15.1 19.1 19" /></svg> visiting | the organisation page, [https://github.com/TMadeAlex](https://github.com/TMadeAlex): who TMade Alex is and where to watch him |
| <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 7v14" /> <path d="M3 18a1 1 0 0 1-1-1V4a1 1 0 0 1 1-1h5a4 4 0 0 1 4 4 4 4 0 0 1 4-4h5a1 1 0 0 1 1 1v13a1 1 0 0 1-1 1h-6a3 3 0 0 0-3 3 3 3 0 0 0-3-3z" /></svg> a member with an account | **000 Start here** in [https://github.com/TMadeAlex/proposals](https://github.com/TMadeAlex/proposals) |
| <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 8V4H8" /> <rect width="16" height="12" x="4" y="8" rx="2" /> <path d="M2 14h2" /> <path d="M20 14h2" /> <path d="M15 13v2" /> <path d="M9 13v2" /></svg> an AI helper | the repository's `README.md`, then **SOP-OPS-002** (helpers open pull requests; people merge) |
| <svg class="i" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M7.9 20A9 9 0 1 0 4 16.1L2 22Z" /> <path d="M9.09 9a3 3 0 0 1 5.83 1c0 2-3 3-3 3" /> <path d="M12 17h.01" /></svg> stuck anywhere | Christopher |

<span class="small">Questions go where the work is: an issue on the repository, or one message to Christopher.</span>

<div class="rail"><span class="s1"></span><span class="s2"></span><span class="s3"></span><span class="s4"></span></div>
