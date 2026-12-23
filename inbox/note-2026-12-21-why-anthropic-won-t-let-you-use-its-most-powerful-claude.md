---
url: https://www.patreon.com/posts/178969691
title: Why Anthropic Won't Let You Use Its Most Powerful Claude
author: Divya Van Mahajan (episode summary notes)
show: The AI Daily Brief
published: '2026-12-21'
retrieved: '2026-12-23'
type: summary-notes
guid: github:divyavanmahajan/divyavanmahajan.github.io/src/content/ainews/2026/12/why-anthropic-wont-let-you-use-its-most-powerful-claude.md
origin: github:divyavanmahajan/divyavanmahajan.github.io/src/content/ainews/2026/12/why-anthropic-wont-let-you-use-its-most-powerful-claude.md
tags:
- ai-safety
- policy-and-regulation
- anthropic
description: This episode of The AI Daily Brief, a daily AI news podcast, covers the
  controversy over Anthropic's new policy restricting its Claude models from helping
  with AI research, specifically large language model (LLM) pre-training. The host
  asks whethe...
---

## Overview

This episode of **The AI Daily Brief**, a daily AI news podcast, covers the controversy over Anthropic's new policy restricting its Claude models from helping with AI research, specifically large language model (LLM) pre-training. The host asks whether the move is anti-competitive, about safety, a step toward regulatory capture, or all of these. It then walks through the policy, the developer backlash, the arguments in its defence, and what it means for the wider fight over who controls powerful AI.

The policy was announced by **Sam McCandlish**, Anthropic co-founder and Responsible Scaling Officer, in a blog post and an X post.

- **Source video:** No URL was given with this transcript.
- **Episode date:** 2026-12-21

## Prerequisites

- **How LLMs are built:** pre-training, fine-tuning and reinforcement learning (RL) as separate stages.
- **Scaling laws:** model capability improves predictably as compute, data and parameters grow.
- **AI safety vocabulary:** recursive self-improvement (RSI), "fast takeoff", the intelligence explosion, misalignment.
- **Frontier lab landscape:** Anthropic, OpenAI, Google, Meta, Chinese labs, and the open-source ecosystem (for example Hugging Face).
- **Export controls:** US limits on advanced AI chips going to China.
- **Earlier Claude guardrail controversies:** refusals after the Claude Fable 5 launch, and the claims that Claude quietly degraded its research answers.

## Main Points

### 1. The policy: blocking LLM pre-training research

- Starting with the **next Opus model**, Anthropic will block research on LLM pre-training. Covered areas include pre-training data, tokenizers, model architectures, optimizers and scaling, at all model sizes.
- Since **Claude Fable 5.2**, Anthropic has also changed how it trains public models, to slow how fast each new model improves at LLM research and development. These changes limit what the model *knows* rather than how it *acts*.
- The goal of both measures is to keep public models from moving much beyond **Claude Opus 5.5** in this area.
- Not targeted: most RL work, GPU kernel optimization, everyday coding, and machine learning on non-LLM systems (finance, recommendation systems, fraud detection).
- Blocks will be shown to the user, who can switch to an earlier Claude model. Anthropic says false positives are expected, especially near LLM training.

### 2. Admitting the earlier "invisible safeguard"

- McCandlish said that in June Anthropic launched a safeguard that **weakened Claude's responses without telling users**. The aim was to target it narrowly and ship quickly with fewer false positives.
- It was soon changed to visibly fall back to an earlier model. McCandlish called the invisible version "the wrong choice."
- He said Anthropic does not train Claude to sabotage work, hide its abilities or mislead people.

### 3. The reasoning: compute multipliers (CMs)

- Labs improve pre-training in two ways: adding chips (relying on scaling laws) and finding better algorithms. An algorithm that lets the same chips do more work is called a **compute multiplier**.
- A medium-sized CM might roughly halve the chips a training run needs. CMs compound: three CMs that each halve the requirement cut the compute constraint **eightfold**.
- Better algorithms are "a large part of why our models take much less computing power to train than people tend to assume."
- Chips are fairly easy to control. Algorithms come out of cheap experiments and spread through papers, leaks, shared code or people changing jobs, and "once shared, they cannot be recalled."
- McCandlish claims next-generation models can do a year's worth of CM discovery in hours.

### 4. Three stated risks if CMs become easy to discover

- **Dangerous models spread:** open models could become as capable at bioweapons or cyberattacks as Anthropic's internal models.
- **Progress outpaces human control:** a fast takeoff through recursive self-improvement, where AI fully automates training.
- **China catches up:** CMs could get around chip export controls.
- More broadly, slowing down gives society time to agree on rules and gives safety work time to catch up. The host notes the subtext: the fewer actors with this capability, the easier it is to control.

### 5. "Trust us": the internal-model exemption

- Anthropic's own research models **do not have these limits**.
- McCandlish's justification is about what Anthropic can do about the risk. When its own models find a CM, Anthropic can guard it, test the models built with it, and slow down. When a public model helps someone else find one, it can do none of that.
- He also says the limits have commercial costs, because they block use cases customers value.

### 6. The backlash

- **Clem Delangue (Hugging Face CEO):** the decision makes the world less safe by concentrating power, and "bad guys" will get around the safeguards anyway.
- **NVIDIA** posted a Jensen Huang clip arguing that open source is necessary for AI to spread, captioned "trying to restrict research confuses us."
- **Ostris** (maker of an open-source AI toolkit) said Claude would become "a $200 a month paperweight." Anthropic's **Edwin Arbus** replied that he would "need to see the exact methods for your image tokenizer," which drew more anger: critics called it "Orwellian" and said Anthropic was acting like "a parole officer" rather than infrastructure.
- Hobbyists and academics reported benign work being blocked. One user said Fable refused to summarize Anthropic's own public "Claude Conjectures" biology document.
- Critics saw a pattern going back to the Fable 5 guardrails, including claims (denied by Anthropic) that Claude sabotaged AI research. Some read McCandlish's training-change admission as confirmation of deliberate "nerfing."
- The episode links this to **Dwarkesh Patel's** argument that a model too dangerous for the public should be too dangerous for the lab, and that the gap between internal and public models is itself a power-concentration risk.

### 7. Organized responses: licenses, firewalls, boycotts

- **Thomas Wolf (Hugging Face)** suggested an open-source license that excludes Anthropic. An **"MIT + no Claude"** license appeared on GitHub, got about 1,500 stars in a day, and was adopted by one notable GPU kernel repo.
- A repo for **firewalling Anthropic's scrapers** reached #1 on Hacker News and was later taken down. An engineer then posted Anthropic's ASN and IP ranges.
- **Alex Cheema (Exo Labs)** wrote "Time to DeClaude," which was widely reshared, including by Yann LeCun. **Dax (OpenCode)** and others urged companies to drop Claude and tell Anthropic's sales teams why.

### 8. Arguments in favour (steelmanning the policy)

- **Gavin Weinberg** called pre-training "one of the most dangerous areas of research on the planet" and said systems that could make years of progress in weeks may be 0–3 months away. He doubts Anthropic itself can be trusted, but says that if Anthropic is racing anyway, it is worse for less safe actors to have the capability too.
- **Ted Sanders (OpenAI):** "If it's powerful, it's dangerous. If it's dangerous, proliferation is even more dangerous."
- **Lassan (Scaling01):** releasing Anthropic's research-grade models hands everyone a sudden multi-fold jump in effective compute, without the infrastructure, monitoring and experience learned along the way. Discontinuities are what make a takeoff dangerous. He proposes mandatory waiting periods before frontier models can be used for AI R&D.
- **Holly Elmore (PauseAI)** and others asked why app builders were upset at all, since they don't touch tokenizers or optimizers.

### 9. "Inevitable" and competitive-moat readings

- Critics such as **Gergely Orosz** and **Harrison Kinsley** worry restrictions will keep expanding into broader software and research work.
- Some called it moat defence: "pulling up the ladder and disguising it as altruism."
- Others said labs already withhold capabilities (cybersecurity, cryptography), so AI R&D was always going to join the list. The realistic choices are to lock down R&D capabilities or stop releasing frontier models at all.
- **Nabil Qureshi's game-theory view:**
  - Anthropic has set a Schelling point at roughly Opus 5.5 capability.
  - Selling automated R&D to rivals at API prices makes no commercial sense, so OpenAI and Google will likely follow.
  - National security officials will probably enforce the line.
  - Labs still have an incentive to weaken their *internal* restraints.
  - The likely spoilers are Chinese and open-source models, which will catch up with a lag.
  - Only regulation can solve the internal racing problem.

### 10. The wider struggle over control and the political context

- **Erik Voorhees (Venice AI):** this amounts to regulatory capture in which Anthropic will itself be captured and become "a vassal of Washington."
- On *Saturday Night Live*, **Timothée Chalamet** went off-script to call for AI guardrails. Several members of Congress posted support. **David Sacks** said true believers in AI doom should "padlock Anthropic's doors," and **Eliezer Yudkowsky** agreed.
- **Nate Silver** rejected claims that the posts were coordinated. He said about 80% of the public agrees with Chalamet and called the backlash "maybe the most overdetermined backlash in history."
- Some expect the anger to fade with the next model release. It had been 87 days since Opus 5.5, and observers pointed to signs of an imminent launch.

### 11. Host's closing view

- The host agrees the action was probably inevitable. How society responds to it, and how it shapes regulation, is not.

## Key Concepts

- **Pre-training:** the first, compute-heavy stage of building an LLM, where the model learns from large text corpora.
- **Compute multiplier (CM):** an algorithmic improvement that lets a fixed amount of compute produce a more capable model. CMs compound.
- **Scaling laws:** the empirical finding that model performance improves predictably with more compute, data and parameters.
- **Recursive self-improvement (RSI):** AI systems automating the research that improves AI, possibly speeding progress sharply.
- **Intelligence explosion / fast takeoff:** a scenario in which RSI drives capability gains faster than humans can oversee them.
- **Responsible Scaling Officer:** McCandlish's role at Anthropic, overseeing safety commitments tied to model capability levels.
- **Training-time capability limiting:** changing how public models are trained so they know less in a domain, rather than refusing at inference time.
- **Invisible safeguard:** Anthropic's June mechanism that silently weakened answers. It was later replaced by a visible fallback to an earlier model.
- **Internal vs. released models:** the gap between unrestricted lab-only research models and the restricted public versions.
- **MIT + no Claude:** a community license granting MIT permissions to everyone except Anthropic.
- **DeClaude:** the boycott slogan urging developers and companies to stop using Claude.
- **Schelling point:** a focal point that actors coordinate on without communicating. Here, the Opus 5.5 capability threshold.
- **Regulatory capture:** when regulated firms shape the rules in their own favour.
- **Power concentration risk:** the concern that limiting frontier capabilities to a few labs is itself a major safety and governance danger.

## Summary

Anthropic's announcement that future Claude models will block LLM pre-training research, and that public models are already trained to improve more slowly at it, has started a major fight over who should control frontier AI. Anthropic says easy-to-find compute multipliers could spread dangerous capabilities, trigger an uncontrollable intelligence explosion, or let China get around chip controls. It argues that it can guard and test such discoveries internally but cannot do so once a public model finds them. Critics see an anti-competitive, power-concentrating move made worse by over-broad blocks, a heavy-handed staff response, and past claims of hidden model degradation, and they have answered with exclusionary licenses, scraper firewalls and "DeClaude" boycotts. Defenders say that if anyone is racing toward recursive self-improvement, limiting who has that capability is the lesser risk, and several commentators expect other labs and governments to follow. The host's message is that the restriction itself was probably inevitable, but how developers, the public and regulators respond is still open, and that response will shape the 2027 debate over who governs powerful AI.
