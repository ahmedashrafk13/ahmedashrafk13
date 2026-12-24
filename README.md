# Ahmed Ashraf

I build systems around language models and measure whether they work. I study data science at NUST in
Pakistan and work with Python, TypeScript, PyTorch and Postgres.

[Portfolio](https://ahmedashrafk13.github.io) · [LinkedIn](https://www.linkedin.com/in/ahmedashrafk12)

## LLM systems

| Project | The problem | What I measured |
|---|---|---|
| [**Footnote**](https://github.com/ahmedashrafk13/footnote) · [demo](https://ahmedashrafk13.github.io/footnote/) | Question answering over company documents, where nobody may see an answer from a file they cannot open | 0 of 200 restricted articles reached a reader without access; 81% of sentences shown are fully supported by their quote |
| [**Turnpike**](https://github.com/ahmedashrafk13/turnpike) | One gateway for every team's model calls: budgets, provider outages, deployments | 500 callers racing for money that covers 100 calls never overspend; 0 of 366 streams lost during a Kubernetes rollout |
| [**Pawl**](https://github.com/ahmedashrafk13/pawl) | Agents that survive crashes without refunding a customer twice | 38 of 38 crash points recover to the exact result; 120 runs under 138 random kills, every charge made once |
| [**Wicket**](https://github.com/ahmedashrafk13/wicket) | Agents that read hostile text while holding real tools (MCP) | Injected attacks that succeed drop from 64% to 2%, and 91% of the work still gets done |
| [**Plumbline**](https://github.com/ahmedashrafk13/plumbline) · [demo](https://ahmedashrafk13.github.io/plumbline/) | Is the new prompt better, or was it noise? | A CI gate that [blocks a harmful prompt change](https://github.com/ahmedashrafk13/plumbline/pull/1) and [lets a harmless one through](https://github.com/ahmedashrafk13/plumbline/pull/2) |
| [**Agora**](https://github.com/ahmedashrafk13/agora-sim) · [demo](https://ahmedashrafk13.github.io/agora-sim/) | Thousands of agents, some driven by a model, in a simulation that can be replayed | The same run gives the same state hash on Linux, Windows and in the browser |

## Models, trained and served

| Project | What it is | Result |
|---|---|---|
| [**Second Look**](https://github.com/ahmedashrafk13/second-look) | A 0.5B model fine-tuned on a 4 GB laptop GPU to read receipts, which hands the doubtful ones to a larger model | 65% of receipts fully right, against 59% for the small model and 55% for the large one, at 43% of the large model's API cost |
| [**Interleave**](https://github.com/ahmedashrafk13/interleave) | An LLM inference server written from scratch: continuous batching, paged KV cache, prefix sharing, schema-constrained output | At 3 requests a second on a 4 GB laptop GPU, 156 tokens per second against 75 with static batching (one run); output identical to transformers on 50 of 50 prompts |
| [**LLM from scratch**](https://github.com/ahmedashrafk13/llm-from-scratch-agentic-rag) | Tokenizer, 37M-parameter transformer, pre-training, SFT and DPO, compared with a QLoRA fine-tune | DPO lifts held-out preference accuracy from 0.50 to 0.90. The model stays at chance on MMLU, as its size predicts. [Weights](https://huggingface.co/ahmedashrafk12/llm-scratch-37m) |
| [**Self-supervised vision**](https://github.com/ahmedashrafk13/ssl-vision-foundation) | SimCLR and masked autoencoders from scratch, tested on classification, segmentation and detection | The masked autoencoder wins on defect segmentation (Dice 0.815) and loses on CIFAR-10 |
| [**Recommender**](https://github.com/ahmedashrafk13/multimodal-recsys) | Image and text search, sequence models, re-ranking and bandits | Re-ranking beats popularity by 24% (p < 0.001); on a second dataset the gain is not established |
| [**SmogCast**](https://github.com/ahmedashrafk13/lahore-pm25-forecasting) | PM2.5 forecasts for Lahore, 6 to 24 hours ahead, with calibrated uncertainty | Blended with LightGBM, it beats LightGBM alone at 6 and 12 hours on a smog season neither had seen. With Zaid Abbasi |

## How I work

Each project states its limits and keeps the results that went against it: a semantic cache too
unreliable to turn on, a keyword search that added nothing once a reranker was in place, a stock
model that [could not predict returns](https://github.com/ahmedashrafk13/Stock_Market_Predictor).
