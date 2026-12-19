# dyoshikawa/rulesync

⭐ 1,744 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/dyoshikawa/rulesync) · [官网](http://rulesync.dyoshikawa.com/) · 个人维护

**为多种 AI 编码工具统一生成配置文件的 CLI**

Node.js CLI 工具：从统一的 AI 规则文件（.rulesync/ 目录）自动生成各类 AI 编码工具的配置文件，覆盖 rules、ignore、MCP、models、commands、subagents、skills、hooks、permissions 等类别，支持 80 余个目标工具（Claude Code、Cursor、GitHub Copilot、Codex CLI 等）。支持从现有配置导入（rulesync import）、跨工具直接转换（rulesync convert）与选择性生成。通过 npm、Homebrew 或单二进制安装，npm 路径需 Node.js 特定版本。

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

- 从统一规则文件生成 80+ 种 AI 编码工具的配置
- 支持 rules/MCP/commands/subagents/skills/hooks/permissions 等配置类别
- rulesync import 导入现有配置，rulesync convert 跨工具直转
- 提供 npm、Homebrew tap 与单二进制三种安装方式

## 适用场景

- 团队同时使用多种 AI 编码工具时统一维护一套规则
- 把 Cursor 的规则配置转换给 Copilot 和 Claude Code
- 把既有 AI 工具配置导入为 .rulesync/ 单一来源

## 场景标签

 · 领域:开发者工具/AI 编码工作流

## 证据(README 行号)

> L14: A Node.js CLI tool that automatically generates configuration files for various AI development tools from unified A
> L82: |Tool|rules|ignore|mcp|models|commands|subagents|skills|hooks|permissions|checks|workflows|

## 星数曲线

```mermaid
xychart-beta
    title "dyoshikawa/rulesync 星数(近 24 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 1620 --> 1749
    line [1630, 1633, 1637, 1640, 1649, 1655, 1660, 1662, 1663, 1669, 1674, 1680, 1687, 1691, 1697, 1710, 1715, 1716, 1725, 1724, 1726, 1732, 1735, 1739]
```

2026-11-20 1,630 → 2026-12-19 1,739（+109）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1c030e2ea442` · [字段定义](../../DATASET.md)*
