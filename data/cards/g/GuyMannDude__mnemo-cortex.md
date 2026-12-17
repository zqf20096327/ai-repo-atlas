# GuyMannDude/mnemo-cortex

⭐ 162 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/GuyMannDude/mnemo-cortex) · [官网](https://projectsparks.ai) · 个人维护

**给 AI agent 提供持久本地记忆的 MCP 服务器**

以 MCP 服务器形式运行的 agent 记忆层：入库时由推理模型将记忆分为 Tier 1 分类笔记与 Tier 2 原始日志两级，分类失败时回退到 regex 打标并安排夜间重试；支持语义检索、带置信度阶梯的键值事实库、跨 agent 的 overnight dreaming 合并、USB 加密同步（可选 AES-256）以及防篡改的记忆账本。通过 stdio MCP 或 REST gate 接入，README 列出 Claude Desktop 一键 .mcpb 安装、非交互式 robot-install.sh 等多种部署路径，数据全部留在本地。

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

- 两级记忆分类：LLM 分类失败回退 regex 打标并不阻塞保存
- 带三态置信度的结构化事实库与防篡改 Memory Ledger
- 跨 agent overnight dreaming 与加密 USB courier 同步
- 面向多种 MCP 客户端与 ChatGPT Actions gate 的多路集成

## 适用场景

- 让 Claude Code/Claude Desktop 等 agent 跨会话记住上下文
- 多个 agent 之间共享记忆与事实
- 本地离线环境下保存与检索 agent 记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: MCP server
> L86: Mnemo Cortex gives AI agents persistent, local, cross-agent memory. It captures what happened, recalls what matters
> L131: **ChatGPT: supported via a gate, not MCP.** ChatGPT has no local/stdio MCP — its connectors call out from OpenAI's

## 星数曲线

```mermaid
xychart-beta
    title "GuyMannDude/mnemo-cortex 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-11-30", "2026-12-17"]
    y-axis "stars" 159 --> 163
    line [160, 161, 162, 162]
```

2026-11-18 160 → 2026-12-17 162（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `78af79199067` · [字段定义](../../DATASET.md)*
