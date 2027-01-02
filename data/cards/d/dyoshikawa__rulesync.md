# dyoshikawa/rulesync

⭐ 1,793 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/dyoshikawa/rulesync) · [官网](http://rulesync.dyoshikawa.com/) · 个人维护

**为多种 AI 编码工具统一生成配置文件的 CLI**

Node.js CLI 工具，从统一的 AI 规则文件自动生成多种 AI 开发工具的配置文件，覆盖 rules、commands、MCP、ignore、subagents、skills、hooks、permissions 等特性。提供 import（从 CLAUDE.md、.cursorrules 等导入）、convert（工具间直接转换）与 init（生成样例）子命令；支持 project/global/simulated 三种模式及插件级打包。安装途径包括 npm、Homebrew tap 与单一二进制（后两者无需 Node.js）。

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

- 从统一源文件生成 70+ AI 编码工具的配置文件
- import/convert 支持在工具间导入与互转配置
- 覆盖 rules、MCP、skills、subagents、hooks、permissions 等特性
- 提供 npm、Homebrew、单一二进制三种安装途径

## 适用场景

- 在多个 AI 编码工具间保持一套统一的规则配置
- 将现有 Cursor 规则一键转换为 Copilot/Claude Code 格式
- 团队为不同成员使用的 AI 工具同步 MCP 与技能配置

## 场景标签

 · 领域:开发者工具/AI 编码基础设施

## 证据(README 行号)

> L14: A Node.js CLI tool that automatically generates configuration files for various AI development tools from unified A
> L78: The tables below show whether each tool supports a given feature (✅ = supported, blank = not supported). A ✅ means 

## 星数曲线

```mermaid
xychart-beta
    title "dyoshikawa/rulesync 星数(近 26 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1669 --> 1801
    line [1680, 1687, 1691, 1697, 1710, 1715, 1716, 1725, 1724, 1726, 1732, 1735, 1739, 1744, 1747, 1753, 1757, 1762, 1765, 1770, 1775, 1776, 1784, 1787, 1790, 1790]
```

2026-12-04 1,680 → 2027-01-02 1,790（+110）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `b805b91c2733` · [字段定义](../../DATASET.md)*
