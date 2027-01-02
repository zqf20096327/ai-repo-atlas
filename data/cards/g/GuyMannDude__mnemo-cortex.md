# GuyMannDude/mnemo-cortex

⭐ 162 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/GuyMannDude/mnemo-cortex) · [官网](https://projectsparks.ai) · 个人维护

**给 AI agent 提供本地持久记忆的 MCP 记忆服务器**

以 MCP 服务器形式运行的开源 agent 记忆系统：保存时自动分类为两级（提炼笔记/会话日志），提供语义搜索、键值结构化事实（带置信度跟踪）、防篡改记忆账本、跨 agent 过夜整合（dreaming）、USB 加密同步与 agent 间消息总线（Disco-Bus）。通过 stdio MCP 接入 Claude Code/Claude Desktop、LM Studio、AnythingLLM、OpenClaw 等本地客户端；ChatGPT 因无本地 MCP，改经带鉴权的 REST 网关接入。分类调用失败时回退到正则打标并标记过夜重试。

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

- 保存时两级分类：Tier-1 智能笔记优先召回，Tier-2 原始日志默认排除
- 结构化键值事实存储，带三态置信度梯级与亚毫秒精确查找
- 跨 agent 过夜 dreaming 与 USB 加密 courier 同步（可选 AES-256）
- 为 ChatGPT 提供非暴露式双路由 REST 网关（bearer 鉴权、租户固定、限流）

## 适用场景

- 让多个 agent 共享同一份跨机器的持久记忆
- 给 Claude Desktop / LM Studio 等本地客户端接入语义记忆
- 把过大的记忆库整理为分类清晰的 recalled-first 结构
- 在无云端依赖的本地环境为 agent 保存与验证事实

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L86: Mnemo Cortex gives AI agents persistent, local, cross-agent memory. It captures what happened, recalls what matters
> L129: **Supported:** Claude Code, Claude Desktop, OpenAI Codex CLI, and **any local MCP client that speaks stdio transpo

## 星数曲线

```mermaid
xychart-beta
    title "GuyMannDude/mnemo-cortex 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 161 --> 163
    line [162, 162]
```

2026-12-04 162 → 2027-01-02 162（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `fc8f5df9bef9` · [字段定义](../../DATASET.md)*
