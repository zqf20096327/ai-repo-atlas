# dyoshikawa/rulesync

⭐ 1,716 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/dyoshikawa/rulesync) · [官网](http://rulesync.dyoshikawa.com/) · 个人维护

**为多款 AI 编程工具统一生成/转换配置文件的 CLI**

Node.js 命令行工具，从统一的 AI 规则文件（.rulesync/ 作为唯一事实源）为各类 AI 开发工具自动生成配置文件，覆盖 rules、ignore、MCP、commands、subagents、skills、hooks、permissions 等特性。支持直接导入现有配置（如 CLAUDE.md、.cursorrules）与一键跨工具转换（convert 命令），支持表格列出的约 70 个工具及 AGENTS.md 等开放标准。通过 npm、Homebrew tap 或独立二进制脚本安装，并设有特性弃用与迁移说明。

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

- 以 .rulesync/ 目录为唯一事实源，为约 70 个 AI 编程工具生成配置
- rulesync import 可从 CLAUDE.md、.cursorrules、copilot-instructions.md 等导入
- rulesync convert 无需 .rulesync/ 文件即可跨工具直接转换配置
- 支持 rules、ignore、MCP、commands、subagents、skills、hooks、permissions 等特性

## 适用场景

- 团队同时使用多个 AI 编程工具时统一维护一套规则文件
- 将现有 Cursor 规则一键转换为 Claude Code 与 Copilot 配置
- 初始化新项目时生成各 AI 工具的示例规则与配置骨架

## 场景标签

 · 领域:开发者工具/AI 编程基础设施

## 证据(README 行号)

> L14: A Node.js CLI tool that automatically generates configuration files for various AI development tools from unified A
> L76: The tables below show whether each tool supports a given feature (✅ = supported, blank = not supported). A ✅ means 
> L80: |Tool|rules|ignore|mcp|models|commands|subagents|skills|hooks|permissions|checks|workflows|

## 星数曲线

```mermaid
xychart-beta
    title "dyoshikawa/rulesync 星数(近 23 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 1594 --> 1726
    line [1605, 1608, 1610, 1619, 1622, 1629, 1630, 1633, 1637, 1640, 1649, 1655, 1660, 1662, 1663, 1669, 1674, 1680, 1687, 1691, 1697, 1710, 1715]
```

2026-11-13 1,605 → 2026-12-12 1,715（+110）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `09b1844f5bf7` · [字段定义](../../DATASET.md)*
