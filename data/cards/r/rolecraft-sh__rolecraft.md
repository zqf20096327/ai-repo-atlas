# rolecraft-sh/rolecraft

⭐ 98 · JavaScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/rolecraft-sh/rolecraft) · [官网](https://rolecraft-sh.github.io/rolecraft/) · 组织维护

**给 AI agent 管理技能与 MCP 服务器、安装前做安全扫描的 CLI**

面向使用 AI agent 的开发者的技能管理 CLI：从本地目录、GitHub/GitLab/SSH 或 npm 安装 skill，并将其声明的 MCP 服务器一并安装；每次安装前运行静态安全扫描（prompt 注入、命令注入、混淆代码、凭据窃取），按 0–100 打分并分级放行/确认/阻断。支持 91 个 agent（66 个已验证）、profile 多 agent 配置、lockfile 的 CI 重装、技能测试与 shell 补全。零运行时依赖，仅需 Node.js ≥22；README 明确列出限制：扫描是正则匹配，不解析自然语言语义，--dry-run 不扫描，部分来源的 MCP 服务器不扫描。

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

- 安装前静态安全扫描，按 0–100 分分级为 SAFE/REVIEW/DANGER
- 支持 91 个 agent（66 个已验证）的技能与 MCP 服务器统一管理
- 零运行时依赖，仅用 Node.js 内置模块
- 提供 Node.js API、profile 配置系统与 CI 就绪的 lockfile 重装

## 适用场景

- 在多个 AI agent 之间统一安装、同步和移除技能
- 安装社区 skill 前自动筛查注入与凭据窃取模式
- 在 CI 中用 lockfile 校验技能内容一致性

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5:  The Security-First Skill Manager for AI Agents
> L60: - **91 agents** — opencode, claude-code, cursor, copilot, aider, oh-my-pi, and more
> L64: - **MCP + Skills** — install skills and their MCP servers in a single command

## 星数曲线

```mermaid
xychart-beta
    title "rolecraft-sh/rolecraft 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-22", "2027-01-01"]
    y-axis "stars" 97 --> 100
    line [99, 98, 98]
```

2026-12-03 99 → 2027-01-01 98（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `41f04d91d1a9` · [字段定义](../../DATASET.md)*
