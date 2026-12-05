# Tend

**A shared care journal for brothers and sisters looking after a parent.**

> **Source code is private.** This repo shows the product: the problem, the decisions behind it and the full [product spec](docs/product-spec.md) I work from. If you're hiring and want to see the code too, [get in touch](https://github.com/Mk-2805) and I'll give you read access.

<p>
  <img src="screenshots/01-home.png" width="260" alt="Home: the next dose to give, and the family's journal for today">
  <img src="screenshots/03-already-given.png" width="260" alt="Already given: Tend stops a second dose and says who gave the first">
  <img src="screenshots/06-synced.png" width="260" alt="A sibling's visit appears on another phone by itself">
</p>

## The problem

Families run a parent's care through a group chat. "I gave the 8am tablets" and "the GP moved the appointment to Thursday" scroll away under photos and "ok"s. Nobody can answer "has she had her tablets today?" without asking. A worrying pattern, like three confused days in a week, is invisible because the notes are spread across a fortnight of chat.

The care apps that exist are built for care agencies: shift rotas, compliance and care-plan forms. They read like a hospital chart.

**Who it's for:** a parent's care circle, usually 2 to 5 people. The sibling who lives nearby needs to log things in seconds. The one far away needs to know how Mum is without phoning three people. A neighbour or grandchild might add a visit but shouldn't touch medicines.

**What it is not:** a medical device. It never gives dosage advice and doesn't replace the GP or the pharmacy.

## What success looks like

| Moment | Target |
| --- | --- |
| Joining | A sibling goes from tapping the invite in the group chat to seeing Mum's journal in under 2 minutes, with no password |
| Opening the app | Anyone knows what happened today and what's next in under 10 seconds |
| Medicines | Nobody gives a dose twice or misses one because they didn't know |
| No signal at Mum's | Anything logged offline reaches the family once the phone is back online, and never twice |

**Not tested with families yet.** The biggest risk is getting the *whole* family to switch: if one sibling keeps posting in the group chat, the journal has gaps. That's the first thing to learn.

## What I built, and what I left out

**Built:** a four-page welcome; sign-in by email link; setting up Mum's journal; inviting family; joining from an invite; the home screen with the next dose and the journal by day; notes with tags; medicines with the double-dose check; logging a visit; a 30-day view; and a shared journal that syncs between phones and works offline.

**Left out of the first version, on purpose:**

- **Appointments and the one-page summary for the GP.** Both are designed; they come next, after the daily logging is right.
- **Missed-dose reminders.** Who should get them (everyone, or whoever is "on duty") is still an open decision.
- **The Helper role.** Everyone who joins is Family for now, though the server already blocks helpers from changing medicines.

## Key decisions

- **Phone first, iPhone and Android together.** Most logging happens at the parent's house, and families usually have a mix of phones, so one Expo codebase covers both.
- **Email links, not passwords.** Many of the people using this are busy, stressed and not technical. A link works the same on every phone, with a 6-digit code for when the email is read on another device.
- **Meet the family where they already are.** The invite is a ready-made message to paste into the existing group chat, not a form to fill in.
- **Stop the double dose before it happens.** If someone already gave a dose, Tend says who and when before anyone can log another.
- **Counts, not diagnoses.** The 30-day view counts the days each tag came up, so the family can give the GP dates, not guesses. It never interprets them or gives medical advice.
- **Private by design.** The family sees your name, never your email. Health notes are "special category" data under UK GDPR, so consent, storage and deletion are designed in from the start.
- **No made-up proof.** The website landing page I designed shows no testimonials or user numbers, because there are no users yet. Anything that depends on an open decision, like pricing, is a bracketed placeholder.

<p>
  <img src="screenshots/02-welcome.png" width="200" alt="Welcome page: Look after Mum together">
  <img src="screenshots/04-join.png" width="200" alt="Joining from a sibling's invite">
  <img src="screenshots/05-last-30-days.png" width="200" alt="Last 30 days: days per tag, by week">
  <img src="screenshots/08-visit.png" width="200" alt="I'm with Mum: log a visit, see the week's visits">
</p>

## Results so far

- **Tested end to end** in the iPhone simulator with three accounts (Sara, Imran and Jo looking after Mum).
- **A sibling's visit appeared on another phone within 25 seconds** without touching it.
- **A note written while the server was down arrived 7 seconds after it came back.**
- **32 automated tests** across the shared rules and the server.

## Design

I explored three full directions, seven screens each: Kitchen Noticeboard, Calm Journal and Family Thread. Then I built a fourth that takes the best of two: **Calm Journal's** quiet look with **Family Thread's** chat-like quick logging and paste-ready invites. The 30-day view uses Family Thread's weekly bars, because they make tags easy to compare. The first-run welcome follows the same pattern as my DishDate app: four short pages that sell the app, ending with the notifications question.

<img src="screenshots/07-sign-in.png" width="200" alt="Sign in with an email link">

## Open questions and what's next

1. **Release:** choose an email provider and host the server, so invites and sign-in work outside the developer's machine.
2. **Appointments** and the **summary for the GP**.
3. **Try it on real phones,** including Android.

**Decisions still open**

- [ ] Missed-dose reminders: everyone, or only whoever is "on duty" that day.
- [ ] Money: free, or free for one parent with a paid tier for extras.
- [ ] How the parent is involved. The notes are about them, often without them seeing, which needs a clear answer before launch.

## How it's built

- **Phone app:** React Native with Expo, in TypeScript.
- **API:** Hono on Node, with a SQLite database.
- **One set of rules, used twice.** Every change ("Sara gave Amlodipine at 8:05am") goes through the same function on the phone and on the server, so they can't disagree about what's allowed.
- **Offline queue.** Changes show at once and wait until there's signal. Each has its own id, so a retry is never counted twice.
- **Sign-in links, codes, sessions and invites are stored only as hashes.** Links work once, for 15 minutes, with limits on wrong guesses and repeat requests.

---

© 2026 Mk-2805. All rights reserved. See [LICENSE](LICENSE).
