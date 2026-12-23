# bug-ops/zeph

⭐ 73 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/bug-ops/zeph) · [官网](https://bug-ops.github.io/zeph/) · 组织维护

**面向长期工作的记忆优先 AI agent，单 Rust 二进制可本地/云端运行**

Zeph 是一个以记忆为核心的 CLI AI agent，单文件 Rust 二进制（约 12 MB），无 Python/Node/数据库依赖。围绕四层记忆（工作上下文、情景、语义、类型化知识图谱）组织长期工作，支持语义召回、会话摘要与目标感知压缩。提供商在 TOML 中统一声明后按五种策略路由到成本最低的可用模型；技能为 SKILL.md 文件，失败时由 LLM 重新生成并按 Wilson 分数排名。安全上提供 age 加密密钥库、OS 级沙箱、提示注入检测、SSRF 防护与每日成本上限。支持 CLI、TUI 仪表盘、Telegram/Discord/Slack 机器人与 MCP 工具接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四层记忆栈：SQLite 持久化、图记忆、信念边与双时态审计（A-MAC/MAGMA/BeliefMem/APEX-MEM）
- 八种提供商开箱即用（Ollama/Claude/OpenAI/Gemini/OpenAI 兼容端点/Candle/Gonka/Cocoon），五种路由策略
- 技能自学习：SKILL.md 热重载、7 语言失败检测、Wilson 分数自动升降级与回滚
- 安全纵深：age 加密密钥库、Landlock/Seatbelt 沙箱、17 模式提示注入检测、5 层 SSRF 防护

## 适用场景

- 在本地用 Ollama 离线运行一个不丢失上下文的编码/研究助手
- 接入团队 Telegram/Discord/Slack 作为带权限与审计的机器人助手
- 运行跨天、多工具调用的长任务（RAG、定时任务、多步计划、子 agent）
- 用图记忆回答"当初为什么做这个技术决策"类问题

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5:  **A memory-first AI agent for long-running work — local, cloud, or decentralized.**
> L43: |**Code with it**|Point Zeph at a repo. It reads files, runs commands, searches code, and answers with full project

## 星数曲线

```mermaid
xychart-beta
    title "bug-ops/zeph 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-09", "2026-12-12", "2026-12-21", "2026-12-23"]
    y-axis "stars" 65 --> 74
    line [66, 67, 68, 70, 71, 72, 73, 73]
```

2026-11-24 66 → 2026-12-23 73（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `7f89716e104e` · [字段定义](../../DATASET.md)*
