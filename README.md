<div align="center">

<img src="assets/searchbridge.svg" width="96" alt="SearchBridge">

# SearchBridge

**When should conversational assistants search the web, and who should decide?**<br>
SearchBridge rethinks web search invocation as an intent routing problem,<br>
enabling independently trainable search decisions while balancing retrieval accuracy, latency, and cost.

[![Paper PDF](assets/paper.svg)](SearchBridge.pdf) ![EACL 2027](assets/eacl.svg) [![Stars](https://img.shields.io/github/stars/guochenmeinian/SearchBridge?style=social)](https://github.com/guochenmeinian/SearchBridge) [![Last commit](https://img.shields.io/github/last-commit/guochenmeinian/SearchBridge)](https://github.com/guochenmeinian/SearchBridge/commits/main) [![PRs welcome](assets/prs.svg)](https://github.com/guochenmeinian/SearchBridge/pulls)

**[📄 Paper](SearchBridge.pdf)** · **[🧩 Architecture](#how-searchbridge-works)** · **[📊 Results](#results)**

</div>

> **SearchBridge: Adaptive Web Search Invocation for Intent-Based Conversational Assistants**<br>
> Chenmeinian Guo and Miaoyuan Shi · *EACL 2027 Industry Track*

## 📰 News

🎉 SearchBridge was conditionally accepted to the **EACL 2027 Industry Track**. We’ve submitted the [camera-ready paper](SearchBridge.pdf).

## Why native web search breaks down in voice assistants

In spoken interaction, tail latency matters far more than averages—a few seconds of silence makes a user wonder whether the robot heard them. Leaving search invocation to a hosted dialogue model’s native web search creates three production problems:

- **Painful tail latency:** On turns that needed *no* search, median API latency looked fine (`1.27 s`), but **p90 spiked to `4.14 s`**—every unnecessary search added **3.74 s** on average.
- **Unstable and inaccurate routing:** On 1,290 real-product turns, native routing achieved **81.40%** accuracy with a **10.56%** over-search rate. Worse, across 8 repeated runs on the *exact same* dialogue histories ($T=0.9$), any two runs disagreed on **114–154 decisions** (~9%–12% flip rate).
- **No ownership or flywheel:** When one black-box API call jointly handles search invocation, safety rules, persona, and response generation, failures are hard to attribute, prompts interfere with each other, and routing errors cannot be systematically mined to improve the system.

## How SearchBridge works

SearchBridge **decouples web search invocation from response generation** and merges it into the intent router that already runs on every request—adding **zero extra model calls**.

![SearchBridge routes each spoken request through the intent router, then enables or skips web search before the response model replies.](assets/Orbit-Green.png)

1. **Context-aware routing at zero extra hop**  
   The intent router checks whether the turn needs *new external evidence*, has *sufficient query conditions*, and is *permitted by policy*. For example, right after giving tomorrow’s Beijing forecast:
   - **“What about air quality?”** → **Search** (needs fresh info, location is clear)
   - **“Should I bring a jacket?”** → **No-Search · Answer** (answerable from existing context)
   - **“What about back home?”** → **No-Search · Clarify** (missing city — ask first instead of searching blindly)

2. **Lower latency & higher response quality via separated paths**  
   - **No-Search path:** Web search is disabled completely (cutting p90 latency by **45.9%**), and the prompt focuses purely on conversational continuity, empathy, and persona.
   - **Search path:** Web search is enabled with a focused instruction prioritizing factual accuracy and evidence grounding.  
   Separating the two lets factual lookup and companion chat be tuned independently without hurting each other.

3. **Explicit attribution & data flywheel**  
   Because every search decision is logged as a structured router action, false positives and false negatives can be audited directly, expanded via schema-guided multi-turn synthesis, and fed back into **SFT + DPO** to continuously sharpen the router—**without touching the downstream dialogue model**.

## Results

Evaluated on **1,290 real-product turns** from 26 beta-test households (243 turns for blinded human evaluation; 587 gold No-Search turns for paired latency replay):

| Metric | Production baseline | SearchBridge |
| --- | ---: | ---: |
| Search decision accuracy (1,290 turns) | 81.40% | **85.81%** |
| Over-search rate (587 No-Search turns) | 10.56% | **6.47%** |
| Run-to-run decision flips (1,290 turns) | 114–154 | **≤ 9** |
| P90 API latency on No-Search turns | 4.14 s | **2.24 s (−45.9%)** |
| Responses within 2 s (No-Search turns) | 80.4% | **88.6%** |
| Human-rated dialogue utility (5-point scale) | 3.60 | **3.91** |