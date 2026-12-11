# dyoshikawa/rulesync

⭐ 1,710 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/dyoshikawa/rulesync) · [官网](http://rulesync.dyoshikawa.com/) · 个人维护

**为多种 AI 编码工具统一生成配置文件的 CLI**

Node.js CLI，从统一的 AI 规则文件（.rulesync/）自动生成各 AI 开发工具的配置文件，覆盖 rules、ignore、MCP、commands、subagents、skills、hooks、permissions 等特性。支持从既有配置（CLAUDE.md、.cursorrules 等）导入，可不经中间目录直接在工具间转换配置，并提供 init 初始化样例文件。安装途径含 npm、Homebrew tap 与单二进制脚本；对若干已停止维护或拆分的上游工具提供弃用说明与迁移指引。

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

- 从 .rulesync/ 统一源生成多个 AI 编码工具的配置文件
- rulesync import 导入既有配置，convert 命令直接跨工具转换
- 覆盖约 80 个工具的 rules/MCP/commands/subagents/skills/hooks/permissions 特性矩阵
- 提供 npm、Homebrew tap 与 shell 脚本单二进制三种安装方式

## 适用场景

- 团队用一套规则文件同步 Claude Code、Cursor、Copilot 等工具配置
- 把现有 Cursor 规则一次性转换给 Copilot 和 Claude Code
- 新项目用 rulesync init 生成规则与配置骨架

## 场景标签

 · 领域:开发者工具/AI 编码工作流

## 证据(README 行号)

> L14: A Node.js CLI tool that automatically generates configuration files for various AI development tools from unified A
> L76: The tables below show whether each tool supports a given feature (✅ = supported, blank = not supported). A ✅ means 

## 星数曲线

```mermaid
xychart-beta
    title "dyoshikawa/rulesync 星数(近 24 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 1589 --> 1721
    line [1600, 1605, 1608, 1610, 1619, 1622, 1629, 1630, 1633, 1637, 1640, 1649, 1655, 1660, 1662, 1663, 1669, 1674, 1680, 1687, 1691, 1697, 1710, 1710]
```

2026-11-12 1,600 → 2026-12-11 1,710（+110）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `37577a7c768b` · [字段定义](../../DATASET.md)*
