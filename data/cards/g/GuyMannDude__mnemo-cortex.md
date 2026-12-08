# GuyMannDude/mnemo-cortex

⭐ 162 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/GuyMannDude/mnemo-cortex) · [官网](https://projectsparks.ai) · 个人维护

**为 AI agent 提供本地持久记忆与跨 agent 共享的 MCP 记忆服务器**

以 MCP 服务器形式运行的本地记忆层：保存时自动分类（Tier 1 提炼笔记 / Tier 2 原始日志）、语义检索、结构化键值事实存储与置信度追踪、防篡改记忆账本、隔夜整合（dreaming）与 USB 加密同步（Cortex Stick）。支持 Claude Code/Claude Desktop（.mcpb 一键安装）及任意 stdio MCP 客户端；ChatGPT 通过鉴权网关接入而非 MCP。无云端依赖，需在用户自有机器上运行。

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

- 保存时智能分类为 Tier 1/Tier 2，默认召回仅返回提炼笔记
- 结构化事实键值存储，带三态置信度阶梯与审计历史
- 防篡改 Memory Ledger 与 verify 命令校验记录是否被更改
- USB 加密同步与 agent 间共享（Disco-Bus，A2A 兼容）

## 适用场景

- 让多个 agent 共享同一份本地记忆与上下文
- 为 Claude Desktop 一键添加持久记忆能力
- 给 ChatGPT Custom GPT 挂一个不暴露到公网的私有记忆库

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: MCP server
> L86: Mnemo Cortex gives AI agents persistent, local, cross-agent memory. It captures what happened, recalls what matters

## 星数曲线

```mermaid
xychart-beta
    title "GuyMannDude/mnemo-cortex 星数(近 5 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-21", "2026-11-30", "2026-12-08"]
    y-axis "stars" 158 --> 163
    line [159, 160, 161, 162, 162]
```

2026-11-08 159 → 2026-12-08 162（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 low · 依据 README sha `c720715b0e16` · [字段定义](../../DATASET.md)*
