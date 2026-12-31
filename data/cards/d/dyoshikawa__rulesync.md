# dyoshikawa/rulesync

⭐ 1,787 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/dyoshikawa/rulesync) · [官网](http://rulesync.dyoshikawa.com/) · 个人维护

**为多款 AI 编程工具统一生成规则/MCP/技能配置的 CLI**

Node.js CLI，从统一的 .rulesync 规则文件自动生成各类 AI 开发工具的配置文件，覆盖 rules、ignore、MCP、commands、subagents、skills、hooks、permissions 等特性；支持从既有配置（CLAUDE.md、.cursorrules 等）导入、一次性跨工具转换（convert），以及项目/全局/模拟三种模式。npm 包需 Node.js 22.x/24.x/26.x 指定版本，另有 Homebrew 与免 Node.js 的单二进制安装途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从统一源文件为 80+ AI 编程工具生成配置（rules/mcp/skills/hooks 等）
- rulesync import 从既有配置导入到 .rulesync/ 目录
- rulesync convert 无中间目录直接跨工具转换配置
- 支持 AGENTS.md 等开放标准，npm/Homebrew/单二进制三种安装方式

## 适用场景

- 团队在多个 AI 编程工具间共享同一份规则配置
- 将 Cursor 规则一键转换为 Copilot 与 Claude Code 格式
- 把现有 CLAUDE.md/.cursorrules 导入为统一规则源

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L14: A Node.js CLI tool that automatically generates configuration files for various AI development tools from unified A
> L82: |Tool|rules|ignore|mcp|models|commands|subagents|skills|hooks|permissions|checks|workflows|

## 星数曲线

```mermaid
xychart-beta
    title "dyoshikawa/rulesync 星数(近 26 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 1658 --> 1798
    line [1669, 1674, 1680, 1687, 1691, 1697, 1710, 1715, 1716, 1725, 1724, 1726, 1732, 1735, 1739, 1744, 1747, 1753, 1757, 1762, 1765, 1770, 1775, 1776, 1784, 1787]
```

2026-12-02 1,669 → 2026-12-31 1,787（+118）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `fa86d70512f4` · [字段定义](../../DATASET.md)*
