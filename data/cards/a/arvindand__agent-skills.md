# arvindand/agent-skills

⭐ 17 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/arvindand/agent-skills) · [官网](https://arvindand.hashnode.dev/why-i-reach-for-skills-before-mcp) · 个人维护

**为 AI 编码助手提供可复用的 Agent 技能集合**

面向 AI 编码助手的可移植技能集合，主要开发与测试目标是 Claude Code（使用其 hooks 与 context forking 特性），核心功能兼容 GitHub Copilot、OpenCode、Cursor 等 Agent Skills 兼容工具。包含 6 个技能：context7 文档查询、github-navigator（经 gh CLI 操作 GitHub）、maven-tools（JVM 依赖智能与 CVE/许可合规扫描）、release-review、skill-crafting 与 ui-ux-design，另提供 4 种 Claude 输出风格。技能按相关性自动激活，捆绑 Python 脚本仅用标准库，CI 在 Python 3.10/3.14 上验证。其他客户端的运行时兼容性未经验证，需手动行为检查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个技能：依赖智能、GitHub 操作、文档查询、发布审查、技能制作、UI/UX 设计
- 支持 Claude Code 插件安装与复制到 skills 目录两种方式
- 技能按提示词相关性自动激活，无需手动调用
- README 中论述 Skills 与 MCP 的取舍及混合模式（如 maven-tools）

## 适用场景

- 让 AI 助手在编码时自动查询最新的库文档
- 在 Claude Code 中通过技能完成 GitHub 操作与 PR 发布审查
- 为 JVM 项目做依赖版本检查、CVE 扫描与许可合规
- 创建、修复或校验自定义 agent 技能

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: Portable skills for AI coding assistants. Primarily tested with Claude Code and leverages Claude Code-specific featu
> L38: |github-navigator|GitHub operations via gh CLI with deep analysis mode|All GitHub operations + codebase analysis vi

## 星数曲线

```mermaid
xychart-beta
    title "arvindand/agent-skills 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-27"]
    y-axis "stars" 16 --> 19
    line [18, 17, 17]
```

2026-11-28 18 → 2026-12-27 17（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ff6ee26f6873` · [字段定义](../../DATASET.md)*
