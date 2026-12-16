# dyoshikawa/rulesync

⭐ 1,726 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/dyoshikawa/rulesync) · [官网](http://rulesync.dyoshikawa.com/) · 个人维护

**为多种 AI 编码工具统一生成配置文件的 CLI**

Node.js CLI 工具，从统一的 AI 规则文件自动生成各类 AI 开发工具的配置文件，覆盖 rules、commands、MCP、ignore、subagents、skills、hooks、permissions 等特性。提供 rulesync init 初始化示例配置、import 从既有工具配置导入、convert 在工具间直接转换三种路径。支持 npm、Homebrew tap 与单二进制脚本安装，以支持矩阵表列出 80 余个目标工具及其各特性支持情况，并标注已弃用目标与迁移说明。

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

- 从统一 .rulesync/ 规则文件生成多个 AI 工具配置
- rulesync import 导入既有配置、convert 工具间直接转换
- 覆盖 rules/commands/MCP/subagents/skills/hooks/permissions 等特性
- 支持 npm、Homebrew tap、curl 安装脚本三种安装途径

## 适用场景

- 团队用一份规则文件同步多个 AI 编码工具的配置
- 从现有 CLAUDE.md/.cursorrules 等导入统一管理
- 在 Cursor 与 Copilot 等工具间直接转换规则配置

## 场景标签

 · 领域:开发者工具/AI 编码工具配置管理

## 证据(README 行号)

> L14: A Node.js CLI tool that automatically generates configuration files for various AI development tools from unified A
> L74: ## Supported Tools and Features

## 星数曲线

```mermaid
xychart-beta
    title "dyoshikawa/rulesync 星数(近 24 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1609 --> 1736
    line [1619, 1622, 1629, 1630, 1633, 1637, 1640, 1649, 1655, 1660, 1662, 1663, 1669, 1674, 1680, 1687, 1691, 1697, 1710, 1715, 1716, 1725, 1724, 1726]
```

2026-11-17 1,619 → 2026-12-16 1,726（+107）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `5cc90e784c58` · [字段定义](../../DATASET.md)*
