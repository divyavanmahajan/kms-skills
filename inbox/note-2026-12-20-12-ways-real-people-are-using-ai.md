---
url: https://aidailybrief.ai/e/2026-12-20
title: 12 Ways Real People Are Using AI
author: Divya Van Mahajan (episode summary notes)
show: The AI Daily Brief
published: '2026-12-20'
retrieved: '2026-12-23'
type: summary-notes
guid: github:divyavanmahajan/divyavanmahajan.github.io/src/content/ainews/2026/12/12-ways-real-people-are-using-ai.md
origin: github:divyavanmahajan/divyavanmahajan.github.io/src/content/ainews/2026/12/12-ways-real-people-are-using-ai.md
tags:
- ai-coding
- policy-and-regulation
- anthropic
description: A 73-year-old contractor uses Claude as his chief of staff. A school
  superintendent replaced commercial software with an app he built. A neurosurgeon
  built a system for managing his practice. NLW shares 12 AI case studies submitted
  by the AIDB community, exploring what's working, what's going wrong and the mistakes
  organizations make as they try to get more out of AI.
---

## Overview

This episode of **The AI Daily Brief**, a daily podcast and video about AI news, presents "the 12 case studies of Christmas." Each one was submitted by a member of the show's community, and each shows how a real person or organisation is using AI and what went wrong along the way. The host does not give their name in the transcript.

The host's argument is that organisations are "speed running the same mistakes in parallel" without learning from each other. Individuals share their AI workflows openly on social media, but nothing comparable exists between organisations, partly because their work involves proprietary or protected data. Published corporate case studies don't help much either: by the time legal and PR approve them, the models and methods they describe may be out of date. Case studies from practitioners, including their failures, are meant to fill that gap.

- **Source video:** No URL was provided with the transcript. The episode is available via the AI Daily Brief feed or at patreon.com/aidailybrief.

## Prerequisites

- **AI coding agents:** a general idea of what tools like Claude Code, Codex, Cursor and Kiro (transcribed as "Kuro") do, which is to write and review software from natural-language instructions.
- **Model tiers:** AI providers offer models at different prices and capability levels (for example Opus 5.5 and Fable 5.2), and they can be combined for different jobs.
- **Basic software deployment:** what version control (GitHub), hosted backends (Supabase), transactional email (Resend), and separate staging and production environments are.
- **Business systems:** CRMs, accounting software (QuickBooks, Xero), and scheduling and payroll systems.
- **Regulation:** a rough idea of HIPAA and protected health information (PHI) in US healthcare, and of GDPR in the EU.
- **Organisational adoption:** the roles of IT, legal and compliance in approving software before it is used more widely.

## Main Points

### Framing: why community case studies matter
- Organisations repeat each other's AI mistakes because proprietary data and institutional caution stop them sharing what they learn.
- Officially published case studies are usually out of date by the time they appear.
- The host wants to show the unpolished side of AI work: the challenges and how people got past them, not just the successes.
- Many more than 12 people submitted case studies. Most won't apply directly to any one listener, but the patterns underneath are meant to carry over.

---

### Theme 1: The person who does the job can build the tool

#### Case 1: Ellsworth Community School (rural K–12 public school, northern Michigan)
- The superintendent is tech-savvy but not a coder. They built a student behaviour app, **Lancer Behavioral Support**, starting from a list of what was wrong with the commercial products.
- Along the way they learned GitHub, Supabase, Resend, and how staging and production environments work.
- The app replaced a commercial product used for the previous five years. In the first month, 100% of secondary teachers used it, against roughly 50% on the old system. Teachers logged about 100 classroom incidents and 15 office referrals, which the student support team used to plan interventions.
- Version two shipped within a few weeks based on teacher feedback. There was no development team, and the app runs on the free tiers of all those services.
- **Challenge:** district IT hurdles around permissions, email delivery and access before it could move from prototype to production. The superintendent: "AI has dramatically lowered the technical barriers to creating software, but the institutional and organizational barriers still exist."
- **Advice:** start with the problem, not the wish to build an app. Involve the eventual users early. Bring in the people who might object (IT here) from the beginning as co-stakeholders.

#### Case 2: Cybersecurity company (1,000–5,000 staff)
- A principal infrastructure engineer needed visibility into what runs where across several AWS organisations, what it affects, and what it costs.
- Over the summer and fall they built more than 50 tools with Kiro and Claude Code, mostly using Sonnet and Opus models. The tools answer business questions, find issues, and spot good and bad patterns.
- **Results:**
  - Unused resources costing more than $100,000 a year in AWS spend were found and removed.
  - Time to patch went down and tag compliance went up.
  - End-of-support deadlines no longer turn into last-minute rushes.
  - Each of these had previously been a Jira ticket that waited a quarter or more for a team to pick it up.
- **Challenges:** arguments over whether the problems were worth the time, and over which tools and platform to use. This changed once VPs started bringing questions and getting answers in minutes or hours.
- **Advice:** just try it. Talk about a problem and start building. Simple tools and fixes stack up into bigger ones.

#### Case 3: SMART transit agency, terminal dispatch office
- A terminal dispatch manager built a Claude skill to manage the "run pick," where bus drivers choose their work for the next shift window. The skill loads the results into the scheduling system automatically.
- **Multi-model setup:** each pick runs on **Opus 5.5**. Afterwards, the more powerful and more expensive **Fable 5.2** reviews the skill and improves it for the next run.
- Claude also checks that the right codes are on drivers' daily and weekly payroll.
- The manager says AI has taken half the work off their plate and made it much more accurate.
- **Challenge:** an errant Grok bot locked the login, and reports had to be done by hand until it was reset.
- **Advice:** "Don't think you need some advanced AI integration to begin using AI. Find a use case and build from there."
- **Host's point:** there are large gains available right now just from knowing how to combine different models for different purposes.

---

### Theme 2: Small companies doing big-company work

#### Case 4: Sacred Dwelling Builders (residential renovation, Catskill, NY)
- The owner, 73-year-old Carl Thompson, runs a crew of four or five carpenters with several jobs running at once.
- He uses Claude as a "chief of staff." It is connected to email, calendar, QuickBooks, the Resio project tool, crew time entries, and a Claude recorder worn on site. QuickBooks and Resio have their own AI agents that Claude interacts with. Thompson talks to Claude by voice from the office, the truck or the job site.
- **One morning, in about an hour, it:**
  - built the weekly payroll from approved hours and caught two overlapping time entries;
  - turned a recorded site walk into a priced estimate, noticed that the maker's listed roof-coating price was for a different version, and repriced it;
  - reviewed a recording of a hard conversation with a carpenter, listed the follow-ups owed, and drafted emails to a plumber and a software rep, which Thompson edited and sent.
- He reports saving 20–40 hours a week on scoping, timelines and estimates. His goal is to run the company on about two hours a day within a couple of years so the crew can carry on the work and "my wife and I can travel."
- Thompson: "The AI doesn't replace anyone. It carries the details I used to carry in my head."

#### Case 5: Bush Chook Labs (software for a family-owned acrylic fabrication business)
- They build software for the business and its online brands without a software team, using Claude Code with Codex as a second coder and reviewer.
- **What they built:** one platform serving five storefronts, plus an operations desk that:
  - reads every brand's inbox and drafts replies for a person to approve;
  - tracks each project and matches payments in Xero.
- **Ongoing automation:** agents run weekly ad audits and daily security scans. The owner watches a single indicator light that turns red only when a person is needed.
- **Cost:** even at their highest AI spend so far, it is about one-third of what the business paid for the software it dropped.
- **Outcomes:** sales start from a drafted reply, the office no longer types orders into separate systems, and production gets orders and drawings in one place.
- **Challenges:**
  - 31 jobs were marked reviewed and ready to merge because the review had run on an empty change and passed by default. Nothing bad shipped. Now a review only counts on real committed work, and an empty review fails.
  - 32 AI-drafted customer pages had to be redone because AI is still fairly bad at writing. Now only the strongest model writes customer copy, and a person must approve it.
  - Running a dozen agents from a cloud-synced folder slowed the machine to a crawl until they moved the work out.
- **Host's point:** moving from off-the-shelf to custom software exposes edge cases you often only find when the mistake happens.
- **Advice:** build the checking before doing the building.

#### Case 6: Famous Aspect (one-person game studio)
- A game maker with 24 years in the industry is building **Scrazzle**, a daily word puzzle that mixes Wordle and Scrabble. The aim is a polished game that older relatives find easy to play, built without writing code or drawing the designs by hand.
- **Up-front preparation:** a spec of more than 120 pages, configuration data, storyboards of every asset, and Figma layouts.
- With that in hand, Codex built the whole game as a React app in about 15 minutes, on a $20 plan with no custom skills or extra tools.
- A private build was playtested around Thanksgiving dinner by older relatives, teens and adults, with no guidance. The feedback led to rewriting nearly the whole spec and redoing the storyboard. Release is planned soon.
- Game maker: "It's a mental game, not a capabilities game." The bottleneck is now vision and the skill of describing it in detail, and good preparation keeps token spend down.

---

### Theme 3: Challenges and how they were overcome

#### Case 7: Sebastian's real estate team (Morocco, 50–100 homes sold per year)
- **Problem:** follow-ups were being dropped, and there was no developer to build a fix.
- **What they built with AI coding agents (Plaud for in-person recording, Claude Code, Codex for review, and more):**
  - A system on top of their CRM that records calls, works out who was on each call and what was learned, and suggests the next step as a card.
  - The leader agrees or disagrees with each card, and an agreed card becomes a CRM task.
- It saved real time, but the early versions were badly overbuilt: four or five agents passing work to each other and hundreds of numbered rules.
- **Failures:**
  - Cards went to an email the leader stopped reading, so zero cards were answered in a week.
  - Jobs failed quietly while still showing success.
  - A backup failed silently for weeks.
- **Fix:** they cut it back to a single loop, with cards on the phone and an alert for every failure.
- Team leader: "AI makes it really easy to create a lot of activity that feels like progress without changing anything in the business."
- **Host's point:** start narrowly and build from there, especially now that AI can produce large amounts of output that feels like progress.

#### Case 8: Educare (continuing education for school mental health professionals)
- Two co-founders, both with full-time jobs, wanted to see how much of the business they could build and run with AI and no staff.
- They used AI for courses, compliance reviews, software, marketing, analytics and operations, with their own agents in a shared knowledge system.
- **Results:** provider approvals, a growing course catalogue, custom web tools and automated marketing. However, capabilities grew faster than revenue. AI did not solve finding customers, building a brand, or reaching product-market fit.
- **Problems:** they also overbuilt. Hours went into fixing and rebuilding systems meant to save time, integrations broke, agents lost context, and models disagreed with each other. In a regulated industry, small AI mistakes can have compliance consequences.
- **Advice:** start with a business problem rather than an AI capability, build simple workflows before autonomous agents, and count the time spent maintaining them.
- Co-founder: "Perhaps my biggest mistake was confusing building the infrastructure to run a business with actually growing the business."

#### Case 9: Solo indie horror game developer (Steam)
- For the second year in a row, a solo developer is using AI to make a horror game. AI handled the code and the video and 3D model pipelines, using Codex, Suno, Tripo, Rodin, CDance and the Unity command line.
- Last year felt like working around the models' limits. This year felt like "keeping up with a runaway train," and everything worked better than ever. Last year's game holds a 9/10 rating on Steam.
- **Challenge:** this year's game is on hold because players have become so hostile to AI-made games. The developer is waiting to see whether that cools off.
- **Host's point:** any content product made partly with AI can draw similar backlash. The host hopes this changes, since AI makes possible creative work that otherwise couldn't exist, but describes it as a "no way out but through" situation.

---

### Theme 4: Real value, limited by outside constraints

#### Case 10: Neurosurgeon at a large publicly traded hospital company
- Newly joined at an understaffed hospital, the surgeon used Claude Code and Codex to take over a medical assistant's work: emails, phone calls and reminders.
- This grew into a personal HIPAA-compliant practice system covering patient handouts, discharge instructions, follow-up scheduling, checkup calls and surgical video review.
- Newer models can build patient-specific 3D models for planning surgery in hard-to-reach areas of the head. The surgeon spends more time with patients and less on documentation.
- **Constraint:** colleagues are impressed, but under regional and national corporate control, changing anything, even IT policy, is a non-starter. Nothing has been adopted beyond this one surgeon.
- **Host's point:** the barriers to AI adoption will be institutional inertia more than system capability.

#### Case 11: Fall-detection company for assisted senior living
- The clinical team holds more than 100 meetings a week with communities, and clinicians were building the data decks by hand. The data contains PHI, so it couldn't go into outside AI deck tools.
- A manager built an internal deck app with Claude Code and Opus. It supports chat over the fall data, has an agent that helps build each deck, and schedules deck builds in advance.
- It saves more than 100 hours a week, and communities find the data much easier to act on. In one example, a heat map showed the hours when a resident's falls clustered. The family hired extra help for those hours, and the resident hasn't fallen since.
- **Constraint:** legal and compliance nearly derailed the project, because approval for anything touching PHI is a major hurdle.
- **Advice:** involve those groups early, because approval takes time.

#### Case 12: Math teacher at an adult education school (Sweden)
- Using Cursor, Claude Code and Codex, the teacher built **Copasta**, a text expander for common phrases and comments. The whole organisation uses it instead of an off-the-shelf product costing $250 per person per year.
- They also built three browser plugins that add features to the school's web platform, which the vendor would have taken years to deliver. Two are working and being tested with colleagues.
- **Constraint:** because of GDPR rules, updates couldn't be shipped through the Chrome Web Store. They had to go out as an encrypted zip file from a public GitHub repo.
- **Advice:** when something that works for one person needs to scale in a strict compliance environment, hand it to IT to secure and maintain.

---

### Cross-cutting patterns (host's summary)
- **Replacing software:** much of the motivation was being able to cancel vendor software, sometimes to save money but often to get custom features the vendor would never have prioritised.
- **The practitioner builds:** the person who does the job and knows the specific needs is the one who builds the tool.
- **Overbuilding and maintenance:** many builders built too much and then struggled to maintain it.
- **Scaling hits institutional friction:** when a tool was ready to move from one person to many, compliance, approvals, IT, legal or regulation slowed things down unexpectedly.

## Key Concepts

- **Community case study:** a firsthand practitioner report, including failures, as opposed to a polished, legally approved corporate case study.
- **Claude skill:** a packaged, reusable set of instructions that Claude runs for a recurring task, such as SMART's run-pick process.
- **Model stacking / multi-model review:** a cheaper model does the routine work and a stronger, more expensive model reviews and improves the process (Opus 5.5 runs the task, Fable 5.2 refines the skill).
- **AI chief of staff:** an assistant connected to email, calendar, accounting, project tools and recordings that handles operational detail for a business owner.
- **Second-coder / reviewer pattern:** one coding agent (Claude Code) builds and another (Codex) reviews.
- **Run pick:** the transit-industry process in which drivers choose their work assignments for an upcoming shift window.
- **Review-passes-by-default failure:** an automated check that reports success when given nothing to check. It is fixed by making empty reviews fail.
- **Build the checking before the building:** set up verification and failure alerts before adding features.
- **Overbuilding:** adding agents, rules and complexity faster than the business benefits, which creates activity that feels like progress but isn't.
- **Silent failure:** a job or backup that fails while reporting success. It is fixed by alerting on every failure.
- **Spec-first development:** writing detailed specifications, storyboards and layouts before handing work to an AI coding tool, which cuts build time and token spend.
- **AI backlash:** audience hostility to products made even partly with AI, regardless of their quality.
- **PHI (Protected Health Information):** health data under US privacy rules (HIPAA) that can't be sent to unapproved outside tools.
- **GDPR:** the EU data protection regulation, which in Case 12 blocked distribution through the Chrome Web Store.
- **Institutional inertia:** organisational, legal and policy barriers, rather than technical ones, that stop working AI tools from spreading beyond one person.

## Summary

The host argues that the most useful thing AI case studies can do now is help people avoid mistakes others have already made, and that unpolished stories from practitioners do this better than official corporate write-ups. Across twelve community examples (a school district, a cybersecurity firm, a transit agency, small trades and e-commerce businesses, solo game developers, a real estate team, a continuing-education startup, a neurosurgeon, a senior-care company and a Swedish teacher), the same pattern appears. AI now lets the person who does the job build the tool, often replacing commercial software at a fraction of the cost and with features that fit their needs better. But building is the easy part. Builders repeatedly over-engineered systems, met silent failures and maintenance burdens, and confused activity with business progress. When tools were ready to spread beyond one person, they ran into IT, legal, compliance, regulation and, in one case, public hostility to AI-made work. The advice that recurs is to start with a real problem, keep systems narrow and simple, build verification before features, and involve users and gatekeepers such as IT and compliance from the start, because AI has lowered the technical barriers but not the institutional ones.
