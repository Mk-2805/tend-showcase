# Tend

**A shared care journal for brothers and sisters looking after a parent.**

Families usually run a parent's care through a group chat, and the important things get lost: who gave the tablets, when the appointment is, how Mum seemed this week. The care apps that exist are built for care agencies and feel clinical. Tend gives the family one calm, shared timeline instead.

> **Source code is private.** This is an early-stage product. If you're hiring and want to look at the code, [contact me](https://github.com/Mk-2805) and I'll give you read access.

<p>
  <img src="screenshots/01-home.png" width="260" alt="Home: the next dose to give, and the family's journal for today">
  <img src="screenshots/03-already-given.png" width="260" alt="Already given: Tend stops a second dose and says who gave the first">
  <img src="screenshots/06-synced.png" width="260" alt="A sibling's visit appears on another phone by itself">
</p>

## At a glance

| | |
|---|---|
| **Phone app** | React Native with Expo, in TypeScript, for iPhone and Android from one codebase |
| **API** | Hono on Node, with a SQLite database |
| **Shared code** | One package with the data model and every rule (double-dose check, timeline, 30-day patterns), used by both the app and the server |
| **Tests** | 32 tests across the shared rules and the API |
| **Status** | Working app with email sign-in, invites and a shared journal, tested end to end in the iPhone simulator with three accounts. Not yet released: real email sending and hosting come next. |

## What it does

- **Today at a glance:** the next dose to give, with one tap to mark it given, and the family's journal by day.
- **Nobody doubles a dose:** if someone already gave a dose, Tend says who and when before anyone logs another.
- **Notes with tags:** "Confused", "Poor sleep", "Good day" and more, plus a way to flag a worrying moment.
- **Spot changes early:** the last 30 days show how many days each tag came up, week by week, so the family can give the GP dates, not guesses.
- **"I'm with Mum":** log a visit in one tap and see which days nobody visited.
- **Family, not admin:** sign in with an email link (no password), invite siblings with a link pasted into the existing group chat, and see everyone's entries under their names.

<p>
  <img src="screenshots/02-welcome.png" width="200" alt="Welcome page: Look after Mum together">
  <img src="screenshots/04-join.png" width="200" alt="Joining from a sibling's invite">
  <img src="screenshots/05-last-30-days.png" width="200" alt="Last 30 days: days per tag, by week">
  <img src="screenshots/08-visit.png" width="200" alt="I'm with Mum: log a visit, see the week's visits">
</p>

## How it's built

- **One set of rules, used twice.** Every change ("Sara gave Amlodipine at 8:05am") goes through the same function on the phone and on the server, so they can't disagree about what's allowed.
- **Works offline.** Changes show on your phone at once and wait in a queue until there's signal. Each has its own id, so a retry is never counted twice. In testing, a note written while the server was down arrived seven seconds after it came back.
- **Private by design.** The family sees your name, never your email. Sign-in links, codes, sessions and invites are stored only as hashes. Sign-in links work once, for 15 minutes, with limits on wrong guesses and repeat requests.
- **Nothing lost.** A journal started on the phone before accounts existed is uploaded to your account the first time you sign in.

## Product decisions

- **Phone first.** Most logging happens at the parent's house, so Tend is a phone app. Expo means families with a mix of iPhones and Android phones are all covered.
- **Email links, not passwords.** Many of the people using this are busy, stressed and not technical. A link works the same on every phone.
- **Counts, not diagnoses.** The 30-day view counts what the family wrote down. It never interprets it or gives medical advice.

## Design

I explored three full directions for the app (Kitchen Noticeboard, Calm Journal and Family Thread, seven screens each) and built a fourth that mixes the best of two: **Calm Journal's** quiet look with **Family Thread's** chat-like quick logging and paste-ready invites. The first-run welcome follows the same pattern as my DishDate app: four short pages that sell the app, ending with the notifications question.

<img src="screenshots/07-sign-in.png" width="200" alt="Sign in with an email link">

---

© 2026 Mk-2805. All rights reserved. See [LICENSE](LICENSE).
