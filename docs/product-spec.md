# Tend: product spec

*This is the working spec I keep while building Tend. It is shared as written, open decisions and known issues included. Last updated 5 December 2026. Screenshots of the built app are in the [README](../README.md).*

## Overview

Tend is one shared timeline for brothers and sisters looking after a parent. Everyone sees the same record of medicines given, doctor's appointments, who visited, and how Mum or Dad seemed that day. It's a phone app for iPhone and Android.

**The problem.** Families run care through a group chat. Important facts ("I gave the 8am tablets", "the GP moved the appointment to Thursday", "Dad didn't recognise me for a minute") scroll away under photos and "ok"s. Nobody can answer "has she had her tablets today?" without asking. A worrying pattern, such as three confused days in a week, is invisible because the notes are spread across a fortnight of chat.

**Why not an existing app.** The care apps that exist are mostly built for care agencies: shift rotas, carer compliance, care-plan forms. They read like a hospital chart. Families need something that feels like their group chat, but keeps the facts in order.

**What Tend is not.** It is not a medical device, it does not give dosage advice, and it does not replace the GP, the care agency or the pharmacy's records.

Status on 5 December 2026: the phone app runs in the iPhone simulator with email-link sign-in, invites and a shared family journal that works offline. Not yet released: it needs an email provider and a hosted server.

## What's built (5 December 2026)

The first version of the phone app is built with Expo, so one codebase covers iPhone and Android. It runs in the iPhone simulator. Journals are shared through a small server, so every phone in the family sees the same journal, and it keeps working offline.

| Screen | Built | Notes |
| --- | --- | --- |
| D0 Welcome (4 pages) | Yes | Skip, page dots, asks to turn on notifications on the last page |
| Sign in | Yes | Email link, or the 6-digit code from the same email |
| D1 Set up | Yes | Also asks for your name, which the design missed (needed for "Sara · 8:05am") |
| D2 Invite family | Yes | Shares a ready-made message with a link that works for 14 days; also lists who's in and signs out |
| D9 Join from an invite | Yes | Shows who invited you and who's already in; asks your name |
| D3 Home | Yes | Next dose with Mark given, journal by day, quick buttons, "How is Mum today?" box, offline message |
| D4 Add a note | Yes | Tags and "This is worrying", which highlights the note in the journal |
| D5 Medicines | Yes | Doses by time, as-needed medicines, "Already given" warning, add a medicine |
| D7 Last 30 days | Yes | Weekly bars, all tags on one scale so they can be compared |
| D8 I'm with Mum | Yes | Logs a visit, shows the week's visits with gaps dashed |
| D6 Appointments, D10 Doctor summary | Not yet | Next on the list |

The rules (who can add, double-dose check, timeline, 30-day counts) live in one shared module used by both the app and the server; 32 automated tests cover the rules and the server, all passing.

Screenshots are from the iPhone 16 simulator with sample data (Sara, Imran and Jo looking after Mum).

## Who uses it, and how it should feel

One care circle = one parent plus the family members looking after them, usually 2 to 5 people.

| Person | What they need from Tend |
| --- | --- |
| The sibling who lives nearby | Log things in seconds while they're there; stop being the only one who knows everything |
| The sibling who lives far away | See how Mum is without phoning three people; feel useful from a distance |
| A partner, grandchild or neighbour | Add a visit or a note; usually doesn't need medicines |
| The parent (later, maybe) | See who is coming this week |

**Principles**

- Warm, not clinical. "Gave Mum her morning tablets", not "Administered medication". Names and faces, not patient IDs.
- Faster than texting. Logging the common things (a dose, a visit) takes one or two taps.
- One answer to "has she had it?". A medicine's status for today is visible at the top, so nobody double-doses.
- Private by default. Only invited family see a circle. Health notes are sensitive, so they are never used for ads or shared.
- Honest about limits. Tend records what the family enters; it never guesses or advises on doses.

## Feature 1: The shared timeline

**The problem.** In a group chat, care facts are mixed with everything else and in no useful order. To catch up after a few days away, you scroll and piece it together.

**Goal.** Anyone in the family can open the app and know, in under 10 seconds, what happened today and what's coming next.

**Solution.**

- The home screen is one timeline, newest first, grouped by day (Today, Yesterday, Tue 2 Dec...).
- Four kinds of entry, each with its own icon and colour: medicine given, appointment, visit, note.
- Every entry shows who added it and when ("Sara, 9:12am").
- A pinned strip above the timeline shows today's medicines (given / still due) and the next appointment.
- A single "+" button opens the four entry types.
- Filter by type ("just notes") and by person.

**Design.** Direction D, chosen 5 Dec 2026, and built. D3 Home keeps direction B's calm journal and today strip, and adds direction C's quick-log buttons and a "How is Mum today?" box. Replies on entries are designed but not built yet.

## Feature 2: Medicines

**The problem.** When two people share the job, a dose gets missed ("I thought you'd done it") or given twice. The medicine list itself lives in someone's head or on a photo of the pharmacy label.

**Goal.** Nobody gives a dose twice or misses one because they didn't know. Anyone can see Mum's current medicines in one place.

**Solution.**

- A medicine list per parent: name, strength, when it's taken (e.g. 8am and 8pm), and a free-text note ("with food").
- Today's doses show as a checklist. Tapping "Given" logs it to the timeline with who and when.
- If a dose was already marked given, tapping it again shows "Sara gave this at 8:05am" before allowing a second entry.
- Optional reminder to the family if a dose is still unmarked 1 hour after its time (who gets it is an open decision).
- "As needed" medicines (e.g. paracetamol) are logged without a schedule, showing the time of the last dose.
- Tend never suggests doses, flags interactions or changes a schedule by itself.

**Design.** Built (D5 Medicines). Tapping a dose that's already been given opens a centred "Sara gave this at 8:05am" dialog. The missed-dose reminder isn't built yet.

## Feature 3: Appointments and visits

**The problem.** Appointment details get lost in the chat, and it's unclear who is taking Mum. Visits are uneven: some days three people turn up, other days nobody does, and nobody notices until later.

**Goal.** Every appointment has a time, a place and a person taking Mum. Anyone can see the week's visits at a glance.

**Solution.**

- Add an appointment: what (GP, hospital clinic, dentist...), when, where, and who's going. It shows in the today strip and the timeline.
- After the appointment, the person who went gets a prompt to add "what the doctor said", which is saved on the same entry.
- Log a visit in one tap ("I'm with Mum now"), with an optional note and photo.
- A week strip shows which days had a visit, so gaps are obvious.
- Later: plan visits ahead ("I'll go Saturday") so the family can spread them out.

**Design.** Visits are built (D8 I'm with Mum): a one-tap visit, with the week's visits so gaps (no one on Tuesday or Friday) stand out. Appointments are designed (D6: the details, "I'll go instead", and family notes on the appointment) but not built yet.

## Feature 4: Notes and "how is Mum doing?"

**The problem.** Small observations ("seemed confused today", "didn't eat lunch", "walking more slowly") matter most as a pattern, and a pattern can't be seen in a chat. When the GP asks "how long has this been happening?", nobody knows for sure.

**Goal.** The family can spot a change early and give the doctor dates, not guesses.

**Solution.**

- A free-text note, with optional quick tags: Confused, Low mood, Not eating, Poor sleep, Fall, Good day.
- A tagged note can be marked "Worrying", which tells everyone in the circle.
- A "Last 30 days" view counts each tag by day (e.g. Confused on 6 of 30 days), linked to the notes behind it.
- "Share with the doctor": a one-page summary of the last 2 or 4 weeks (medicines, appointments, tagged notes) to print or show on a phone.
- Tend shows counts only. It does not interpret them or suggest a diagnosis.

**Design.** Notes (D4) and Last 30 days (D7) are built. D7 uses weekly bars per tag, the option picked from direction C. The summary for the doctor (D10, 2 or 4 weeks, to print or share as a PDF) and a Sunday round-up are designed but not built yet.

## Feature 5: Setting up and inviting family

**The problem.** A shared log is only useful if everyone uses it. If joining takes more than a minute, the family stays in the chat.

**Goal.** One person sets up a circle and gets their siblings in within 2 minutes, with an invite they can paste into the existing group chat.

**Solution.**

- Set up: the parent's first name, an optional photo, and their medicines (can be added later).
- Invite by link. Sharing it to the family's WhatsApp group is the main route.
- Opening the link asks for a name and a sign-in, then lands straight on the timeline.
- Two roles: Family (everything) and Helper (visits and notes only, no medicines), for neighbours or paid carers.
- Whoever made the circle can remove people.

**Design.** Built 5 Dec 2026: D1 Set up, D2 Invite (a message ready to paste into the family chat) and D9 Joining (what an invited sibling sees), with email-link sign-in. Real screens are in Feature 6. Choosing the Helper role and removing people aren't built yet.

## Feature 6: Signing in and sharing with the family

**The problem.** A journal on one phone is just a notebook. The point of Tend is that Sara, Imran and Jo all see the same record, even when one of them has no signal at Mum's house.

**Goal.** A sibling goes from tapping the invite in the group chat to seeing Mum's journal in under 2 minutes, with no password. Anything logged offline reaches the family when the phone is back online, never twice.

**Solution.**

- **Sign in by email link** (decided 5 Dec 2026). You type your email; the message has a link that opens the app, and a 6-digit code for when the email is read on another device. Links and codes work once, for 15 minutes. 5 wrong code guesses lock that code; each email can ask for 5 messages an hour.
- **Invite by link.** D2 makes a link that works for 14 days and shares a ready-made message to paste in the family chat. Opening it before signing in remembers the invite and skips the welcome pages.
- **One shared journal.** Every change is checked on the server by the same rules the app uses, then stored in order. Phones fetch new changes every 20 seconds and whenever the app opens.
- **Works offline.** A change shows on your phone at once, waits in a queue, and is sent when there's signal. Each change has its own id, so a retry is never counted twice.
- **Nothing lost.** A journal started on the phone before sign-in existed is uploaded to your account the first time you sign in.
- **Privacy.** The family sees your name, never your email. Only hashes of sign-in links, codes, sessions and invites are stored, so a leaked database can't be used to sign in or join.

**Design.** Built 5 Dec 2026, tested end to end in the iPhone simulator with three accounts (Sara, Imran, Jo) against a local server. In testing, Imran's visit appeared on Sara's phone within 25 seconds without touching it, and a note written while the server was off arrived 7 seconds after it came back.

## Welcome screens (first time the app opens)

**The problem.** Someone downloads Tend because a sibling mentioned it, or because things are slipping through the group chat. If the first screen is a form, they don't yet know why it's worth filling in, and they may close the app.

**Goal.** In four short pages, someone understands what Tend does for their family, then goes straight into setting up Mum's journal. Notifications are switched on at the moment they make sense.

**Solution.** The same pattern as my DishDate app's welcome: swipeable pages, each with a small drawing of the real app, a headline and one sentence. Skip is at the top, with page dots and a Continue button.

1. **Look after Mum together.** Three journal entries from three siblings: one shared place, out of the group chat.
2. **Nobody doubles a dose.** Today's tablets and the "Sara gave this at 8:05am" warning.
3. **Spot changes early.** Weekly bars for "Confused" and the one-page summary for the GP.
4. **Hear when it matters.** Two sample notifications (a dose not marked, a note someone flagged), then "Turn on notifications" or "Not now". Either one leads to D1 Set up. Invited siblings get a "Got an invite? Join your family" link that goes to D9.

The welcome shows once. Skip goes straight to page 4, so the notifications question is never skipped by accident.

**Design.** Built (D0, four pages).

- [x] Someone who opens Tend from an invite link skips the welcome and goes straight to joining.

## Website landing page

**The problem.** Tend isn't released yet, so there's nowhere to send interested families, and no way to find out whether the idea lands before building more.

**Goal.** In under a minute, a visitor understands what Tend is, sees that it's for families (not care agencies), and can join a waitlist with one field.

**Solution.** A single web page, in the order a worried sibling reads:

1. Hero: "Looking after Mum, together.", a one-line explanation, an email box to join the waitlist, and the real D3 home screen in a phone frame.
2. The problem: the group-chat messages every family recognises ("Has anyone given Mum her 6pm tablets?").
3. How it works in three steps: start Mum's journal, paste one link in the family chat, log things in a tap.
4. Four features: no double doses, spotting changes early, appointments with a plan, and a summary for the GP.
5. Privacy: only invited family, never sold or used for ads, not a medical record, delete any time.
6. Questions, then a second waitlist sign-up and the footer.

Copy that depends on open decisions (pricing, platforms, how the parent is involved) is shown as bracketed placeholders, not invented answers. There are no testimonials or user numbers, because there are no users yet.

**Design.** Designed in direction D's style, desktop and phone (390 px wide), but not built yet.

- [ ] Where waitlist sign-ups are stored, and the consent wording under the email box
- [ ] Domain name

## Open decisions and known issues

**Open decisions**

- [x] Look and feel: direction D, decided 5 Dec 2026 (B's calm look with C's family-chat ideas, and C's weekly bars for the last 30 days). A, B and C are marked not chosen.
- [x] Name: decided 5 Dec 2026, keep "Tend".
- [x] Platform first: decided 5 Dec 2026, phone app. Built with Expo so one codebase covers iPhone and Android, because families usually have both.
- [x] Sign-in: decided 5 Dec 2026, email link (with a 6-digit code in the same email).
- [ ] Email provider for sign-in emails (Resend is wired in; needs an account and a sending domain)
- [ ] Where the server runs, and the website domain for links
- [ ] Missed-dose reminders: everyone, or only whoever is "on duty" that day
- [ ] Money: free, or free for one parent with a paid tier for extras (doctor summary, more than 5 people)

**Known issues and risks**

- Health data is sensitive. Under UK GDPR it is "special category" data, so storage, consent and deletion need to be designed in from the start, not added later.
- The parent's own consent: notes are about them, often without them seeing. How the parent is involved needs a clear answer before launch.
- Getting the whole family to switch is the biggest risk. If one sibling keeps posting in the chat, the timeline has gaps.

**In the app as built (5 Dec 2026)**

- Sign-in emails aren't really sent yet. In development the server prints the link and code; real sending needs an email provider (the code is ready for Resend).
- The server isn't hosted anywhere yet, so the app only works on the developer's machine and Wi-Fi.
- Links open the app in Expo Go during development. A real build uses tend:// links; links that open the App Store when Tend isn't installed need a website domain.
- The welcome asks to turn on notifications, but Tend doesn't send any yet (missed doses, worrying notes).
- One journal per person for now. Someone already in a journal who opens another family's invite is told so.
- Everyone who joins is "Family". Choosing "Helper" (no medicines) when inviting isn't offered yet, though the server already blocks helpers from changing medicines.
- Anyone with an invite link can join for 14 days. There's no way yet to cancel a link or remove someone.
- Only checked in the iPhone simulator, in Expo Go. Not yet tried on a real phone or on Android.
- Medicine times are picked from 8am, 12pm, 6pm and 10pm. Other times aren't possible yet.
