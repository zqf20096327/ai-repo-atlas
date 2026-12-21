# zinverno/veynrel

⭐ 35 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/zinverno/veynrel) · [官网](https://github.com/zinverno/veynrel/blob/a25427589443d23997243b3b532caa8b20ed5d25/docs/wiki/Home.md) · 个人维护

**Obsidian 插件：本地库检查、语义搜索与间隔重复**

面向 Obsidian 用户的插件，提供本地 vault 检查（断链等结构问题）、基于嵌入的语义搜索与七类语义探索视图、带预览确认与撤销的笔记操作（Inbox 路由、批量审计、原子化、MOC 准备），以及基于 FSRS 的 Markdown 抽认卡复习。本地检查与手动卡片无需 AI 提供方；语义搜索需配置嵌入模型（本地 Ollama 或远程提供方），生成类操作需显式发起且要求确认。安装走 Obsidian 社区目录或 GitHub release 手动放置文件。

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

- 无需 AI 提供方的本地 vault 检查与 FSRS 间隔重复
- 语义搜索与七类语义探索入口（Map/Families/Neighborhood 等）
- 生成类操作带 preview→apply→native undo 与操作日志
- RouterAI 可分别配置语言模型、嵌入与 rerank

## 适用场景

- 检查并修复 vault 中的断链与结构问题
- 按含义而非关键词查找笔记段落
- 在 Obsidian 内复习 Markdown 抽认卡
- 批量整理笔记前逐条审阅变更与差异

## 场景标签

`知识库管理` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L7: Veynrel is an Obsidian plugin for local vault checks, semantic search and exploration, safe note actions, and spaced
> L30: |**Semantic search**|Find passages by meaning, even when they use different words|Yes: a configured embedding model
> L110: **Compatibility:** Veynrel requires Obsidian 1.13.7 or newer. The compatibility index retains 2.3.1 for older host

## 星数曲线

```mermaid
xychart-beta
    title "zinverno/veynrel 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-16", "2026-12-21"]
    y-axis "stars" 31 --> 36
    line [32, 34, 35, 35]
```

2026-11-22 32 → 2026-12-21 35（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `bcd12c7a5538` · [字段定义](../../DATASET.md)*
