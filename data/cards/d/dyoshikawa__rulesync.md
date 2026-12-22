# dyoshikawa/rulesync

⭐ 1,753 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/dyoshikawa/rulesync) · [官网](http://rulesync.dyoshikawa.com/) · 个人维护

**为 AI 编码工具统一生成配置文件的 CLI**

一个 Node.js CLI，从统一的 AI 规则文件（.rulesync/ 目录）自动生成多种 AI 开发工具的配置文件，覆盖 rules、ignore、MCP、commands、subagents、skills、hooks、permissions 等特性。支持从已有配置（CLAUDE.md、.cursorrules 等）导入，支持不经 .rulesync/ 的直接转换模式；也提供全局模式、模拟模式与插件打包目标。通过 npm、Homebrew 或单二进制安装；npm 包需要特定版本 Node.js，后两种方式不需要。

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

- 从 .rulesync/ 单一来源生成 70+ 个 AI 编码工具的配置
- rulesync import 从 CLAUDE.md/.cursorrules 等既有配置导入
- rulesync convert 在工具间直接转换（如 Cursor→Copilot/Claude Code）
- 提供 npm、Homebrew tap 与单二进制三种安装方式

## 适用场景

- 在多个 AI 编码工具间维护一份统一的规则配置
- 把现有 Cursor/Claude Code 配置迁移到其他工具
- 团队为不同成员使用的 AI 工具统一生成规范文件

## 场景标签

 · 领域:开发者工具/配置管理

## 证据(README 行号)

> L14: A Node.js CLI tool that automatically generates configuration files for various AI development tools from unified A
> L76: ## Supported Tools and Features
> L82: |Tool|rules|ignore|mcp|models|commands|subagents|skills|hooks|permissions|checks|workflows|

## 星数曲线

```mermaid
xychart-beta
    title "dyoshikawa/rulesync 星数(近 25 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 1626 --> 1764
    line [1637, 1640, 1649, 1655, 1660, 1662, 1663, 1669, 1674, 1680, 1687, 1691, 1697, 1710, 1715, 1716, 1725, 1724, 1726, 1732, 1735, 1739, 1744, 1747, 1753]
```

2026-11-23 1,637 → 2026-12-22 1,753（+116）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `a69c6d03d704` · [字段定义](../../DATASET.md)*
