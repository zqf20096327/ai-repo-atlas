# dyoshikawa/rulesync

⭐ 1,735 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/dyoshikawa/rulesync) · [官网](http://rulesync.dyoshikawa.com/) · 个人维护

**为多种 AI 编码工具统一生成配置文件的 Node.js CLI**

从统一的 .rulesync/ 规则文件为多种 AI 开发工具自动生成配置文件，覆盖 rules、commands、MCP、ignore、subagents、skills、hooks、permissions 等特性，支持 Claude Code、Cursor、GitHub Copilot、Codex CLI 等数十个工具。提供 init 初始化、import 导入已有配置、convert 在工具间直接转换三种工作流。通过 npm、Homebrew tap 或 curl 安装脚本分发，另提供单二进制安装方式。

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

- 单一 .rulesync/ 源文件生成多种 AI 工具配置
- import 可从 CLAUDE.md、.cursorrules 等已有配置导入
- convert 支持工具间直接转换，无需中间文件
- 支持 rules/commands/MCP/subagents/skills/hooks 等多类配置

## 适用场景

- 团队在多种 AI 编码工具间保持统一的项目规则
- 把 Cursor 的规则迁移到 Claude Code 和 Copilot
- 为新项目快速初始化 AI 工具配置骨架

## 场景标签

 · 领域:开发者工具/AI 编码基础设施

## 证据(README 行号)

> L14: A Node.js CLI tool that automatically generates configuration files for various AI development tools from unified A
> L80: |Tool|rules|ignore|mcp|models|commands|subagents|skills|hooks|permissions|checks|workflows|

## 星数曲线

```mermaid
xychart-beta
    title "dyoshikawa/rulesync 星数(近 24 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 1611 --> 1743
    line [1622, 1629, 1630, 1633, 1637, 1640, 1649, 1655, 1660, 1662, 1663, 1669, 1674, 1680, 1687, 1691, 1697, 1710, 1715, 1716, 1725, 1724, 1726, 1732]
```

2026-11-18 1,622 → 2026-12-17 1,732（+110）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `845f52d0fced` · [字段定义](../../DATASET.md)*
