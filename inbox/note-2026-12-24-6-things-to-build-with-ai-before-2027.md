---
url: https://www.patreon.com/posts/179252229
title: 6 Things to Build With AI Before 2027
author: Divya Van Mahajan (episode summary notes)
show: The AI Daily Brief
published: '2026-12-24'
retrieved: '2026-12-26'
type: summary-notes
guid: github:divyavanmahajan/divyavanmahajan.github.io/src/content/ainews/2026/12/6-things-to-build-with-ai-before-2027.md
origin: github:divyavanmahajan/divyavanmahajan.github.io/src/content/ainews/2026/12/6-things-to-build-with-ai-before-2027.md
tags:
- agents
- ai-coding
- anthropic
description: This episode of The AI Daily Brief, a daily podcast and video series
  on AI news, introduces the AIDB Holiday Hack. It is a set of six optional projects
  for the end-of-year break. The host, Nathaniel, presents it with a returning guest,
  Nufar. Each...
---

## Overview

This episode of **The AI Daily Brief**, a daily podcast and video series on AI news, introduces the **AIDB Holiday Hack**. It is a set of six optional projects for the end-of-year break. The host, Nathaniel, presents it with a returning guest, Nufar. Each project is meant to be fun and personally useful, and each also builds skills people can take into their work in the new year.

The idea comes from what happened a year earlier. The previous year's "AIDB New Year" program came out on New Year's Eve, too late for anyone to use it over the break. Yet during that break many people found that Claude Code with Opus 4.5, and GPT-5.2 with Codex, had made AI agents far more capable. Some said they got more done in three or four days than in the whole year before. This year the program is released before the break so people can use that time to build.

The hosts also say that AI use has changed since last year. In 2025 the projects were separate exercises, such as one research task and one image-generation task. Now each project covers the whole process of building with AI:

- choosing models
- combining several models
- working inside harnesses, the apps and tools that run the models
- connecting to outside services

A free companion website, AIDBholiday.com, walks through each project step by step.

**Source video:** No URL was provided with the transcript.

## Prerequisites

- Familiarity with at least one major AI assistant (Claude, ChatGPT, or Gemini) and its project or workspace features.
- A basic idea of what agents and harnesses are, for example Claude Code or Codex as places where models run tasks.
- Some exposure to "vibe coding", which means building software by prompting AI, and to deployment and backend services such as GitHub, Vercel, and Supabase. This matters most for the software, game, and content projects.
- A general understanding of API keys and connecting external services, such as image or video generation APIs.
- Optional: wearables or health-data sources for the health coach project, and meeting-transcription tools for the personal brain project.

## Main Points

### 1. Why a holiday hack, and why now
- Last year's program was released on December 31, which left no time to use it over the break. Afterwards, people returned saying the new agent tools (Opus 4.5, Claude Code, GPT-5.2, Codex) had changed what they could do.
- This year the program is deliberately released *before* the break.
- The projects are meant to be about *you*, not your employer. They are things you would like to spend tokens on but have no time for during the year. Each one still teaches skills that carry over to professional work.
- Every project asks the participant to "sit in the director's seat": decide the scope and bring their own opinions, rather than letting the AI steer.
- The six projects are starting points, not fixed instructions. Participants can use the companion site or any AI tool they like.

### 2. Project: AI health or life coach (presented by Nufar)
- Nufar has used Claude as a health coach for more than four months. In the past she tended to "ghost" human professionals. An AI coach can be tuned so that it never annoys, shames, or judges her, and its personality can be changed whenever it starts to grate.
- **Make it know you:**
  - your personality (for example, Nufar needs the reasoning and research behind every instruction)
  - your history: what worked and what didn't
  - objective measures: wearables, past race times, blood work
  - subjective daily check-ins
- **Set goals together:** short-term goals are recommended. Telling the AI you are an overachiever changes its tone, from pushing you harder to telling you to ease off.
- **Tune the personality:** choose tough love or a cheerleader, and correct its fixations. Nufar's coach was "obsessed about protein" at first until she told it to tone that down.
- **Infrastructure and habits:**
  - a persistent home, such as a project or a dedicated agent
  - check-ins that fit your life, whether automated morning reminders or on your own schedule
  - gamification: streaks, progress charts, possibly a custom mobile app
- **Make the research reliable:**
  - Name the sources you trust: meta-analyses, specific leading researchers, and studies of people comparable to you. Nufar asks for women of her age group, not young male athletes.
  - Specify how measurements are shown, for example a moving average instead of single data points.
- **Where it lives:** use whatever you already use. Nufar lives in Claude, so her coach is there. Others might use a personal agent, a mobile app, or a Claude home-screen widget. Nathaniel suggests trying all three (a Claude/ChatGPT project, a widget, and a separate app) as a way to compare the form factors now available.

### 3. Project: Content passion project (presented by Nathaniel)
- Producing content is Nathaniel's main use of AI, and his new long-form show *How We Got Here* has made that use much heavier. The show involves more research, animation, visuals, and a companion essay.
- He argues that models since around Opus 5.5, combined with image and video generation, have reached a point where people with no video experience can now make video. He does not expect video to become as universal as coding did after Opus 4.5, because coding is a "fundamental use case that unlocks other use cases". He does expect many more listeners to be using video by the end of 2027.
- **Steps:**
  1. **Topic:** pick something you would keep caring about. His example is Magic: The Gathering cube sets.
  2. **Medium:** long video, short videos, podcast, newsletter, livestream, or a mix. One main piece tends to gather supporting pieces around it. For learning, he recommends short-form vertical video because it has the most uses outside content creation.
  3. **Coordinator:** a main project inside an AI app. He describes a "monothread" approach, where one coordinator agent starts other threads as needed. This is how he runs *How We Got Here*. Traditional folder-based projects are an alternative.
  4. **Services:**
     - GitHub, Vercel, and Supabase for a companion site
     - GPT Image 2.6 through the API for images, because Claude has no image generation
     - FAL for video generation, because it offers many models for side-by-side comparison

     The coordinator agent can research and recommend these services for you.
  5. **Research and scripting:** he advises against letting AI write the script outright, since it is "still a tremendously bad writer" and won't capture your voice. Instead, ramble at it by voice and have it shape that into something that sounds like you. Tools mentioned: ChatGPT's native voice ("best in class"), Claude's voice (improving), and WhisperFlow.
  6. **Look and feel:** storyboards, images, and other visual assets.
  7. **Editing:** see the next section.
- **Editing is the job:** Nathaniel used to see editing AI output as an annoying cost. He now sees it as part of the work. The real choice is not old method versus new method with editing. It is new method with editing versus not making the thing at all.
- **Nufar's addition:** give the tool access through one aggregator such as OpenRouter. It can then compare outputs from several models, such as Nano Banana 3 for images, or different video vendors.

### 4. Project: Personal brain (presented by Nufar)
- A "second brain" is a personal context system that all your AI tools can read. Examples:
  - tracking commitments
  - a personal CRM for picking up conversations where they left off
  - personal playbooks
  - a full view of your workload before you take on more
- It should **not copy** information that already lives in other systems such as CRMs or ticketing tools. It should be truly personal, organized, and easy to reach.
- **Keep friction low.** If capturing or maintaining it is hard, it goes stale. Fix friction as soon as you notice it.
  - Nufar spends 5–10 minutes after important meetings processing the transcript and recording what she actually thought. For example, the transcript may say someone agreed while their body language said "hell no".
  - A friend with back-to-back meetings has an evening dog walk where her AI asks her questions about the day.
- **Structure:**
  - **Storage:** a folder, repo, synced drive, or a tool like Notion. The essential requirement is that your AI tools can access it.
  - **Index:** one line per file, each with a hyperlink. Nufar calls this the most important part.
  - **Scope:** work it out with a capable model, based on what the model already knows about you.
  - **Capture:** an initial one-time effort (brain-dump sessions by voice, or pointing the AI at your existing knowledge), then regular sweeps of Slack, email, and transcripts. Nufar does this weekly; others may need daily.
  - **Housekeeping:** automated processes that file raw notes, remove duplicates, and resolve contradictions so the brain does not go stale.
- Nathaniel notes that advanced users often do some version of this. One example is Allie Miller, who dictates for 2–20 minutes at the end of each day.

### 5. Project: Side Project HQ (briefly covered)
- AI is good at managing many moving parts and pulling them into one space with reminders, trackers, and visual organization.
- Nufar describes it as especially suited to people who feel behind. You take one scope, such as a side hustle, a home project, or a work project, and go step by step:
  1. scope the project with AI
  2. plan it properly
  3. create a persistent home where knowledge and decisions are tracked
  4. execute
- The goal is to learn to run something from start to finish with AI, using your own preferences and connected systems. That is more than using AI to write better emails.

### 6. Project: Build a game (presented by Nufar)
- Nufar argues that the latest generation of models (Opus 5.5, Astra, and Fable) lets anyone build games. These range from simple retro games to ones that previously only sophisticated studios could make.
- **Uses for games beyond pure fun:**
  - keeping an elderly relative mentally active
  - rehearsing a key stakeholder meeting, where you meet each stakeholder in turn and must win them over to progress
  - employee onboarding
  - annual code-of-conduct training
  - educational games for children
- **Example:** Nufar had Astra build, from a single prompt, a spelling-bee game for her daughter Shaked's English exam. It includes voice dictation and streaks.
- Nathaniel sees parents building games, tutors, and study tools for their children more than any other use. A smaller but growing group is turning internal guidance and guardrail processes into games.
- **For fun:** take a beloved childhood game and give it a different setting. Nathaniel has tested models by building an Eldritch Horror version of the 1980s/early-1990s MECC *Oregon Trail*. He suggests something like a GoldenEye 007 game with different characters. The main appeal is seeing how far capabilities have come.

### 7. Project: Software for an audience of one (both speakers)
- AI makes it possible to build software for one person, one family member, or one team. The idea is to find a single need and make the best possible product for it.
- **Nufar's example:** after repeated experiments, she has built a to-do list app that works for her and nobody else. Such software may serve a short purpose and be discarded, or it may keep improving.
- **Nathaniel's observation:** the line between "an app" and "a project inside Claude" is blurring. Software increasingly emerges from recurring, self-contained uses of AI rather than from a plan to build software.
  - He built a custom inline-editing CMS for the *How We Got Here* companion essays. Editors work directly on the live site, which visitors who are not signed in don't see.
  - He built a story tracker to rehearse how he would prepare for planned new content next year.

### 8. Resources and what comes next
- Every project is on the companion site, AIDBholiday.com, with detailed walkthroughs and, in some cases, ready-made prompts. Nathaniel bought the domain during the recording.
- An optional gallery for sharing projects may be added.
- A more formal, structured, forward-looking program for 2027 will be announced at the start of the year. The Holiday Hack itself is broad and "throws you into the deep end".

## Key Concepts

- **AIDB Holiday Hack:** a set of six optional, fun AI projects for the holiday break, each covering the full process of building with modern AI.
- **Harness:** the app or environment a model runs in, such as Claude Code, Codex, or a chat app's projects, which shapes how you interact with the model.
- **Thinking outside the harness:** building something that lives outside the AI app itself, such as a website or mobile app.
- **Hyper-personalization:** giving an AI detailed context about your personality, history, measurements, and preferences so its help fits you.
- **Personality iteration:** repeatedly adjusting an AI coach's tone and focus whenever it annoys you or you start avoiding it.
- **Monothread paradigm:** one coordinator agent or thread that starts sub-threads for individual tasks, an approach Claude Projects have adopted.
- **Coordinator agent:** the central AI thread that organizes a project and helps choose and connect services.
- **Anchor asset:** the main piece of content (for example, a long video) that supporting pieces form around.
- **Rambling at AI:** speaking unstructured thoughts by voice so the AI can shape them into content that keeps your voice.
- **OpenRouter / FAL:** aggregator services that give one point of access to many models, making it easy to compare image and video generation.
- **Personal brain (second brain):** a personal, AI-readable context system with an index, a defined scope, capture routines, and automated housekeeping.
- **Index file:** the brain's master list, one hyperlinked line per file, which lets AI tools find what they need.
- **Housekeeping:** automated maintenance that files raw notes, removes duplicates, and resolves contradictions so the brain stays current.
- **Side Project HQ:** a persistent AI workspace for scoping, planning, tracking, and carrying out a single project from start to finish.
- **Gamification:** turning non-game tasks such as exam prep, meeting rehearsal, onboarding, or compliance training into games.
- **Software for an audience of one (N=1 software):** software built for one person or a small group's specific need, possibly short-lived.
- **Vibe coding:** building software mainly by prompting AI models rather than writing code by hand.

## Summary

The AIDB Holiday Hack invites listeners to use the end-of-year break to build something fun, personal, and useful with AI. The hosts frame it as a lesson from the previous year, when people only discovered over the holidays how much agent tools had advanced. The six projects are an AI health or life coach, a content passion project, a personal brain, a Side Project HQ, a game, and software for an audience of one. The hosts present them less as separate exercises than as different ways into the same experience. That experience is picking and combining models, working inside modern harnesses, connecting outside services, and acting as the director who sets scope and adds personal judgment. The recurring advice is to fit the AI to your own life rather than the other way round:

- keep friction low
- give the AI rich personal context
- keep adjusting its behavior when it stops serving you
- accept that editing and refining AI output is part of the work, not a cost

The hosts close by inviting listeners to use the companion site at AIDBholiday.com, share what they build, and watch for a more structured 2027 program early in the new year.
