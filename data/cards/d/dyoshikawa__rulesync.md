# dyoshikawa/rulesync

⭐ 1,697 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/dyoshikawa/rulesync) · [官网](http://rulesync.dyoshikawa.com/) · 个人维护

**为多种 AI 编码工具统一生成/导入规则与 MCP 配置的 CLI**

Node.js CLI 工具：从统一的 .rulesync/ 规则文件为数十种 AI 编码工具（Claude Code、Cursor、Copilot 等）生成 rules、ignore、MCP、commands、subagents、skills 等配置文件，支持选择性生成、双向导入导出与一键转换（convert --from --to）。提供 rulesync init 脚手架；针对已停止维护或迁移的上游工具（Continue、Kiro、Tabnine CLI 等）逐项说明目标状态。安装途径为 npm、Homebrew tap 或单文件安装脚本。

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

- 统一 .rulesync/ 源生成多工具配置文件
- import 命令从 CLAUDE.md/.cursorrules 等现有配置导入
- convert 命令在工具间直接转换配置
- 支持矩阵覆盖 rules/mcp/skills/hooks/permissions 等 10 类特性

## 适用场景

- 团队同时使用多种 AI 编码工具时保持规则同步
- 从 Cursor 规则一键转换为 Copilot 与 Claude Code
- 批量导入团队既有的 AI 工具配置到统一源

## 场景标签

 · 领域:开发者工具/AI 编码基础设施

## 证据(README 行号)

> L14: A Node.js CLI tool that automatically generates configuration files for various AI development tools from unified A
> L76: The tables below show whether each tool supports a given feature (✅ = supported, blank = not supported). A ✅ means 

## 星数曲线

```mermaid
xychart-beta
    title "dyoshikawa/rulesync 星数(近 25 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1581 --> 1701
    line [1591, 1597, 1599, 1600, 1605, 1608, 1610, 1619, 1622, 1629, 1630, 1633, 1637, 1640, 1649, 1655, 1660, 1662, 1663, 1669, 1674, 1680, 1687, 1691, 1691]
```

2026-11-08 1,591 → 2026-12-08 1,691（+100）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `d126dd279f4a` · [字段定义](../../DATASET.md)*
