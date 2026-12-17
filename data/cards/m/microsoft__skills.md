# microsoft/skills

⭐ 3,345 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/microsoft/skills) · [官网](https://microsoft.github.io/skills/) · 组织维护

**为编码 Agent 提供 Azure/Foundry 开发技能、模板与 MCP 配置的仓库**

微软维护的 Agent 资源仓库，面向使用 Azure SDK 与 Microsoft AI Foundry 的编码 Agent，提供 175 个按语言（Python/.NET/TypeScript/Java/Rust）与领域组织的技能、可安装插件包、四类自定义 Agent、AGENTS.md 模板与预配置 MCP 服务器。通过 npx skills add 或 git clone 手动复制安装，按需加载技能以避免上下文稀释。仓库声明处于开发中，技能仍在增补与更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 175 个技能按 6 种语言插件与领域分类组织
- 提供 npx skills add 向导式安装并向多 Agent 目录符号链接
- 包含插件包、自定义 Agent、AGENTS.md 模板与 MCP 服务器配置
- 支持 Foundry 模型部署、托管 Agent、知识库、记忆与可观测性等主题技能

## 适用场景

- 让 Copilot 等 coding agent 获得 Azure SDK 的领域知识
- 为团队项目配置统一的 AGENTS.md 与 MCP 服务器
- 按项目需要选择性安装特定语言的 SDK 技能

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: Skills, custom agents, AGENTS.md templates, and MCP configurations for AI coding agents working with Azure SDKs and
> L47: |**174 Skills**|Domain-specific knowledge for Azure SDK and Foundry development|
> L56: > 175 skills across language plugins — see skill catalog below for the full breakdown

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/skills 星数(近 25 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 3206 --> 3357
    line [3218, 3222, 3227, 3230, 3232, 3235, 3241, 3248, 3252, 3255, 3259, 3263, 3281, 3301, 3307, 3311, 3317, 3320, 3327, 3331, 3333, 3335, 3338, 3342, 3345]
```

2026-11-18 3,218 → 2026-12-17 3,345（+127）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `2f7feebf6b32` · [字段定义](../../DATASET.md)*
