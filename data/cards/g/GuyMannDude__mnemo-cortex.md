# GuyMannDude/mnemo-cortex

⭐ 162 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/GuyMannDude/mnemo-cortex) · [官网](https://projectsparks.ai) · 个人维护

**为 AI agent 提供本地持久记忆的 MCP 记忆服务器**

Mnemo Cortex 是一个以 MCP server 形式运行的本地优先记忆系统，为 AI agent 提供跨会话持久记忆：保存时自动分类为 Tier-1 提炼笔记与 Tier-2 会话日志两层，召回时默认只返回 Tier-1；另提供语义搜索、带置信度阶梯的结构化事实库、防篡改记忆账本、agent 间消息总线（Disco-Bus）、跨 agent 过夜整合（Dreaming）与可选 AES-256 加密的 USB 同步。支持 Claude Code/Desktop、LM Studio、AnythingLLM 等任意 stdio MCP 客户端，ChatGPT 通过带鉴权的 REST 网关接入。安装指向 INSTALL.md 与非交互式 robot-install.sh。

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

- 双层记忆分类：提炼笔记优先召回，原始日志归档不挤占召回位
- 带置信度阶梯的结构化事实存储与防篡改记忆账本
- 跨 agent 过夜整合与 USB 离线同步（可选 AES-256，密钥不存于 U 盘）
- MCP server 形式，兼容任意 stdio 传输的本地客户端

## 适用场景

- 让多个 agent 共享同一份持久记忆与上下文
- 为 Claude Code 或 Claude Desktop 添加长期记忆
- 无云环境下在两台机器间用 U 盘同步 agent 记忆

## 场景标签

`Agent 记忆` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L9: MCP server
> L86: Mnemo Cortex gives AI agents persistent, local, cross-agent memory. It captures what happened, recalls what matters
> L129: **Supported:** Claude Code, Claude Desktop, OpenAI Codex CLI, and **any local MCP client that speaks stdio transpo

## 星数曲线

```mermaid
xychart-beta
    title "GuyMannDude/mnemo-cortex 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-27"]
    y-axis "stars" 160 --> 163
    line [161, 162, 162]
```

2026-11-28 161 → 2026-12-27 162（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `8f1600795a2e` · [字段定义](../../DATASET.md)*
