Focus on **LLM Agent Systems**, **Tool-Use Harnesses**, and **LLM Post-Training / Runtime Reliability**.

### Open-Source Contributions

| Project | PR | Status | Highlights |
| :--- | :--- | :--- | :--- |
| **modelscope/ms-swift** | [#10843](https://github.com/modelscope/ms-swift/pull/10843) | Merged | Align out-of-order parallel OpenAI/Anthropic tool responses by call ID (`v5`) |
| **modelscope/ms-swift** | [#10835](https://github.com/modelscope/ms-swift/pull/10835) | Merged | Fix unnormalized ROUGE-L thresholds (`10/20` → `0.1/0.2`) in `ToolbenchReward` |
| **infiniflow/ragflow** | [#23925](https://github.com/infiniflow/ragflow/pull/23925) | Merged | Stop retrying Agentic RAG model calls after wrapped `context.Canceled` |
| **morluto/rea** | [#22301](https://github.com/morluto/rea/pull/22301) | Merged | Truncate only over-budget agent failure summary fields and reuse unused budget |
| **anthropics/claude-agent-sdk-python** | [#1682](https://github.com/anthropics/claude-agent-sdk-python/pull/1682) | Open | Pass through valid JSON Schema dicts omitting `properties` in `@tool` |
| **pytorch/pytorch** | [#209346](https://github.com/pytorch/pytorch/pull/209346) | Open | Preserve `float64` precision for compiled optimizer step constants |

<sub>Selected root-cause bug reports: [langchain-ai/langgraph#10153](https://github.com/langchain-ai/langgraph/issues/10153) · [langchain-ai/deepagents#8611](https://github.com/langchain-ai/deepagents/issues/8611) · [pytorch/pytorch#209563](https://github.com/pytorch/pytorch/issues/209563) · [pytorch/pytorch#209564](https://github.com/pytorch/pytorch/issues/209564)</sub>

### Featured Project

- **[CLI_agent_harness](https://github.com/wang-yp-whu/CLI_agent_harness)** — Python CLI agent harness (Ollama / DeepSeek) with layered context budgeting, approval-gated workspace tools, checkpoint recovery, MCP stdio, semantic skill matching, and audited replay.
