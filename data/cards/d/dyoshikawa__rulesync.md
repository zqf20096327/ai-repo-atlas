# dyoshikawa/rulesync

⭐ 1,747 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/dyoshikawa/rulesync) · [官网](http://rulesync.dyoshikawa.com/) · 个人维护

**给多 AI 编码工具统一生成配置文件的 CLI，避免逐工具维护**

Node.js CLI 工具，从统一的 .rulesync/ 规则文件为各 AI 开发工具自动生成配置文件，覆盖 rules、ignore、MCP、commands、subagents、skills、hooks、permissions 等特性，支持表格中列出的数十种 AI 编码工具。提供 init 初始化脚手架、import 从现有配置（CLAUDE.md、.cursorrules 等）导入、convert 在工具间直接转换三种工作流。安装方式包括 npm 全局安装、Homebrew tap 与独立单二进制；npm 包需特定 Node.js 版本，后两者无需 Node.js。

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

- 从 .rulesync/ 统一来源为数十种 AI 编码工具生成配置
- import 命令从现有 CLAUDE.md/.cursorrules 等导入
- convert 支持不经 .rulesync/ 直接在工具间转换配置
- 支持 rules/MCP/commands/subagents/skills/hooks 等多种配置类型

## 适用场景

- 多工具并用时统一维护一份 AI 规则文件
- 把 Cursor 规则批量迁移到 Copilot 和 Claude Code
- 团队项目中对不同成员使用的 AI 工具分发一致配置

## 场景标签

 · 领域:开发者工具/AI 编码配置管理

## 证据(README 行号)

> L14: A Node.js CLI tool that automatically generates configuration files for various AI development tools from unified A
> L76: ## Supported Tools and Features

## 星数曲线

```mermaid
xychart-beta
    title "dyoshikawa/rulesync 星数(近 24 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 1626 --> 1758
    line [1637, 1640, 1649, 1655, 1660, 1662, 1663, 1669, 1674, 1680, 1687, 1691, 1697, 1710, 1715, 1716, 1725, 1724, 1726, 1732, 1735, 1739, 1744, 1747]
```

2026-11-22 1,637 → 2026-12-21 1,747（+110）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f4a98144f5e5` · [字段定义](../../DATASET.md)*
