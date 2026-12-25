# dyoshikawa/rulesync

⭐ 1,765 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/dyoshikawa/rulesync) · [官网](http://rulesync.dyoshikawa.com/) · 个人维护

**为多款 AI 编码工具统一生成/导入配置文件的 CLI**

Node.js CLI 工具，从统一的 .rulesync 规则文件自动生成各类 AI 开发工具的配置文件，覆盖 rules、MCP、commands、subagents、skills、hooks、permissions 等特性。支持从既有配置（CLAUDE.md、.cursorrules 等）导入，提供 convert 命令在工具间直接转换配置。通过 npm、Homebrew tap 或独立二进制分发，支持项目级与全局级两种模式，并维护被弃用工具的冻结兼容目标。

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

- 统一规则文件生成 70+ AI 编码工具的配置
- import 命令从 CLAUDE.md/.cursorrules 等既有配置导入
- convert 命令无需 .rulesync/ 中间文件直接跨工具转换
- npm、Homebrew tap 与独立二进制三种安装方式

## 适用场景

- 团队同时使用多款 AI 编码工具时统一维护一份规则源
- 把现有 Cursor 规则迁移到 Copilot 和 Claude Code
- 在 CI 中自动同步各工具的 MCP 与 skills 配置

## 场景标签

 · 领域:开发者工具/AI 编码工具配置管理

## 证据(README 行号)

> L14: A Node.js CLI tool that automatically generates configuration files for various AI development tools from unified A
> L82: |Tool|rules|ignore|mcp|models|commands|subagents|skills|hooks|permissions|checks|workflows|

## 星数曲线

```mermaid
xychart-beta
    title "dyoshikawa/rulesync 星数(近 26 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 1638 --> 1776
    line [1649, 1655, 1660, 1662, 1663, 1669, 1674, 1680, 1687, 1691, 1697, 1710, 1715, 1716, 1725, 1724, 1726, 1732, 1735, 1739, 1744, 1747, 1753, 1757, 1762, 1765]
```

2026-11-26 1,649 → 2026-12-25 1,765（+116）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `44db615322d3` · [字段定义](../../DATASET.md)*
