# winstonkoh87/Athena-Public

⭐ 664 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/winstonkoh87/Athena-Public) · [官网](https://winstonkoh87.com/athena/) · 个人维护

**给 AI 编码代理加本地持久记忆与治理层，跨 IDE 使用**

Athena 以 Python 包形式提供持久化记忆、检索与治理层：将记忆与决策账本存为本地的 Markdown/JSONL/SQLite 文件并可用 git 管理，通过 /start、/end 等命令在不同 IDE 的 AI 聊天面板中恢复与保存会话状态。内置混合检索（BM25 FTS5 + 向量路由 + ONNX 重排）、定量决策筛查（MCDA/Kelly/Ruin）、对抗推演引擎与 PreToolUse 拦截钩子。支持 Claude Code、Antigravity、Cursor、Gemini CLI、VS Code 等宿主，另提供 0 代码的三文件启动模板用于网页版聊天。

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

- 本地 Markdown/JSONL 持久记忆，可跨 IDE 与模型迁移
- 5 通道混合检索：BM25 FTS5 + 向量路由 + ONNX 重排
- 定量决策筛查与对抗推演引擎，输出 SHA-256 回执
- PreToolUse 钩子拦截破坏性命令、密钥与污染记忆写入

## 适用场景

- 让编码代理在新会话中恢复上次的任务与架构约束
- 把个人项目知识沉淀为可版本管理的本地记忆库
- 对高风险决策跑定量筛查与红蓝对抗推演
- 在多个 IDE/模型之间切换而不丢失代理状态

## 场景标签

`知识库管理` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Local-first memory, decision engine, and governance harness for AI agents — portable across any IDE.**
> L34: Athena moves the **memory, problem-framing, and decision layer to your machine**: plain Markdown and JSONL ledgers 
> L81: Athena is not just a prompt pack — it ships executable Python engines and two Model Context Protocol (MCP) servers 

## 星数曲线

```mermaid
xychart-beta
    title "winstonkoh87/Athena-Public 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-30", "2027-01-02"]
    y-axis "stars" 655 --> 666
    line [656, 658, 659, 658, 657, 659, 662, 663, 664, 665, 665]
```

2026-12-04 656 → 2027-01-02 665（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `71480dc7363c` · [字段定义](../../DATASET.md)*
