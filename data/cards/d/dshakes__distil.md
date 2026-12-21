# dshakes/distil

⭐ 21 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/dshakes/distil) · [官网](https://dshakes.github.io/distil/) · 个人维护

**为编码 Agent 提供 LLM 上下文压缩与成本审计的工具**

Distil 是一个面向编码 Agent 的上下文压缩与成本测量工具：通过 wrap 代理、独立 proxy/gateway、MCP server、进程内库四种方式压缩发给 LLM 的上下文，默认无损且每个被折叠字节可恢复；以账单美元与 Agent 下一步决策两个维度审计各压缩器（含自身与厂商自带压缩），用同被审（conformal）证书声明非劣性。在计量计费场景给出约 8.3–9.2% 的估算节省；在短任务基准上报告为成本中性，长会话结果不明确。零运行时依赖，提供 Python/TypeScript SDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 不破坏 provider 提示缓存的压缩不变式，本地存储保证字节可恢复
- 以真实账单校准的 hash-chained 回执与 shadow mode 告知压缩何时有害
- 19 个 Agent wrap 预设及 Anthropic/OpenAI/Azure/Gemini/Bedrock/Vertex 路由支持
- 框架钩子集成 LangChain/LangGraph/LiteLLM/AutoGen/LlamaIndex 等

## 适用场景

- 给计量计费的 Claude Code/Codex CLI 会话压缩工具输出并降低账单
- 审计不同上下文压缩器对 Agent 行为与成本的实际影响
- 在自有 Agent 循环中以库调用方式压缩消息列表
- 用 MCP server 让 Agent 压缩输出并按需取回原文

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L53: - **Referee your context tooling** — `distil audit` replays a capped sample of your own requests as a named compres
> L57: - **Run a proxy** — point any `base_url` client at it. Python, TypeScript, any language, any framework. Sync proxy,
> L60: - **Framework hooks** — LangChain · LangGraph · LiteLLM · Agno · Strands · AutoGen · LlamaIndex, in-process, no net

## 星数曲线

```mermaid
xychart-beta
    title "dshakes/distil 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-22 21 → 2026-12-21 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `60c948e22a5a` · [字段定义](../../DATASET.md)*
