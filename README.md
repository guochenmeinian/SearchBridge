<div align="center">

<img src="assets/searchbridge.svg" width="96" alt="SearchBridge">

# SearchBridge

**When should conversational assistants search the web, and who should decide?**<br>
SearchBridge rethinks web search invocation as an intent routing problem, enabling independently trainable search decisions while balancing retrieval accuracy, latency, and cost.

[![Paper PDF](assets/paper.svg)](SearchBridge.pdf) ![EACL 2027](assets/eacl.svg) [![Stars](https://img.shields.io/github/stars/guochenmeinian/SearchBridge?style=social)](https://github.com/guochenmeinian/SearchBridge) [![Last commit](https://img.shields.io/github/last-commit/guochenmeinian/SearchBridge)](https://github.com/guochenmeinian/SearchBridge/commits/main) [![PRs welcome](assets/prs.svg)](https://github.com/guochenmeinian/SearchBridge/pulls)

**[📄 Paper](SearchBridge.pdf)** · **[🧩 Architecture](#how-searchbridge-works)** · **[📊 Results](#training-and-results)**

</div>

> **SearchBridge: Adaptive Web Search Invocation for Intent-Based Conversational Assistants**<br>
> Chenmeinian Guo and Miaoyuan Shi · *EACL 2027 (Industry Track)*

## **📰 News**

- The camera-ready version is in preparation.
- 🎉 Our paper has been conditionally accepted to the **EACL 2027 Industry Track Conference**.

## 🧭 Why move the search decision upstream?

**A fast median can hide long pauses.** In a voice conversation, a few seconds of silence can leave someone wondering whether the robot heard them. On 587 turns that needed no web search, the cloud API completed half its responses within **1.27 seconds**, yet **one in ten took about 4.14 seconds or longer** (P90). In paired replay, avoiding an unnecessary search saved 3.74 seconds on average.

**Even identical inputs could lead to different search decisions.** In a separate consistency check, we ran the same set of requests through the cloud API eight times. Every pair of runs disagreed on whether to search on at least **12.6% of turns**. The same question could get a quick reply on one attempt and trigger a slow lookup on the next.

Moving the decision into the intent router lets us inspect and train the search policy separately from the dialogue model. This makes it easier to distinguish a routing error from poor search results or a misreading of the evidence.

## How SearchBridge works

Every turn already passes through an intent model that routes requests to tools such as memory and device controls. SearchBridge uses that same model to decide whether to enable web search on the **Converse** branch. The **Search Gate** below adds no extra model call. The cloud model still handles search execution and writes the reply.

![SearchBridge architecture](assets/WebSearchArc.png)

### One conversation, three possible follow-ups

Suppose the assistant has just given tomorrow’s forecast for Beijing. Each follow-up starts from that same conversation history.

| What the user asks | Search Gate | What the assistant does |
| --- | --- | --- |
| “What about the air quality tomorrow?” | On | Looks up a new forecast using Beijing from the conversation. |
| “Should I bring a light jacket then?” | Off | Uses the forecast it just gave to suggest what to wear. |
| “What about back home tomorrow?” | Off | Asks which city “back home” refers to before searching. |

The router needs to judge both **whether the answer requires new information** and **whether the conversation provides enough detail to search**. With search off, the response model can still choose between answering and asking a clarifying question.

### Training and results

We generated conversations across 12 domains, varying the follow-up while keeping the dialogue history fixed. Supervised fine-tuning (SFT) produced a cautious router that missed too many useful searches. Direct preference optimization (DPO) on 760 preference pairs across product functions, including 150 for web search, raised search recall from **63.87% to 79.80%**, with some increase in unnecessary searches.

Compared with the deployed system, the final router caught more necessary searches while making fewer unnecessary ones.

| Metric | Native routing | SearchBridge (SFT + DPO) |
| --- | ---: | ---: |
| Search decision accuracy | 81.40% | **85.81%** |
| Search recall | 74.68% | **79.80%** |
| Unnecessary search rate | 10.56% | **6.47%** |
| P90 response API latency | 4.135 s | **2.237 s** |
| Responses completed within 2 seconds | 80.4% | **88.6%** |

Routing metrics cover 1,290 turns from real product conversations. Latency metrics cover the 587 turns labeled as requiring no search and exclude intent model inference. See [Tables 1 and 4 in the paper](SearchBridge.pdf).

## **Citation**

- If this list or the taxonomy helps your work, please cite:
  ```
  TBD
  ```
