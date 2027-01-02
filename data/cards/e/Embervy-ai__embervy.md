# Embervy-ai/embervy

⭐ 12 · TypeScript · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/Embervy-ai/embervy) · [官网](https://embervy.ai) · 组织维护

**自托管服务器上给 AI agent 提供持久记忆与完整历史的运行层**

Embervy 把 agent 的记忆、身份、排序上下文与逐字历史放在模型之外，使同一 agent 可在自家 Brain harness 或 Claude Code 中运行，头部模型可在 Claude、ChatGPT、Gemini、Kimi、GLM 之间切换而不丢失记忆。核心机制：Cloudflare D1/Vectorize/R2 上的衰减排序记忆 worker（MCP）、向量+BM25 混合检索与 RRF 融合的归档 worker、上下文满时生成逐字 wake bridge 后重生。使用用户自有的 AI 订阅或 key，需自备服务器，明确不面向托管服务用户与 18 岁以下者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- substrate 无关的记忆核心：Cloudflare D1 + Vectorize + R2，MCP 协议，衰减排序
- 逐字保留全部对话并可检索，上下文满时 wake bridge 清切与秒级重生
- 向量（Vectorize）+BM25（FTS5）并行检索，RRF 融合后 cross-encoder 重排
- Resident/Sandbox 两种服务器运行模式及行动前审批卡片机制

## 适用场景

- 让编码 agent 跨会话保留项目决策、失败记录与已达成的共识
- 在自有服务器上运行一个可换头部模型的个人 agent 并通过手机 app 对话
- 更换模型或工具后 agent 记忆与身份不丢失的部署方案

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L147: **`shared/` — always required.** The substrate-independent core.
> L163: - **`Brain/`** — Embervy's own harness, and the way we recommend. It
> L185: - **Continuity across sessions** — when the context window fills, the

## 星数曲线

```mermaid
xychart-beta
    title "Embervy-ai/embervy 星数(近 5 点)"
    x-axis ["2026-12-14", "2026-12-18", "2026-12-20", "2026-12-30", "2027-01-02"]
    y-axis "stars" 3 --> 13
    line [4, 9, 11, 12, 12]
```

2026-12-14 4 → 2027-01-02 12（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `8be655d8cb6e` · [字段定义](../../DATASET.md)*
