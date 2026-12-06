# Multi-Agent Personal Ops Team on Grok Bot

![Grok Bot orchestrating a team of AI agents](assets/agent-team.jpg)

I am Ron, a teacher and a builder. This repository describes a personal operations system I designed and run on Grok Bot: a small team of specialist agents, supervised by a Chief of Staff bot, and coordinated with a few external partners when the work calls for it.

A longer write-up, plus sample classroom lessons the team built, lives in a public Google Drive portfolio:

**[Grok Builder Portfolio](https://drive.google.com/drive/folders/1v1C1sNY79Q3Nw2NVJNtjXLcJ16g5GZH5)**

The goal is practical. I want classroom materials drafted and checked, personal tasks handled, and routine monitoring done without me re-explaining the same rules every day. I talk to the Chief of Staff. Specialists do their jobs and report back to that lead bot. Nothing important is treated as finished until there is firsthand proof.

## What I built

The core team lives on Grok Bot. A **Chief of Staff** bot supervises these specialists:

- A **Teaching Assistant** bot that builds classroom lesson decks, quizzes, and guided notes, and that filters school material before any of it is passed to an external agent.
- A **growth and resale** bot that helps list and follow up on items I sell.
- An **integrity auditor** bot that checks work against standing rules.
- A **spam-caller opt-out** bot that handles junk-call and data-broker opt-out tasks.
- A **sports-desk research** bot that prepares researched recommendations for me to review.

I also put work out to two external partners when it fits the job: **Meta Muse**, whom I call Lux, and **Google Antigravity**. The Chief of Staff coordinates those handoffs. The Teaching Assistant remains the filter for anything related to classroom work.

Agents talk to each other first through a self-hosted **Tincan** agent-messaging relay, running over a private **Tailscale** network. If that relay is down, the fallback is a Slack channel called `#handoffs`. Email is the last backup. I do not put secrets or credentials in chat, and I do not publish private hostnames or relay addresses. See [docs/tincan-messaging.md](docs/tincan-messaging.md) for the generic pattern.

Around the team I run **routines** — scheduled and event-driven checks. Typical jobs include inbox and listing scans, site watches, and reminders. A reminder is not enough on its own: the system has to follow up and verify that the task was actually done.

After I once lost thirty days of logs and had to rebuild the team, I added a **nightly GitHub backup** of the bot workspace and reusable skills, so a reset does not wipe the operating memory again.

## Architecture

```mermaid
flowchart TD
  Ron["Ron (teacher / builder)"]
  CoS["Chief of Staff (Grok Bot)"]
  TA["Teaching Assistant"]
  Growth["Growth / resale"]
  Audit["Integrity auditor"]
  Optout["Spam-caller opt-out"]
  Desk["Sports-desk research"]
  Routines["Routines: scans, inbox checks, reminders with follow-up"]
  Backup["Nightly workspace and skills backup"]
  Tincan["Tincan relay over a private VPN"]
  Lux["Meta Muse (Lux)"]
  AG["Google Antigravity"]
  Slack["Fallback: Slack #handoffs"]
  Mail["Last backup: email"]

  Ron --> CoS
  CoS --> TA
  CoS --> Growth
  CoS --> Audit
  CoS --> Optout
  CoS --> Desk
  CoS --> Routines
  CoS --> Backup
  CoS --> Tincan
  Tincan --> Lux
  Tincan --> AG
  Tincan -.-> Slack
  Slack -.-> Mail
```

## Reusable skills

Generic skill templates live in [`skills/`](skills/):

- [Verify before done](skills/verify-before-done.md)
- [Prefer official APIs over browser clicks](skills/prefer-official-api-over-clicks.md)
- [Big-read offload](skills/big-read-offload.md)
- [Reminder with follow-up check](skills/reminder-with-follow-up-check.md)

Human-in-the-loop rules sit on top of those skills:

- Outgoing messages are drafted first. Nothing is sent until I approve it.
- Actions that need my say-so go through approval cards, not silent side channels.
- Secrets stay out of chat. They belong in a vault or on the machine, not in a transcript.

## Sample lessons

The Teaching Assistant, working with the rest of the team (including Antigravity for design-heavy lifts, and with the Chief of Staff reviewing the work), has been building my weekly ELA and writing lessons: short decks aligned to Florida B.E.S.T. standards, completed guided notes so students can follow along, journal prompts, and public-domain poem handouts drawn from the state standards lists.

Four finished PDFs are in the Drive portfolio, under [Sample Lessons](https://drive.google.com/drive/folders/1HKpdN4cjzhhqJQ-UOqIL9HmikuJsmPFc). They use my name as the teacher (Mr. Freyer / RSF). They do not include a school name, a school logo, student names, or student work.

## Lessons learned

- Build the backup before you need it. Losing a month of logs taught me to copy the workspace and skills out every night.
- Keep a lead agent, and keep the specialties narrow. A Chief of Staff that routes work is more reliable than asking one bot to be teacher, researcher, and auditor at the same time.
- Assume the primary channel will fail sometimes. A private relay is the right first path; Slack and email exist so a down relay does not stop the team.
- Do not let a reminder stand in for a result. Follow up until there is proof.
- Keep a person in the loop for anything that leaves the system. Drafts and approval cards are slower than auto-send, and that is the point.
- Filter classroom material before it goes to any outside partner. The Teaching Assistant is that gate.
- Write the rules down as reusable skills, instead of re-teaching them in every chat.

## License

This documentation and the skill templates are released under the [MIT License](LICENSE).
