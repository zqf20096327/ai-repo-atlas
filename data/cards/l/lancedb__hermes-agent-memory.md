# lancedb/hermes-agent-memory

⭐ 11 · Python · Apache-2.0 · 推送 2026-06-15 · [GitHub](https://github.com/lancedb/hermes-agent-memory) · 组织维护

**给 Hermes Agent 提供基于 LanceDB 的长期记忆插件**

面向 Hermes Agent 的记忆 provider 插件：在工作区作用域的 LanceDB 表中存储从会话中抽取的事实，并向 agent 暴露 recall/remember/read/forget 四个工具。召回默认用 OpenAI 嵌入的向量 ANN，可配置切换为向量+BM25 的混合模式（RRF/线性/cross-encoder 融合）。整个记忆库运行在 Hermes 的 Python 进程内，无需外部记忆服务；嵌入通过 OpenAI 兼容 API 调用。要求本机已安装 Hermes Agent 与 LLM API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 向 agent 暴露 lancedb_recall/remember/read/forget 四个记忆工具
- 默认向量召回，可配置 hybrid 模式（RRF/linear/cross-encoder 三种融合）
- 会话压缩前与会话结束时由辅助 LLM 抽取持久事实
- 按工作区标签隔离记忆，并提供可预览的两步删除

## 适用场景

- 让 Hermes Agent 跨会话记住用户偏好与持久事实
- 为 agent 工作区配置可检索的长期记忆存储
- 需要混合检索（向量+BM25）的 agent 记忆召回

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: LanceDB-backed memory provider plugin for Hermes Agent.
> L5: Embeds a workspace-scoped LanceDB table at `~/.hermes/lancedb/memories.lance` and exposes four tools to the agent: `
> L37: - Hermes Agent installed locally

## 星数曲线

```mermaid
xychart-beta
    title "lancedb/hermes-agent-memory 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-23", "2026-12-25"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-10 10 → 2026-12-25 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `a2b2f4917e36` · [字段定义](../../DATASET.md)*
