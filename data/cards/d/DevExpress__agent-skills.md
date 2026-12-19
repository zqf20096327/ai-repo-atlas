# DevExpress/agent-skills

⭐ 73 · PowerShell · MIT · 推送 2026-12-18 · [GitHub](https://github.com/DevExpress/agent-skills) · [官网](https://www.devexpress.com) · 组织维护

**为 AI 编码助手提供 DevExpress 产品知识的技能包集**

本仓库存放面向 GitHub Copilot、Claude Code、Cursor、JetBrains AI Assistant 等 AI 编码助手的 DevExpress 技能，内容为产品知识：正确的 API、导入路径与可运行代码示例，目标是让助手生成准确的 DevExpress 代码。技能覆盖 DevExtreme、Blazor、WPF、WinForms、Reports、Office/PDF、XAF、BI Dashboard、VCL 等产品线，按各 agent 的 skills 目录约定以复制文件或插件方式安装，另配套 DevExpress 文档 MCP 服务器提供在线文档查询。要求目标项目为 DevExpress v26.2 及相应 .NET/Java 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 技能内容为 DevExpress API、导入路径与可运行示例，声明用于减少幻觉
- 提供插件市场安装（Copilot CLI/Claude Code/Codex CLI/Cursor）与手动复制两种方式
- 覆盖 .NET、JS/TS、VCL、Java（Maven/Gradle, Java 17+）多个产品线
- 配套 DevExpress 文档 MCP Server（300,000+ 帮助主题）作互补

## 适用场景

- 让 Copilot/Claude Code 生成符合 DevExpress 正确 API 用法的代码
- 按组件（DataGrid、Scheduler、Charts 等）给项目加载对应技能
- 团队通过 Cursor Team Marketplace 统一分发技能

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: This repository stores DevExpress AI agent skills for GitHub Copilot, Claude Code, Cursor, JetBrains AI Assistant, a
> L7: **See also:** The DevExpress Documentation MCP Server connects AI assistants directly to 300,000+ DevExpress help to

## 星数曲线

```mermaid
xychart-beta
    title "DevExpress/agent-skills 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-02", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19"]
    y-axis "stars" 68 --> 74
    line [70, 69, 70, 71, 72, 73, 73]
```

2026-11-20 70 → 2026-12-19 73（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c5af9f5e6b8f` · [字段定义](../../DATASET.md)*
