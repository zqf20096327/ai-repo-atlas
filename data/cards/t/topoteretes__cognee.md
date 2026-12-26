# topoteretes/cognee

⭐ 34,177 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/topoteretes/cognee) · [官网](https://www.cognee.ai) · 组织维护

**给 AI agent 提供持久长期记忆的开源 SDK**

将文档、代码与会话内容摄取为可自托管的知识图谱，提供 remember/recall/forget/improve 四个操作，支持会话记忆蒸馏为长期知识。以 Python 包、CLI、REST API、Docker 镜像及 TypeScript/Rust SDK 形式提供；可接入 Claude Code、Codex、Cursor 等 MCP 客户端。配 LLM API key 可生成答案，无 key 时用本地 GLiNER 小模型在 CPU 上完成图抽取与段落检索。基于 Postgres 的统一存储为 demo 特性，生产版本需许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.5 天,年发版 92,296 位贡献者
- 涨星:近 1 天 **+56**(自 20261016 起算)
- 安装:pypi 包 `cognee` 月下载 86,048
- 平台:— · 协议:MCP / OLLAMA

## 能力要点

- remember/recall/forget/improve 四操作记忆 API，支持会话蒸馏
- 无 API key 时用本地 GLiNER 与嵌入模型在 CPU 运行
- 提供 Claude Code/Codex 插件及 MCP 服务器、REST API、TS/Rust SDK
- cognee 1.0 起可在单个 Postgres 实例上运行整个记忆层（demo 特性）

## 适用场景

- 为多轮 agent 保留项目上下文、决策与修正记录
- 把团队文档、工单、代码汇入共享知识图谱供检索
- 在没有付费 LLM key 的环境下用本地模型构建记忆库
- 从 Mem0/Letta/Zep 等导入既有记忆数据

## 场景标签

`Agent 记忆` `知识图谱` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L32:  Cognee is a free open-source AI memory platform that gives AI agents persistent long-term memory across sessions. 
> L83: Any provider works: Anthropic, Gemini, Azure OpenAI, AWS Bedrock, Ollama, OpenRouter and other OpenAI-compatible en
> L139: 4. **Understand.** `recall` picks a retrieval strategy for the question, pulls the relevant graph, vector or code 

## 星数曲线

```mermaid
xychart-beta
    title "topoteretes/cognee 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 33601 --> 34229
    line [33653, 33676, 33693, 33719, 33760, 33800, 33825, 33839, 33857, 33869, 33889, 33911, 33947, 33965, 33978, 33990, 34006, 34031, 34056, 34074, 34088, 34102, 34118, 34133, 34154, 34163, 34177]
```

2026-11-27 33,653 → 2026-12-26 34,177（+524）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `a85dfef80b23` · [字段定义](../../DATASET.md)*
