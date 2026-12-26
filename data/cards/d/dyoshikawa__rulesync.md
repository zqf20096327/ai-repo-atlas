# dyoshikawa/rulesync

⭐ 1,775 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/dyoshikawa/rulesync) · [官网](http://rulesync.dyoshikawa.com/) · 个人维护

**为多种 AI 编码工具统一生成配置文件的 Node.js CLI**

从统一的 .rulesync/ 规则文件出发，为 60 余种 AI 编码工具（Claude Code、Cursor、Copilot、Codex CLI 等）自动生成各自的配置文件，覆盖 rules、commands、MCP、subagents、skills、hooks、permissions 等特性，并支持从既有配置导入、工具间直接转换（convert）。提供 npm、Homebrew、单二进制三种安装方式，npm 包需 Node.js 22.22.2+。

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

- 统一 .rulesync/ 作为单一事实来源，自动生成各工具配置
- 支持 rules/mcp/commands/subagents/skills/hooks/permissions 等特性矩阵
- import 导入既有配置，convert 一键跨工具转换
- 提供 npm / Homebrew / 单二进制安装

## 适用场景

- 团队同时使用多个 AI 编码工具时统一维护一套规则
- 把 Cursor 规则迁移到 Copilot 和 Claude Code
- 从既有配置文件导入并纳入统一管理

## 场景标签

 · 领域:开发者工具/AI 编码生态

## 证据(README 行号)

> L14: A Node.js CLI tool that automatically generates configuration files for various AI development tools from unified A
> L82: |Tool|rules|ignore|mcp|models|commands|subagents|skills|hooks|permissions|checks|workflows|

## 星数曲线

```mermaid
xychart-beta
    title "dyoshikawa/rulesync 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1644 --> 1781
    line [1655, 1660, 1662, 1663, 1669, 1674, 1680, 1687, 1691, 1697, 1710, 1715, 1716, 1725, 1724, 1726, 1732, 1735, 1739, 1744, 1747, 1753, 1757, 1762, 1765, 1770]
```

2026-11-27 1,655 → 2026-12-26 1,770（+115）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `cf2090f11d3b` · [字段定义](../../DATASET.md)*
