Focus on **LLM Agent Systems**, **Tool-Use Harnesses**, and **LLM Post-Training / Runtime Reliability**.

### Open-Source Contributions

#### Merged

| Project | PR | Highlights |
| :--- | :--- | :--- |
| [**modelscope/ms-swift**](https://github.com/modelscope/ms-swift)<br>[![Stars](https://img.shields.io/github/stars/modelscope/ms-swift?style=flat-square&label=%E2%98%85&labelColor=24292f&color=57606a)](https://github.com/modelscope/ms-swift) | [#10843](https://github.com/modelscope/ms-swift/pull/10843) | Align out-of-order parallel OpenAI/Anthropic tool responses by call ID (`v5`) |
| [**modelscope/ms-swift**](https://github.com/modelscope/ms-swift)<br>[![Stars](https://img.shields.io/github/stars/modelscope/ms-swift?style=flat-square&label=%E2%98%85&labelColor=24292f&color=57606a)](https://github.com/modelscope/ms-swift) | [#10835](https://github.com/modelscope/ms-swift/pull/10835) | Fix unnormalized ROUGE-L thresholds (`10/20` → `0.1/0.2`) in `ToolbenchReward` |
| [**infiniflow/ragflow**](https://github.com/infiniflow/ragflow)<br>[![Stars](https://img.shields.io/github/stars/infiniflow/ragflow?style=flat-square&label=%E2%98%85&labelColor=24292f&color=57606a)](https://github.com/infiniflow/ragflow) | [#23925](https://github.com/infiniflow/ragflow/pull/23925) | Stop retrying Agentic RAG model calls after wrapped `context.Canceled` |
| [**morluto/rea**](https://github.com/morluto/rea)<br>[![Stars](https://img.shields.io/github/stars/morluto/rea?style=flat-square&label=%E2%98%85&labelColor=24292f&color=57606a)](https://github.com/morluto/rea) | [#22301](https://github.com/morluto/rea/pull/22301) | Truncate only over-budget agent failure summary fields and reuse unused budget |

#### Open

| Project | PR | Highlights |
| :--- | :--- | :--- |
| [**anthropics/claude-agent-sdk-python**](https://github.com/anthropics/claude-agent-sdk-python)<br>[![Stars](https://img.shields.io/github/stars/anthropics/claude-agent-sdk-python?style=flat-square&label=%E2%98%85&labelColor=24292f&color=57606a)](https://github.com/anthropics/claude-agent-sdk-python) | [#1682](https://github.com/anthropics/claude-agent-sdk-python/pull/1682) | Pass through valid JSON Schema dicts omitting `properties` in `@tool` |
| [**pytorch/pytorch**](https://github.com/pytorch/pytorch)<br>[![Stars](https://img.shields.io/github/stars/pytorch/pytorch?style=flat-square&label=%E2%98%85&labelColor=24292f&color=57606a)](https://github.com/pytorch/pytorch) | [#209346](https://github.com/pytorch/pytorch/pull/209346) | Preserve `float64` precision for compiled optimizer step constants |
| [**can1357/oh-my-pi**](https://github.com/can1357/oh-my-pi)<br>[![Stars](https://img.shields.io/github/stars/can1357/oh-my-pi?style=flat-square&label=%E2%98%85&labelColor=24292f&color=57606a)](https://github.com/can1357/oh-my-pi) | [#23889](https://github.com/can1357/oh-my-pi/pull/23889) | Enforce plan-mode guard, `restrictedFolders`, and delimited URL write tiers in `ast_edit` |
| [**Niko1221/Strata**](https://github.com/Niko1221/Strata)<br>[![Stars](https://img.shields.io/github/stars/Niko1221/Strata?style=flat-square&label=%E2%98%85&labelColor=24292f&color=57606a)](https://github.com/Niko1221/Strata) | [#10641](https://github.com/Niko1221/Strata/pull/10641) | Ignore `<tool_call>` inside `<think>` blocks and abort malformed call names in `Ling32Dialect` |

<sub>Selected root-cause bug reports: [langchain-ai/langgraph#10153](https://github.com/langchain-ai/langgraph/issues/10153) · [langchain-ai/deepagents#8786](https://github.com/langchain-ai/deepagents/issues/8786) · [pytorch/pytorch#209563](https://github.com/pytorch/pytorch/issues/209563) · [pytorch/pytorch#209564](https://github.com/pytorch/pytorch/issues/209564)</sub>

### Featured Project

- **[CLI_agent_harness](https://github.com/wang-yp-whu/CLI_agent_harness)** — Python CLI agent harness (Ollama / DeepSeek) with layered context budgeting, approval-gated workspace tools, checkpoint recovery, MCP stdio, semantic skill matching, and audited replay.
