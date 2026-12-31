# bug-ops/zeph

⭐ 75 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/bug-ops/zeph) · [官网](https://bug-ops.github.io/zeph/) · 组织维护

**面向长期工作的记忆优先 AI agent，单 Rust 二进制可本地/云端运行**

以记忆为核心的 CLI agent：内置分层记忆栈（工作上下文、情景、语义、类型化知识图谱），可跨会话回忆决策缘由而非仅最后消息。以约 12 MB 的单个 Rust 二进制分发，无 Python/Node/数据库依赖；支持 SQLite 持久化、多模型路由（5 种策略与自动降级）、SKILL.md 技能热加载与失败驱动自我改进，以及加密 vault、工具沙箱、提示注入检测与成本限额等安全机制。适合需要在本地或云端长期运行 agent 的开发者与团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分层记忆：工作上下文/情景/语义/类型化图谱四层并行
- 8 种 provider 开箱即用：Ollama、Claude、OpenAI、Gemini、Candle、OpenAI 兼容端点及两个去中心化网络
- 技能为 SKILL.md 文件，失败时由 LLM 重新生成并按 Wilson 分数排序
- 安全机制：age 加密 vault、OS 级沙箱、提示注入检测、每日成本上限

## 适用场景

- 让 agent 跨天、跨会话持续处理同一代码仓库的任务
- 通过 Telegram/Discord/Slack 机器人向团队提供 AI 助手
- 全离线环境下用本地模型运行 agent，数据不出本机
- 在多 provider 间自动路由以降低运行成本

## 场景标签

`AI 助手` `Agent 记忆` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  **A memory-first AI agent for long-running work — local, cloud, or decentralized.**
> L52: |An agent that survives long projects|SQLite conversation history, semantic recall, graph memory, session digests, 
> L109: Declare every provider once in `[[llm.providers]]`, then let Zeph route each task to the cheapest option that can 

## 星数曲线

```mermaid
xychart-beta
    title "bug-ops/zeph 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-09", "2026-12-12", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-31"]
    y-axis "stars" 67 --> 76
    line [68, 70, 71, 72, 73, 74, 75, 75]
```

2026-12-02 68 → 2026-12-31 75（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `10480e2f3459` · [字段定义](../../DATASET.md)*
