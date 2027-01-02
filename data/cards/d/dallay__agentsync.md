# dallay/agentsync

⭐ 93 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/dallay/agentsync) · [官网](https://dallay.github.io/agentsync/) · 个人维护

**面向开发者的多 AI 编码助手配置同步 CLI（符号链接）**

AgentSync 是一个便携式 CLI 工具，用符号链接把 AI 编码助手配置与 MCP 服务器同步到多个工具：将 `.agents/` 目录作为单一事实来源（source of truth），通过 `init` 创建或迁移配置、`apply` 创建/刷新符号链接、`status` 检查同步状态。支持 Claude Code、GitHub Copilot、Gemini CLI、Cursor、OpenAI Codex、Qwen Code、Kimi Code CLI、Kiro IDE、OpenCode、Kilo Code 等，可同步指令、命令、子代理、技能与 MCP 配置；对支持原生 `.agents/skills/` 发现的工具避免冗余链接，合并 MCP 配置时保留未托管服务器，且不修改用户级全局配置。安装途径包括 npm、cargo、go、二进制与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 `.agents/` 为单一事实来源，符号链接而非复制，变更即时传播
- 覆盖 14 种 AI 编码工具的配置路径（指令/命令/agents/skills）
- 提供 init/apply/status 的典型工作流
- MCP 合并保留未托管服务器，不修改用户级全局配置

## 适用场景

- 同一仓库中让 Claude Code、Cursor、Copilot 等共享一套 agent 配置
- 团队统一管理 MCP 服务器配置并分发到各工具
- 把已有分散的工具配置迁移到 `.agents/` 统一管理

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L22: A fast, portable CLI tool for synchronizing AI agent configurations and MCP servers across multiple
> L26: **How AgentSync works at a glance:** many AI tools expect different config locations, so AgentSync turns `.agents/`
> L66: AgentSync maintains a **single source of truth** in `.agents/` and creates symlinks where an agent

## 星数曲线

```mermaid
xychart-beta
    title "dallay/agentsync 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-16", "2026-12-22", "2026-12-23", "2027-01-02"]
    y-axis "stars" 83 --> 94
    line [84, 85, 86, 88, 89, 91, 92, 93, 93]
```

2026-12-04 84 → 2027-01-02 93（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `081671d7ef67` · [字段定义](../../DATASET.md)*
