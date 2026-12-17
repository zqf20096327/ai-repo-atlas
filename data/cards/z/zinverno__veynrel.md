# zinverno/veynrel

⭐ 35 · TypeScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/zinverno/veynrel) · [官网](https://github.com/zinverno/veynrel/blob/a25427589443d23997243b3b532caa8b20ed5d25/docs/wiki/Home.md) · 个人维护

**Obsidian 知识库插件：本地检查、语义搜索与间隔复习**

面向 Obsidian 用户的库管理插件，功能包括库健康检查（坏链等结构性发现）、基于嵌入的语义搜索与七类语义探索入口、Inbox 变更路由与 diff 确认、批量审计/原子化/MOC 准备，以及基于 FSRS 的 Markdown 闪卡复习。本地检查与手动复习无需模型；语义搜索与 AI 分类需在 RouterAI 中配置嵌入/语言模型，索引可能将笔记块发送到所配置的提供商。通过 Obsidian 社区目录或 GitHub release 手动安装，要求 Obsidian 1.13.7+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地库检查与手动闪卡复习无需模型或 API key
- 语义搜索支持本地 Ollama 或远程嵌入提供商，索引需显式构建
- FSRS 调度的 Markdown 闪卡复习（Recall）
- 生成类操作具有预览、确认与恢复流程，无内置遥测

## 适用场景

- 检查大型 Obsidian 库中的坏链与结构问题
- 按语义而非关键词检索和探索笔记
- 用 FSRS 复习笔记中手写的闪卡
- 通过 Inbox 路由和 diff 预览安全地批量整理笔记

## 场景标签

`知识库管理` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L7: Veynrel is an Obsidian plugin for local vault checks, semantic search and exploration, safe note actions, and spaced
> L30: |**Semantic search**|Find passages by meaning, even when they use different words|Yes: a configured embedding model

## 星数曲线

```mermaid
xychart-beta
    title "zinverno/veynrel 星数(近 5 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-23", "2026-12-16", "2026-12-17"]
    y-axis "stars" 29 --> 36
    line [30, 32, 34, 35, 35]
```

2026-11-18 30 → 2026-12-17 35（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `10c88a995682` · [字段定义](../../DATASET.md)*
