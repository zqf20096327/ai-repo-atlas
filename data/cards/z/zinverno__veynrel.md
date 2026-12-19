# zinverno/veynrel

⭐ 35 · TypeScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/zinverno/veynrel) · [官网](https://github.com/zinverno/veynrel/blob/a25427589443d23997243b3b532caa8b20ed5d25/docs/wiki/Home.md) · 个人维护 · 中文 README

**面向 Obsidian 笔记库的本地检查、语义检索与间隔重复插件**

Obsidian 插件，提供本地库检查（断链等结构问题）、语义搜索与探索、笔记操作（Inbox 路由、diff 预览、撤销）以及基于 FSRS 的间隔重复记忆。本地检查与手动复习无需模型；语义检索需配置嵌入模型（本地 Ollama 或远程 provider），生成类操作需显式触发并带预览与恢复机制。通过 Obsidian 社区插件目录或 GitHub release 手动安装，要求 Obsidian 1.13.7+，MIT 许可。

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

- 本地 vault 检查（断链、结构问题）无需模型或 API key
- 语义搜索支持本地 Ollama 或远程嵌入 provider，显式建索引
- 七个语义探索入口：Map/Families/Notes & Pairs/Neighborhood 等
- FSRS 调度的 Markdown 抽认卡复习，生成新卡片可选且先询问

## 适用场景

- 检查并修复 Obsidian 库中的断链与结构问题
- 按语义查找笔记片段，即使措辞不同
- 用 FSRS 复习手写的 Markdown 抽认卡
- 审核 Inbox 中 AI 分类的笔记改动后再应用

## 场景标签

`知识库管理` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L7: Veynrel is an Obsidian plugin for local vault checks, semantic search and exploration, safe note actions, and spaced
> L29: |**Inbox and vault rules**|Classify a material, review its route and diff, confirm changes, or undo from history|Ma
> L30: |**Semantic search**|Find passages by meaning, even when they use different words|Yes: a configured embedding model

## 星数曲线

```mermaid
xychart-beta
    title "zinverno/veynrel 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-12-16", "2026-12-19"]
    y-axis "stars" 31 --> 36
    line [32, 34, 35, 35]
```

2026-11-20 32 → 2026-12-19 35（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a46eb159bfef` · [字段定义](../../DATASET.md)*
