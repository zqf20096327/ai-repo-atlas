# XMUDeepLIT/Self-Context

⭐ 25 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/XMUDeepLIT/Self-Context) · [官网](https://self-context.github.io/) · 组织维护 · 中文 README

**面向长程 agent 的图式上下文自管理框架**

论文 Self-Context 的配套代码：在冻结 LLM 与其原生 harness 之间插入一个网关层，由工具调用型 LLM 自行决定记忆内容——历史管理将完整交互回合折叠为摘要笔记并可无损还原，图管理维护 goal/finding/hypothesis 等节点构成的可编辑工作图。通过更改 SDK base URL 接入，不改动模型权重与任务工具，支持 OpenAI 与 Anthropic 两种上游格式及 Python 直接嵌入。复现论文需下载模型权重、数据集与基准环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 历史折叠（T）+ 可编辑工作图（G）双机制，无需重训模型
- 以网关形式接入：仅需更改 OpenAI/Anthropic SDK base URL
- 快速开始 demo 离线运行，无需 API key、权重或数据集
- 提供 9 种方法在 3 个基准上的复现流程与第三方溯源清单

## 适用场景

- 为长程 agent 减少上下文噪声并保留可还原的原始线索
- 在不改动现有 agent 与工具的前提下接入上下文管理网关
- 复现论文中与多个上下文管理基线的对比实验

## 场景标签

`Agent 记忆` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Let a tool-using LLM decide what to remember, what to fold, and what to restore.** Self-Context is a graph-based p
> L76: Keep your agent and tools; change the SDK base URL to the Self-Context gateway. For an OpenAI-compatible upstream, 

## 星数曲线

```mermaid
xychart-beta
    title "XMUDeepLIT/Self-Context 星数(近 8 点)"
    x-axis ["2026-12-14", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28", "2027-01-02"]
    y-axis "stars" 18 --> 26
    line [19, 20, 21, 22, 23, 24, 25, 25]
```

2026-12-14 19 → 2027-01-02 25（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `5b50ef5df072` · [字段定义](../../DATASET.md)*
