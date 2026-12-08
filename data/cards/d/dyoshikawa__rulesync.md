# dyoshikawa/rulesync

⭐ 1,691 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/dyoshikawa/rulesync) · [官网](http://rulesync.dyoshikawa.com/) · 个人维护

**为多种 AI 编码工具统一生成配置文件的 CLI**

Node.js 命令行工具：从统一的 AI 规则文件（.rulesync/）为多种 AI 开发工具自动生成配置文件，覆盖 rules、commands、MCP、ignore、subagents、skills、hooks、permissions 等类别，支持项目/全局等模式。提供 init 脚手架、import 从既有配置（如 CLAUDE.md、.cursorrules）导入、以及 convert 在工具间直接转换。通过 npm、Homebrew tap 或单二进制脚本安装。README 附有数十个支持工具的功能矩阵及废弃说明。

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

- 从 .rulesync/ 统一规则源生成各 AI 工具配置文件
- import 命令可从 CLAUDE.md、.cursorrules 等既有配置导入
- convert 命令不经 .rulesync/ 直接在工具间转换配置
- 支持 rules/MCP/commands/subagents/skills/hooks/permissions 多类配置

## 适用场景

- 在 Claude Code、Cursor、Copilot 等多个 AI 编码工具间维护同一套规则
- 把现有工具的配置文件批量迁移到统一格式
- 团队内统一分发 AI 编码规范与 MCP 配置

## 场景标签

`提示工程` · 领域:Agent 开发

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `05fb98213885` · [字段定义](../../DATASET.md)*
