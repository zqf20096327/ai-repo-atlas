# winstonkoh87/Athena-Public

⭐ 662 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/winstonkoh87/Athena-Public) · [官网](https://winstonkoh87.com/athena/) · 个人维护

**为 LLM 编码代理提供本地持久记忆与治理层的工具**

以本地 Markdown/JSONL/SQLite 文件形式为无状态 LLM 代理保存记忆、任务上下文与决策账本，通过 /start、/end 等命令在 IDE 聊天面板中恢复与保存会话状态。提供 Python SDK 与两个 MCP 服务器：混合检索（BM25 FTS5 + 向量路由 + ONNX 重排）、记忆安全生命周期（TTL、污染隔离、遗忘）、量化决策筛查（MCDA、Kelly、蒙特卡洛）与红蓝对抗推演，并通过 PreToolUse hooks 阻止破坏性命令。支持 Claude Code、Antigravity、Cursor、Gemini CLI、VS Code 等多平台。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地优先的持久记忆：Markdown/JSONL 文件可 git 版本管理并跨 IDE 移植
- 5 通道 RRF 混合检索与 ONNX 批量重排，支持 local/auto/always 向量路由
- PreToolUse fail-closed hooks 阻止危险命令、密钥泄露与污染记忆写入
- 量化决策筛查与红蓝对抗推演引擎，输出 SHA-256 回执

## 适用场景

- 让编码助手跨会话记住项目架构、约束与过往复盘
- 本地保存代理状态，避免云数据库费用与厂商锁定
- 在多个 IDE/模型间切换而不丢失记忆
- 对不可逆决策做结构化筛查与对抗推演

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Local-first memory, decision engine, and governance harness for AI agents — portable across any IDE.**
> L34: Athena moves the **memory, problem-framing, and decision layer to your machine**: plain Markdown and JSONL ledgers 
> L81: Athena is not just a prompt pack — it ships executable Python engines and two Model Context Protocol (MCP) servers 

## 星数曲线

```mermaid
xychart-beta
    title "winstonkoh87/Athena-Public 星数(近 15 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17"]
    y-axis "stars" 621 --> 662
    line [624, 627, 630, 648, 649, 652, 654, 655, 656, 658, 659, 658, 657, 659, 659]
```

2026-11-18 624 → 2026-12-17 659（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `db23b5dd93d6` · [字段定义](../../DATASET.md)*
