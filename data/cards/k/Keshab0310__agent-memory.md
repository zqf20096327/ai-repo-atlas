# Keshab0310/agent-memory

⭐ 10 · Python · MIT · 推送 2026-04-02 · [GitHub](https://github.com/Keshab0310/agent-memory) · [官网](https://github.com/Keshab0310/agent-memory#readme) · 个人维护

**为多 Agent 系统压缩记忆以降低 LLM token 消耗的库与 Claude Code 插件**

agent-memory 将 LLM 工具输出压缩为结构化观察（observation），通过 SQLite + FTS5（可选 ChromaDB）的共享记忆总线在多 Agent 间共享上下文，并在每次调用前按 token 预算注入相关记忆。提供两种使用形态：Python SDK（pip 安装）与 Claude Code 插件（通过 marketplace 安装，经 PostToolUse/SessionStart hook 自动工作，暴露 4 个 MCP 工具）。插件按 Pro/Max/API/本地模型自动选择记忆预算档位；数据全部存储本地。支持 Anthropic prompt caching 断点设置与 Ollama/LM Studio 本地运行。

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

- 工具输出压缩为结构化观察，README 声称 66-94% token 节省
- SQLite + FTS5 共享记忆总线，跨 Agent 复用上下文
- 按 Pro/Max/API/本地模型自动选择记忆预算档位
- 以 Claude Code 插件或 Python SDK 两种形态提供

## 适用场景

- 多文件重构时避免 Claude Code 重复读取相同文件
- 跨会话保留调试发现与代码库结构理解
- 多个 Agent 并行研究时共享彼此的发现
- 用本地模型零 API 成本开发多 Agent 流程

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: agent-memory compresses raw LLM tool output into structured observations, shares context across agents via a memory 
> L17: agent-memory sits between your agents and their context window:
> L43: ### As a Claude Code Plugin

## 星数曲线

```mermaid
xychart-beta
    title "Keshab0310/agent-memory 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-09"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-06 10 → 2026-12-09 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `fdc1381a6dbb` · [字段定义](../../DATASET.md)*
