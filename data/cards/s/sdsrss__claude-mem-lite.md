# sdsrss/claude-mem-lite

⭐ 70 · JavaScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/sdsrss/claude-mem-lite) · 个人维护 · 中文 README

**给 Claude Code 加跨会话持久记忆的 MCP 插件**

以 MCP 服务器加 Claude Code 钩子运行的持久记忆系统，自动捕获会话中的编码决策、bug 修复与上下文，经 episode 批处理降低 LLM 调用次数，用 FTS5 BM25、同义词扩展、PRF、概念共现与 TF-IDF 融合做检索召回；数据存于单个本地 SQLite，无外部服务。依赖 Node.js（3 个 npm 包），面向 Claude Code 用户，README 自称是 claude-mem 的重构替代。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 钩子自动捕获七类生命周期事件，无需手动存记忆
- FTS5 BM25 检索配同义词扩展、PRF 与概念共现
- episode 批处理将 LLM 调用按 5-10 操作合并
- 单 SQLite 存储，敏感信息自动脱敏

## 适用场景

- 让 Claude Code 跨会话记住项目决策与修复方案
- 遇到 Bash 报错时自动召回相关的历史修复
- 为项目维护可检索的编码经验库

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: `claude-mem-lite` is a **persistent memory** (also called *long-term memory* or *cross-session context*) system for 
> L74: **When to pick which**: pick `mem0` if you need a memory layer for a non-Claude-Code app (your own agent, multiple 
> L108: - **Multi-provider LLM mode** -- Provider priority `ANTHROPIC_API_KEY` (direct Anthropic API) → `OPENROUTER_API_KE

## 星数曲线

```mermaid
xychart-beta
    title "sdsrss/claude-mem-lite 星数(近 6 点)"
    x-axis ["2026-10-31", "2026-11-06", "2026-11-08", "2026-11-19", "2026-12-02", "2026-12-03"]
    y-axis "stars" 66 --> 71
    line [68, 67, 68, 69, 70, 70]
```

2026-10-31 68 → 2026-12-03 70（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `a5850c560bed` · [字段定义](../../DATASET.md)*
