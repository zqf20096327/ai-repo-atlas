# dyoshikawa/rulesync

⭐ 1,715 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/dyoshikawa/rulesync) · [官网](http://rulesync.dyoshikawa.com/) · 个人维护

**为 AI 编码工具统一生成规则、命令、MCP 等配置文件的 CLI**

Node.js CLI 工具，从统一的 AI 规则文件（.rulesync/）为多种 AI 开发工具自动生成配置文件，覆盖 rules、commands、MCP、ignore、subagents、skills 等功能类型。支持从既有配置（CLAUDE.md、.cursorrules 等）导入，可将配置直接在工具间转换；也可通过 init 创建示例规则与配置。安装途径包括 npm 全局安装、Homebrew tap 与单二进制脚本安装。README 维护了 70 余个目标工具的支持矩阵及弃用说明，如 ignore 功能由 permissions 取代、部分上游停更工具的兼容策略等。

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

- 从统一规则文件为多种 AI 编码工具批量生成配置
- 支持导入既有配置与工具间直接转换（rulesync convert）
- 覆盖 rules、commands、MCP、subagents、skills 等多种配置类型
- 支持 npm、Homebrew 与单二进制安装

## 适用场景

- 团队同时使用多个 AI 编码工具时统一维护规则文件
- 将 Cursor 规则转换为 Copilot/Claude Code 配置
- 导入存量 CLAUDE.md、.cursorrules 等配置到统一工作流

## 场景标签

 · 领域:开发者工具/AI 编码工具配置管理

## 证据(README 行号)

> L14: A Node.js CLI tool that automatically generates configuration files for various AI development tools from unified A
> L80: |Tool|rules|ignore|mcp|models|commands|subagents|skills|hooks|permissions|checks|workflows|
> L168: - ⚠️: Deprecated — still supported, but see the note below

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `f6a90cbd278f` · [字段定义](../../DATASET.md)*
