<img align="right" src="./portrait.png" alt="Ian Drobachevskii" width="168">

# Ian Drobachevskii

**Machine Learning Engineer** · 8+ years of commercial experience · CET / CEST  
[Email](mailto:yandrobachevsky@gmail.com) · [LinkedIn](https://www.linkedin.com/in/ian-drobachevskii-b14741452)

I build LLM agents and retrieval-augmented generation (RAG) systems. My background is in NLP. My current work focuses on helping employees find policy answers they can verify and complete service requests with an agent’s help.

I work with product owners to define requirements, run experiments, fine-tune models and evaluate answer quality in production. I also write Go services for inference routing and load balancing, build CI/CD checks that block model releases when quality drops, and prototype interfaces in React and TypeScript.

## Skills

- **Applied AI** — Python, RAG, LangGraph, agent workflows, MCP tools, tool calling, hybrid search, reranking, Qdrant, BM25
- **Training and evaluation** — PyTorch, Hugging Face Transformers, QLoRA, NLP, text classification, retrieval and LLM evaluation, Langfuse, scikit-learn
- **Serving and infrastructure** — Go, vLLM, FastAPI, SQL, PostgreSQL, Docker, Kubernetes, GitLab CI/CD, Redis, pytest
- **Frontend** — React, TypeScript

## Experience

### Johnson & Johnson

**Machine Learning Engineer, Internal Generative AI Platform** · Sep 2024 – present

- Cut median service ticket intake time from **6.4 to 3.7 minutes**. The LangGraph agent asks employees for missing details, drafts the ticket and submits it after their approval.
- Built a Go router that selects an 8B or 70B answer model after retrieval. The design targeted 60 requests per second on the same GPU budget and a p95 time to first token under two seconds. Automated retraining of the logistic regression router using LLM scores and expert spot checks in Langfuse.
- Fine-tuned Qwen3-8B with QLoRA, reducing policy answers with unsupported claims from **13.4% to 7.2%** on 320 held-out questions. Designed a shared grounding API for both answer models. On 300 labeled claims used for calibration, it achieved 95% recall at a 7% false-positive rate.
- Raised the policy assistant’s top-5 hit rate from **72.9% to 86.7%** on 512 labeled queries by combining BM25 and vector search with cross-encoder reranking.
- Built a query rewriter for follow-up questions that depend on earlier conversation turns. It preserved the user’s intent and all required policy details in 231 of 250 held-out cases (92.4%).

### AssemblyAI

**Machine Learning Engineer** · Feb 2023 – Aug 2024

- Cut median after-call documentation time by **31.4%** with an LLM agent that matched support calls to open CRM cases and drafted follow-up notes for review.
- Fine-tuned RoBERTa to check action statuses against the original speaker turns. The share of promised actions incorrectly marked complete fell from 12.8% to 5.6%.
- Clustered call reasons and alerted analysts to spikes with supporting quotes. Across 12 confirmed incidents, the alerts flagged recurring issues a median of eight hours before manual escalation.

*Tools included LeMUR, RoBERTa, Sentence Transformers, HDBSCAN and FastAPI.*

### Google Cloud

**Machine Learning Engineer, Contact Center AI** · Jul 2021 – Feb 2023

- Increased automated queue assignment coverage from **50% to 68%** while maintaining at least 95% accuracy on assigned chats. Refined Dialogflow CX intents and tested fallback thresholds on 500 held-out chats.
- Integrated Agent Assist article suggestions into a React and TypeScript interface, reducing the share of payment chats requiring a manual knowledge-base search by 22.9%.
- Cut median time to open the correct payment guide from **54 to 38 seconds** by analyzing repeat searches and working with support leads to split ambiguous guides and retire obsolete versions.

### Grammarly

**Machine Learning Engineer, Writing Assistance** · Sep 2019 – Jun 2021

### Booking.com

**Machine Learning Engineer, Language and Customer Support** · May 2018 – Aug 2019

## Education

- **University of Amsterdam** — Master’s degree in Artificial Intelligence, 2020–2022
- **HSE University, Moscow** — Bachelor’s degree in Computer Science, 2016–2020
