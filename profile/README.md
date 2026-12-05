# RamirezAI Labs

Production AI that is measured, not just demoed. Every project here ships with its evaluation: retrieval metrics, LLM judges, red-team suites, and the negative results that shaped what got built.

Built by [Victor Ramirez](https://ramirezailabs.com): Director of Delivery, PDLC / Forward Deployed Engineering at Moody's Analytics, UC Berkeley MIDS.

## Live in production

| Project | What it shows |
|---|---|
| **AI-Vic** ([ramirezailabs.com](https://ramirezailabs.com)) · [eval methodology](https://github.com/ramirez-ai-labs/ai-vic-eval) | Hybrid RAG + 8 agentic tools on Cloudflare Workers AI. Nightly LLM-judge scoring, a 37-case retrieval eval, a 54-prompt red-team suite, and an index check that fails the build on drift. |
| [**latino-canon**](https://github.com/ramirez-ai-labs/latino-canon) · [live](https://latino-canon-web.ai-builders-studio-latinx.workers.dev) | Hybrid retrieval over a curated film catalog, gated by a 97-query golden set (recall@5 0.818) and a groundedness judge. Remote MCP server. $0/month on the free tier. |
| [**spanish-support-chatbot**](https://github.com/ramirez-ai-labs/spanish-support-chatbot) · [live](https://spanish-support-chatbot.pages.dev) | Spanish-language support assistant: cited answers per market, PII redaction before the model, an eval gate in CI. |

## Evals

- [**rag-eval-lab**](https://github.com/ramirez-ai-labs/rag-eval-lab) → [**gcp-rag-eval-lab**](https://github.com/ramirez-ai-labs/gcp-rag-eval-lab) → [**snowflake-rag-eval-lab**](https://github.com/ramirez-ai-labs/snowflake-rag-eval-lab): a 3-part learning path. Same Recall@k / Precision@k / MRR / groundedness core, three evaluation stacks.
- [**agent-eval-lab**](https://github.com/ramirez-ai-labs/agent-eval-lab): build a small agent, then test its tools, handoffs and guardrails. Runs free.
- [**ai-vic-eval**](https://github.com/ramirez-ai-labs/ai-vic-eval): the judge prompt, hard-case rubrics, and two negative results (a fine-tune and a reranker that didn't ship).
- [**chatbot-evaluation-system**](https://github.com/ramirez-ai-labs/chatbot-evaluation-system): pairwise LLM judging for comparing chatbot versions, with an audit trail.
- [**latam-genai-lakehouse-benchmark**](https://github.com/ramirez-ai-labs/latam-genai-lakehouse-benchmark): regional Spanish LLM evaluation on Databricks.

## Agents

- [**ai-operating-system**](https://github.com/ramirez-ai-labs/ai-operating-system): a planner turns one goal into parallel LangGraph workflows, exposed as MCP tools. Every output cites its source line. Runs with no API keys.
- [**edge-ai-agent-lab**](https://github.com/ramirez-ai-labs/edge-ai-agent-lab): agents, RAG and MCP tools on Cloudflare Workers.
- [**perplexity-research-agent**](https://github.com/ramirez-ai-labs/perplexity-research-agent): research with independently verified citations and isolated failure domains.

## Teaching

Workshop material from [Techqueria](https://techqueria.org) sessions on RAG, embeddings, agents and evals. Start with [**rag-eval-lab**](https://github.com/ramirez-ai-labs/rag-eval-lab) (fully offline) or [**ai-engineering-foundations**](https://github.com/ramirez-ai-labs/ai-engineering-foundations) (CS fundamentals mapped to AI systems).

## Elsewhere

[ramirezailabs.com](https://ramirezailabs.com) · [AI Builders: LatinX Edition podcast](https://rss.com/podcasts/ai-builders-latinx-edition/) · [Medium](https://medium.com/@vhr1975) · [LinkedIn](https://linkedin.com/in/victor-hugo-ramirez-mids)
