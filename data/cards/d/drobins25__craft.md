# drobins25/craft

⭐ 87 · Shell · MIT · 推送 2026-12-24 · [GitHub](https://github.com/drobins25/craft) · [官网](https://darinbuilds.com/projects/craft-platform) · 个人维护

**面向开发者的 Claude Code 插件：以问答驱动功能规划、构建与测试**

Craft 是一个 Claude Code 插件，通过向用户提问产品层面的问题来整理技术方案，按故事（story）规划、构建并测试功能。代码库默认只读，Claude 的 Write/Edit 工具被门控，需通过计划中的故事、调查的修复、实时微调或已批准的一次性改动打开通道；Shell 命令不受门控。包含写入门控、决策记忆、Taste Engine（设计 token 自动沉淀）、QA 分析、Mockup 漏斗、Annotate 页面标注与跨会话 Notebook 记忆等命令。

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

- Write Gate：代码默认只读，Write/Edit 工具需经批准通道才可写入
- Taste Engine：将用户批准的风格沉淀为设计 token 并在后续构建中自动检查
- /craft:annotate 在运行页面标注，改动先落在页面上、确认后才写入代码
- Notebook 跨会话保留想法/待办/事实并按日期追踪

## 适用场景

- 在 Claude Code 中以故事为单位规划和实现新功能
- 在浏览器中直接标注运行页面并让改动生效后回写代码
- 让 AI 助手基于项目源码回答使用问题（guide agent）

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L25: Craft is a Claude Code plugin that asks you the product questions and works out the technical ones. Features get pl
> L29: ### Install in about a minute
> L34: claude plugin marketplace add drobins25/craft

## 星数曲线

```mermaid
xychart-beta
    title "drobins25/craft 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-24", "2026-12-25"]
    y-axis "stars" 73 --> 88
    line [74, 81, 85, 86, 87, 87]
```

2026-11-26 74 → 2026-12-25 87（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `2257f76b4c49` · [字段定义](../../DATASET.md)*
