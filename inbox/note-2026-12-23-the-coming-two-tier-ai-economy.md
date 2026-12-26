---
url: https://www.patreon.com/posts/179193190
title: The Coming Two-Tier AI Economy
author: Divya Van Mahajan (episode summary notes)
show: The AI Daily Brief
published: '2026-12-23'
retrieved: '2026-12-26'
type: summary-notes
guid: github:divyavanmahajan/divyavanmahajan.github.io/src/content/ainews/2026/12/the-coming-two-tier-ai-economy.md
origin: github:divyavanmahajan/divyavanmahajan.github.io/src/content/ainews/2026/12/the-coming-two-tier-ai-economy.md
tags:
- us-china
- ai-safety
- openai
description: This episode of The AI Daily Brief covers a growing shift in how frontier
  AI models are released. Labs are increasingly handing their most powerful models
  to a small group of hand-picked partners rather than releasing them to the public.
  The host ...
---

## Overview

This episode of **The AI Daily Brief** covers a growing shift in how frontier AI models are released. Labs are increasingly handing their most powerful models to a small group of hand-picked partners rather than releasing them to the public. The host is NLW (contact given on air as nlw@aidailybrief.ai). The main example is OpenAI's new **Voyager** program, which gives select companies and research organisations early access to a new model, **GPT-Ada**. The episode asks whether Voyager is a careful way to deploy very capable models step by step, or the start of a business model in which the public may never get those models.

The episode opens with a headlines segment on two policy fights in Washington: a package of chip export control bills that passed the House unanimously, and pressure from Senate Democrats to block NVIDIA's acquisition of Hugging Face. The host uses both as a lead-in to the main theme of who controls AI capabilities.

The thesis matters because, as the host argues, a lot of work now depends on AI access. That makes the labs' release decisions a question of who gets access, not just a product choice. The host predicts a **two-tier AI economy**: frontier capability goes to vetted partners in research-heavy industries, while the public gets older or more restricted models.

**Source video:** No URL was provided with the transcript.

---

## Prerequisites

- **The frontier AI labs:** a basic picture of OpenAI, Anthropic, Google, Meta and NVIDIA, and where each sits in the AI stack (hardware, models, platforms).
- **How labs make money from models:** the difference between selling tokens through APIs and subscriptions, and selling access or results through custom enterprise contracts.
- **US–China chip export controls:** why advanced GPUs such as NVIDIA Blackwell, chipmaking equipment, and remote access to compute are treated as strategic assets.
- **Antitrust basics:** what vertical integration is, and why regulators worry when a company controls several layers of a supply chain.
- **Open-source AI:** the role of platforms like Hugging Face in hosting and sharing open-weight models.
- **AI safety vocabulary:** terms such as recursive self-improvement (RSI), P(doom), catastrophic risk versus existential risk, and responsible scaling policies.
- **Recent model context:** a general idea of model generations mentioned in the episode (GPT-5.2, GPT-6 Astra, Opus 4.5, Opus 5.5) and Anthropic's restricted *Mythos* release earlier in the year.

---

## Main Points

### 1. Congress passes a sweeping chip export control package

- The House passed three bills **331–0**:
  - **AI Overwatch Act:** turns the controls on Blackwell chips into law rather than regulation, and requires the Commerce Department to notify Congress weeks before granting any licence.
  - **Chip Security Act:** sets a roadmap for anti-smuggling measures, including a way to geolocate advanced chips.
  - **Match Act:** requires allied nations to follow US standards on chip and fab controls, including a ban on servicing last-generation chipmaking equipment previously sold to China.
- An additional measure formalises a block on remote access to advanced chips and applies it to US-based data centres.
- The bills were originally part of the National Defense Authorization Act. Congress failed to pass the NDAA for the first time in 65 years, but lawmakers were unanimous on chip controls.
- Market reaction: NVIDIA fell 4.6% on Tuesday, and smaller AI stocks fell further.

### 2. International backlash and a possible presidential veto

- **Japan and the Netherlands**, which supply much of the world's chipmaking equipment, objected. Japan's Trade Minister Ryoshi Akazawa warned the package could undermine the principle that countries run export controls under their own sovereignty.
- **China's Commerce Ministry** called the measures a "frenzy of restrictions," criticised US "long-arm jurisdiction and coercion," and promised "resolute countermeasures."
- **President Trump** told the Wall Street Journal the bills would "likely cause a large-scale trade war." He argued for shielding only Blackwell and future elite chips and selling China everything else. He has not committed to a veto.
- Commerce Secretary Howard Lutnick testified that the remote-access loophole and an automatic entity-list rule for Chinese-owned subsidiaries had been traded away for rare-earth access in October 2025. The host notes this gives China reason to feel double-crossed.
- Reactions split:
  - **China hawks** welcomed the package. Chris McGuire (Council on Foreign Relations) praised the bipartisan effort and called for action on illegal chip access too.
  - **Tech investors** criticised it. Chamath Palihapitiya, Bill Gurley and Brad Gerstner warned of a trade war. Gerstner argued it would hand the Chinese market to Huawei.
  - **Kyle Chan (Brookings)** distinguished between withholding top chips and imposing a global tech blockade. He expects China to retaliate using its control of rare earths and magnets.

### 3. Senate Democrats target NVIDIA's acquisition of Hugging Face

- Senators Warren, Schumer, Cantwell and Schiff asked the DOJ to block the deal if it proves anti-competitive. They argued NVIDIA would become both owner of and seller in the open-source AI marketplace. The DOJ already had an investigation open (Reuters, October).
- An X community note on Warren's post said that funding open source is not anti-competitive and that money is needed to keep it neutral.
- **Clem Delangue (Hugging Face co-founder)** argued:
  - Hugging Face mainly provides open models that anyone can copy, fork or compete with.
  - NVIDIA committed to neutrality in its SEC filing.
  - The real concentration risk lies with the frontier labs.
  - Prolonged regulatory review is hurting open-source AI.
- **Evan Conrad (SF Compute)** said legislators have "no model" of the technology and are "firing randomly into the dark."
- The host offers three readings:
  1. Legislators don't understand the technology (Conrad's view).
  2. Political opportunism against a visible target.
  3. A good-faith but mistaken concern about power concentration. To an outsider, a hardware leader moving into software looks like classic vertical integration, even though US open source may need a deep-pocketed patron to compete with China and the closed labs.
- The host calls for better relationships between Washington and informed people in tech who aren't just the labs. They argue tech leaders' close alignment with Trump made that harder, and they invite congressional staffers of any party to reach out for help.

### 4. The pattern: new models come with conditions

- The host describes a recent pattern in which each new model release has a catch:
  - releases delayed, reportedly by US intelligence agencies, without public explanation;
  - new guardrails that block legitimate uses or flatten responses;
  - models withheld from the public and given only to selected partners.
- The first case of partner-only access was Anthropic's *Mythos* earlier in the year. It was restricted to give cyber defenders time to prepare their systems for its capabilities.

### 5. OpenAI's Voyager program and GPT-Ada

- **Voyager** is a program, not a model. It lets select companies and research organisations use OpenAI models before public release. OpenAI presents it as part of its **iterative deployment** philosophy and plans to co-develop capabilities with partners, some of them partner-specific.
- **GPT-Ada** (apparently named after Ada Lovelace) is the first Voyager model. Claimed results:
  - Meaningful improvements to already-optimised software.
  - More performance squeezed out of older GPUs.
  - CPU designs with **5× the throughput** of the reference design.
  - A Mazda vehicle body design with **over 9% less drag**.
  - Strong game-design and rendering results. Some came from a "candidate model for Voyager," which may preview capabilities several generations ahead.
  - **First place on Higgsfield's code-to-video leaderboard**, beating Opus 5.5 by more than 300 Elo points.
- **Rajan Agarwal (OpenAI post-training)** said highly intelligent models should be pointed at the hardest problems.

### 6. Noam Brown's poker-bot case study

- Noam Brown, who spent six years of his PhD on superhuman poker bots, said the Voyager model built a better one **in a weekend**. As far as he knows, it is the strongest heads-up no-limit Texas Hold'em bot ever made.
- His benchmark history for "build a poker bot":

  | When | Models | Result |
  |---|---|---|
  | January | GPT-5.2, Opus 4.5 | Could not build river solvers |
  | September | GPT-6 Astra | Built river solvers, but no decent full bot |
  | Now | Voyager model | First to succeed |

- **The research insight:** poker bots normally simplify the game by considering a fixed handful of bet sizes (for example ¼ pot, ½ pot, 1× pot). The model realised that the **value network**, which estimates expected winnings, also gives the **gradient of that estimate with respect to bet size**. It used that gradient to optimise which bet sizes to consider, while still converging on optimal bet/call/fold probabilities.
- Brown had written this problem off years earlier. He never suggested it, or any research direction. He only asked for "the world's best poker bot in 48 hours."
- He believes AI research ability today is roughly where LLMs were in math earlier this year, when they began solving open Erdős problems, and that it may follow a similar path.

### 7. Debate: early access, or a permanent split between haves and have-nots?

- **Lucas Beyer (Meta, formerly OpenAI)** was confused. OpenAI says the model passed full safety testing and has built-in safeguards, so why not offer it to all customers, or at least Pro or API users?
- **Tenebris** argued Voyager is mainly a move away from **token-based pricing toward customer-specific contracts**. They called it functionally the same as Anthropic's restrictions, and noted that pre-training and frontier R&D are excluded from its permitted uses.
- **David Shapiro** saw a clear difference. In his view Anthropic intends to keep its guardrails permanently, citing Sam McCandlish's statement that the safeguards apply from Opus 5.6 onward, while OpenAI's partner-first release is a step toward eventual public release.
- **The host's view:**
  - Shapiro may be right, but OpenAI hasn't actually said so.
  - OpenAI's wording is that it will "bring many of these capabilities to our broadly available models." That is different from releasing *this model*.
  - If OpenAI framed it as "controlled partner iteration now versus holding the model back for months," many would accept it. Without that clarity, frustration is fair.
- **Ricardo** argued that OpenAI's hand-picked companies will get AI the public can't use, and OpenAI wants a cut of what they win.

### 8. Arvind Narayanan's three-market thesis: consumer, enterprise, R&D

- Narayanan (Princeton; author of *AI as Normal Technology*) argues that the labs' puzzling behaviour makes sense if they are moving away from enterprise as their main source of value capture and toward the **R&D market**. He warns this is bad for safety evaluation and for power concentration.
- In his essay *How the AI Business Model is Evolving*, he proposes a three-way market split and predicts R&D revenue will overtake enterprise revenue, as enterprise has already overtaken consumer.
- **Why enterprise is hard for the labs:**
  - Models are being commoditised and token prices are collapsing.
  - In enterprise, "AGI has been achieved" in the sense that capability is no longer the bottleneck. The barriers are human, organisational and regulatory, and they change over decades.
  - That pace doesn't match how quickly labs need to show investors a return.
- **Why R&D is different** (chip design, drug discovery and biotech, materials science, energy, finance):
  1. Relative intelligence matters, so open models are no threat.
  2. Customers will pay far more to stay at the frontier.
  3. Token volumes are lower, so the labs need to keep prices from collapsing to the cost of inference.
  4. There are far fewer customers.
  - Conclusion: the rational strategy is to stop offering leading models through public APIs and pursue custom partnerships.
- **The host's fifth factor:** each new model will be harder to justify publicly to the US government. Controlled, observable deployment inside critical companies is an easier conversation.
- The host expects labs to shift from **selling the inputs of intelligence (tokens) to selling its outputs (results)**, especially now that Anthropic is public and needs continued revenue growth. They call the R&D emphasis "almost completely inevitable," though they do not expect labs to stop serving everyone else.

### 9. Doubts about Anthropic's training pause

- Axios reported that insiders consider Anthropic's training pause "largely hollow," because advanced AI research that will power its next models is continuing.
- What Anthropic announced:
  - a completed two-week test restricting a newly trained internal model from AI research;
  - more than 100 staff moved to safety and security work;
  - a six-week delay to a pre-training run.
- Critics compared the pause to closing for the holidays. One insider said that with recursive self-improvement advancing fast, a six-week pause is "meaningless."

### 10. A new middle ground in the AI safety debate

- The host notes the safety debate has long been polarised between pure accelerationism and "shut it all down." New voices are now trying to stake out a middle position for 2027.
- **Scott Wu (Cognition):**
  - AI safety is humanity's number one problem, and it is solvable with meaningful intervention and coordination.
  - He stresses he is not a "doomer or EA type," and says most researchers and tech leaders say the same in private.
  - He calls for open discussion with good faith assumed.
- **Dax (OpenCode)** objected that top-down solutions centralise control, which always corrupts. Wu replied that democracy's decentralisation must keep power in check, and that no guardrails at all is not the answer.
- **Dylan Field (Figma):**
  - Conversations with people at or near the frontier labs are "depressing AF."
  - There is a high risk of a temporary societal-level catastrophe in 2027, such as the financial system, power grid or internet going down for days. He distinguishes this from existential risk.
  - Common-sense safety measures (air-gapped training runs and evals, an off switch, humans in the loop) are "inconsistent at best" across labs.
  - His policy views:
    1. Lab employees should not freely use unreleased models outside a small set of legally permitted use cases.
    2. Today's top models should be designated under **ITAR** (International Traffic in Arms Regulations).
    3. In a world of recursive self-improvement, whoever leads will, without state intervention, compound intelligence faster than rivals and win monopolies wherever market share scales with intelligence. Current laws weren't written for that.
- The host shares these views not as an endorsement but to show an emerging chorus seeking common-sense AI policy, which they welcome.

### 11. Why AI labs feel different from ordinary private companies

- The labs' behaviour isn't surprising: Anthropic restricting use cases and OpenAI limiting its strongest models to a few partners both follow from their incentives.
- Normally, consumers can simply choose not to buy from a private company. With AI that is less and less true, because so much work now requires AI access.
- That puts the labs in an "uncomfortably powerful" position. It is why some call for treating them more like **public utilities**.
- The host agrees with Wu that assuming good faith will help, and expects 2027 to be extremely tense.

---

## Key Concepts

- **AI Overwatch Act:** Bill that turns controls on Blackwell chips into law and requires Commerce to notify Congress before granting licences.
- **Chip Security Act:** Bill setting a roadmap for anti-smuggling measures on advanced chips, including geolocation.
- **Match Act:** Bill requiring allied nations to adopt US standards on chip and fab export controls, including servicing restrictions on equipment previously sold to China.
- **Remote access loophole:** Getting the use of advanced chips through cloud or data-centre access instead of buying the hardware; the package formally blocks it.
- **Entity list:** US Commerce Department list of foreign entities subject to export restrictions.
- **Long-arm jurisdiction:** China's term for the US applying its laws to the conduct of other countries and companies.
- **Vertical integration (antitrust):** A company controlling several layers of a supply chain; here, NVIDIA expanding from hardware into open-source model distribution.
- **OpenAI Voyager:** OpenAI program giving select partners pre-release access to its models and co-developed capabilities.
- **GPT-Ada:** The first Voyager model. It is credited with hardware, engineering, software-optimisation and AI-research results, and also appears in the transcript as "GPT-8."
- **Iterative deployment:** OpenAI's stated approach of releasing capabilities gradually while monitoring their effects.
- **River solver:** A poker tool that computes optimal strategy for the final betting round.
- **Value network:** A neural network that estimates the expected value (winnings) of a game state.
- **Bet-size abstraction:** Simplifying no-limit poker by considering only a few bet sizes so the game becomes computationally tractable.
- **Erdős problems:** Open mathematical problems posed by Paul Erdős; used here as a benchmark for when LLMs began doing original math.
- **Consumer / enterprise / R&D market split:** Narayanan's three-way division of AI revenue, in which R&D is predicted to become the largest segment.
- **Selling inputs vs. outputs of intelligence:** Moving from charging per token to charging for, or sharing in, the results AI produces.
- **KYC (Know Your Customer):** Vetting customers' identities before granting access; here, applied to gated model access.
- **Recursive self-improvement (RSI):** AI systems speeding up the research that produces more capable AI systems.
- **Training pause:** Anthropic's announced six-week delay to a pre-training run, criticised as largely symbolic.
- **Catastrophic vs. existential risk:** Temporary society-wide disruption (e.g. grid or financial outages) versus threats to humanity's survival.
- **P(doom):** Informal shorthand for someone's estimated probability of catastrophic AI outcomes.
- **ITAR:** US regulations controlling the export of defence-related articles; proposed by Field for top frontier models.
- **AI labs as public utilities:** A policy view that AI providers are essential infrastructure and should be regulated more like utilities than ordinary private firms.

---

## Summary

The episode argues that AI is heading toward a two-tier economy in which the most capable models go to a small set of vetted partners instead of the public. OpenAI's Voyager program and its GPT-Ada model are the central example. The model's results are impressive, including CPU designs, aerodynamic gains, and a world-class poker bot built with an original research insight. But OpenAI has not committed to releasing that model publicly, which leaves room to read Voyager as early-access iteration or as a formal split between haves and have-nots. The host links this to Arvind Narayanan's thesis that labs will increasingly capture value through high-priced R&D partnerships rather than commoditised enterprise tokens, and adds that political pressure makes controlled deployment easier to justify. The headlines on chip controls and the NVIDIA–Hugging Face fight, the doubts about Anthropic's training pause, and new middle-ground safety voices like Scott Wu and Dylan Field all feed the same theme: AI capability and control are concentrating at a time when access to AI is becoming a necessity. That, the host argues, is why the labs are uncomfortably powerful, why some call for treating them like public utilities, and why the debate needs more good faith and clearer communication heading into a tense 2027.
