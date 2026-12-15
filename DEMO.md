# Hire Me Maybe demo sheet

(The repo and folder are still called `OAbot`. The product on screen is Hire Me Maybe.)

Live demo only, no slides.
One person talks. One person drives the laptop. One person holds the phone.

Jump to: [60s script](#60-second-script) | [30s cut](#30-second-cut) | [prep doc move](#the-prep-doc-move) |
[checklist](#pre-demo-checklist) | [fallbacks](#if-something-breaks) | [Q&A](#common-questions) |
[rubric](#how-each-rubric-line-is-earned) | [limits](#honest-limits)

---

## 60-second script

Dashboard: http://localhost:8000

**0:00 Problem (one breath)**

> "I keep missing online assessments, or doing them at the last minute, or walking into
> interviews without prepping. Not because they are hard. Because I am busy and I never
> decide WHEN to do them. Hire Me Maybe decides for me."

**0:10 OA email goes in**

- Gmail chip says **watching**: phone person sends the saved **Stripe OA** draft to the connected inbox.
  Say: "A recruiter just emailed me."
- Gmail chip says **off**: open **Paste an email**, click the **oa** sample button, then **Process email**.

A card appears with a **Working** badge. It took about 13 seconds in our test run (time it in rehearsal).
Talk over the wait:

> "Claude is reading the email for the deadline, then looking at my classes and my
> coursework deadlines to pick a slot. Code then checks the slot is really free."

**0:30 Block appears**

- Card turns **Scheduled**. Point at **On your calendar** and read the short reasons under it out loud.
- Point at the orange block in the **This week** strip at the top.
- If Google is connected: click **See in Calendar**. It is on the real calendar.

**0:40 The prep doc move** (details in the next section)

- Send the **interview** sample.
- Card appears. Click **Read prep doc**. Point at the answer plans, which use your own resume,
  and at **Your interviewer(s)**: the sample person is made up, so it says it cannot identify them instead of guessing.

> "This is the prep doc I would read 20 minutes before the interview."

**0:55 Close**

> "It never sends email. Every block shows its reasoning. I just show up."

---

## 30-second cut

Use when time is short. Skip the OA wait.

1. "I miss OAs and skip interview prep because I never decide when to do them. Hire Me Maybe decides for me." (5s)
2. Point at the **Stripe OA card already on the dashboard** from your warm-up run.
   "This email came in, it blocked this slot, and here is why." Read the *why* line. (10s)
3. Open a prep doc from your warm-up run. "And this is my prep doc for the interview." (12s)
4. "It never sends email. I just show up." (3s)

---

## The prep doc move

**When to trigger it:** right after the OA block lands (0:40). Not before. The OA proves the
agent acts. The prep doc is the moment people remember.

Open **Paste an email**, click the **interview** sample, then **Process email** (or send the same text to
the connected inbox). Claude reads the email in a few seconds, researches the company and interviewer live
(about 20 seconds), and blocks a prep session on the calendar.

**Careful:**

- The sample company and interviewer are made up, so the doc should say it could not identify the interviewer.
  That is the designed behaviour: it refuses to guess.
- To show a full doc, use a real interview email of your own. It was written by Claude from public web pages
  and can be wrong about a person. Every fact carries a numbered link and the doc ends with a **Sources** list.
- To have a doc load instantly, save it first: `python -m app.researcher --company ... --role ... --interviewer ... --save-cache`.
  It goes to `data/prep_cache/`, which git ignores, because it quotes your resume. Do not commit it.

---

## Pre-demo checklist

Tick each one before you start.

**Server**

- [ ] Terminal open in the repo. Server running: `uvicorn app.main:app --reload --port 8000`
- [ ] http://localhost:8000 loads. Pills at the top show what is connected.
- [ ] `.env` has `ANTHROPIC_API_KEY`. Check without printing it: `grep -c ANTHROPIC_API_KEY=sk .env` prints `1`.
- [ ] Laptop on power. Sleep and screen lock off. Notifications off.

**Resume**

- [ ] `ls data/resume.pdf` shows your resume. (No file means it uses the fake `samples/resume.txt`.)

**Warm-up run (this is also your safety net)**

- [ ] Clear out cards and blocks left over from testing: stop the server, run
      `.venv/bin/python -m app.db reset`, start the server again. (Old test blocks sit in the past and clutter the strip.)
- [ ] Click the **oa** sample, **Process email**. Wait for **Scheduled**. Note how many seconds it took.
- [ ] Send the **interview** sample once.
- [ ] Every card ends **Scheduled** or **Prep ready**. No red **Error** cards. Open each prep doc once and skim it for anything embarrassing.
- [ ] Leave these cards on the dashboard. If anything breaks later, you demo from them.
- [ ] **Sending the same email twice gives a quiet Reminder card, not a new block.** It recognises the
      repeat. So after the warm-up, either reset again (step one above) so the live run is the first
      time each email is seen, or put `OABOT_DEDUPE=0` in `.env` and restart: then every send gets a
      fresh card and block. An interview Reminder card still has the **Read prep doc** button.
- [ ] You can also show the reminder on purpose: send the OA twice and say "it knows that is the same
      test, so it does not double-book me."
- [ ] If Google Calendar is connected, the warm-up puts real blocks on it. Leave them or delete them by hand.

**Tabs open, in this order**

- [ ] 1. Hire Me Maybe dashboard
- [ ] 2. Google Calendar, week view (only if the Calendar chip says Google)
- [ ] 3. This file

**Phone (only if the Gmail chip says watching)**

- [ ] Two drafts saved, addressed to the connected inbox: the Stripe OA (`samples/oa_email.txt`) and the interview email (`samples/interview_email.txt`).
- [ ] Send one test email now. It must appear on the dashboard within about 30 seconds.
- [ ] Mail already in the inbox the first time Gmail was connected is ignored. After that, mail that arrived while the
      server was off is picked up on the next check after it starts.

**Roles**

- [ ] Who talks, who drives, who holds the phone. Who answers Gmail/Calendar questions (johnandrian), classifier/scheduling questions (Shourya2-eng), prep doc questions (Victor).

---

## If something breaks

Stay calm, keep talking, switch. Never debug in front of the audience.

**Gmail login broken, or the Gmail chip says off**

- Use the paste box. Everything after the inbox is identical.
- Say: "Live it watches Gmail. For the demo I will paste the same email in."
- Calendar chip says mock: blocks still appear on the card and in the **This week** strip, against a
  sample class schedule. Say that it is a sample schedule.

**Email sent from the phone never shows up**

- Wait 30 seconds, once. Then use the paste box. Do not resend three times.
- Likely cause: Gmail filed it under Promotions or Social (those are skipped).

**Wifi down**

- First: phone hotspot. The app only needs to reach the Claude API (and Google, if connected).
- No internet at all: nothing NEW can be processed. Every step starts with Claude reading the email.
- Still works offline: the dashboard, every card from the warm-up run, every prep doc (they are
  stored on the laptop), the **This week** strip in mock mode.
- Demo from the warm-up cards. Say: "Wifi is down, so here is the run from twenty minutes ago."

**Claude is slow, or a card sits on "working"**

- Say: "Claude is weighing my class schedule against the deadline right now. While it thinks,
  here is one it finished earlier." Then show a warm-up card and its *why* line.
- Come back to the live card if it finishes. Point it out: "and there is the live one."
- Past 60 seconds for an OA: stop waiting, move to the prep doc.

**Red error card**

- "The deadline is too close to fit this in. Do it now." means the email's deadline is nearly here. That is the app being honest, not a crash. Use a different sample.
- Anything else: do not read it out. Scroll to a good card. Check the server terminal afterwards.

**Dashboard will not load**

- Look at the server terminal. If it died: `source .venv/bin/activate && uvicorn app.main:app --reload --port 8000`
- Cards and prep docs survive a restart. They are saved in `data/oabot.db`.

---

## Common questions

Keep answers to two sentences. Say "we have not built that" when it is true.

**Why not just paste the email into ChatGPT?**
Then I still have to notice the email, open a chat, and decide when to do it. That is the exact
step I keep skipping. Hire Me Maybe is not a chat: the email arrives and the block is on my calendar
before I have opened anything.

**How is this different from Simplify or Huntr?**
As we understand them, those help you apply to jobs and track applications. Hire Me Maybe starts after
that: the recruiter has replied and now there is a deadline or an interview to act on.

**How is this different from Motion?**
Motion, as we understand it, schedules tasks you give it. Hire Me Maybe finds the task for you in your
inbox, and it knows what an OA is: a timed test, one sitting, a hard deadline.

**Gmail already adds events to my calendar.**
Gmail can put an event on the calendar when an email has a set time. An OA has a deadline, not
a time, so somebody still has to choose when. Hire Me Maybe chooses, around classes and coursework, and
tells you why. Gmail also does not write interview prep.

**You are reading my whole inbox?**
Gmail access is read-only. It cannot send, delete or change mail. It checks recent mail (last
day, skipping Promotions and Social), and each of those is sent to Claude to decide whether it
is recruiting mail. Non-recruiting mail is marked ignored and nothing more happens. Items are
stored in a database on this laptop. Today that is one user on their own machine.

**What can it do to my calendar?**
It reads your events to find free time and it creates new blocks. The code never edits or
deletes an existing event.

**What if an email tries to trick it?**
Emails are passed to Claude as untrusted data, with instructions not to follow anything inside
them. And the agent has no way to send email, so the worst case is a wrong calendar block or a
wrong prep doc.

**What does Claude actually do, versus plain code?**
Claude does four things:
1. Reads a messy email into facts: what kind it is, company, role, deadline, link, interviewer.
2. Picks the slot, weighing classes, exams and assignments, and explains the choice.
3. Searches the web for the company and the interviewer, reads my resume, writes the prep doc.
4. Drafts the reply when a recruiter asks for availability.

Plain code does the rest: polling Gmail, reading and writing the calendar, storing results, and
checking Claude's slot. If the slot overlaps something or is outside 9 AM to 10 PM, code rejects
it, asks once more, then falls back to the earliest free slot.

**Why does it need an agent? Is this not just a classifier?**
The classifier is step one. After it, the work branches: block time, or research and write, or
draft a reply, and each branch ends in something done, not a suggestion.

**Is the research about the interviewer accurate? Where did it come from?**
Public professional web pages only, found by Claude's web search. Each fact links to its
source and the doc ends with a Sources list. It says so when it cannot confidently identify
someone. It can still be wrong.

**Who pays?**
Nobody yet. It runs on our own Claude API key. The likely buyer is the student, a few dollars a
month during recruiting season, or a career center buying it for students. We have not tested
either.

**How many users?**
The team. We built it in a day.

**What is next?**
1. Host it so it runs around the clock, not on a laptop.
2. Reschedule a missed block on its own, without the one click.
3. Send the availability reply with one tap of approval.

---

## How each rubric line is earned

Each line is scored 1 to 5. Track fit adds up to 2.

| Rubric line | What earns it | Where in the demo |
|---|---|---|
| **Impact** | A real problem for a clear group: students in recruiting season who miss OAs and skip prep. A real story of one's own. | 0:00 problem line. Do not skip it. |
| **Use of Claude** | Four jobs, none of them a chat: extract, choose a time, research, write. Web search and resume reading in one doc. | The *why* line on the card. The prep doc. The "Claude vs code" answer. |
| **Technical execution** | Email in, calendar block out, end to end, live. Code verifies Claude's slot. | 0:10 to 0:40. Real Gmail and real Calendar if the chips in the header show them connected. |
| **Demo and storytelling** | One-breath problem, one crisp flow, limits said out loud before being asked. | The close line. |
| **Creativity** | The prep doc is written for this interview and your resume. | The prep doc move. |
| **Track fit: Agents in Action** | It finishes the task: the block is on the calendar and the doc is written. Nobody typed a prompt. | "I just show up." |

---

## Honest limits

Say these out loud if asked. Offer one or two unprompted.

- Runs on one laptop, for one user. Not hosted.
- Never sends email. Availability replies are drafts you copy and send yourself.
- Checks Gmail every 15 seconds. It skips Promotions and Social, and only acts on mail that arrives after Gmail was first connected.
- The Google app is in testing mode, so only accounts we added as test users can log in.
- Without Google login it uses a sample class schedule. Without a bCourses link it uses sample deadlines.
- Prep docs are researched live, about 20 seconds, unless you saved one earlier.
- Prep docs come from public web pages and can be wrong or out of date. It will not guess when it cannot identify someone.
- After an OA block ends it asks "Did you take it?" (Done / Reschedule / Skipped) and pings when an OA is due within 24 hours and not done. It does not do this for interview prep blocks.
- It tells a reminder from a new OA by the test link and the role. An unusual email can still fool it.
- It reads the plain-text part of an email. Heavily formatted emails may come through thin.
- Times assume Pacific time. All-day calendar events are ignored when finding free time.
- The link to the prep doc inside the calendar event only opens on this laptop.
- We have no accuracy numbers for the classifier. It was built and tested in a day on a handful of emails.
