# dyoshikawa/rulesync

⭐ 1,762 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/dyoshikawa/rulesync) · [官网](http://rulesync.dyoshikawa.com/) · 个人维护

**为多种 AI 编码工具统一生成配置文件的 CLI**

Node.js CLI 工具：从统一的 .rulesync/ 规则文件自动生成各 AI 开发工具的配置文件，支持 rules、commands、MCP、ignore、subagents、skills 等特性，覆盖 Claude Code、Cursor、Copilot 等数十个工具，并单独列出 AGENTS.md 等开放标准。提供 init、import（从现有配置导入）、convert（工具间直接转换）等命令。安装方式含 npm、Homebrew tap 与免 Node.js 的单二进制脚本；ignore 特性声明弃用，转向 permissions。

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

- 从 .rulesync/ 统一规则生成数十个 AI 编码工具的配置文件
- import 命令从 CLAUDE.md、.cursorrules 等现有配置导入
- convert 命令在工具间直接转换配置而无需落地 .rulesync/ 文件
- 支持 rules/commands/MCP/subagents/skills/hooks/permissions 等多类特性

## 适用场景

- 团队用一套统一规则文件同步多个 AI 编码工具的配置
- 把已有 Cursor 规则一次性转换给 Copilot 和 Claude Code
- 把现有各工具配置导入到 .rulesync/ 作为唯一配置源

## 场景标签

 · 领域:开发者工具/AI 编码工作流

## 证据(README 行号)

> L14: A Node.js CLI tool that automatically generates configuration files for various AI development tools from unified A
> L78: The tables below show whether each tool supports a given feature (✅ = supported, blank = not supported). A ✅ means 
> L82: |Tool|rules|ignore|mcp|models|commands|subagents|skills|hooks|permissions|checks|workflows|

## 星数曲线

```mermaid
xychart-beta
    title "dyoshikawa/rulesync 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1628 --> 1774
    line [1640, 1649, 1655, 1660, 1662, 1663, 1669, 1674, 1680, 1687, 1691, 1697, 1710, 1715, 1716, 1725, 1724, 1726, 1732, 1735, 1739, 1744, 1747, 1753, 1757, 1762]
```

2026-11-25 1,640 → 2026-12-24 1,762（+122）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `17c6f69e52b4` · [字段定义](../../DATASET.md)*
