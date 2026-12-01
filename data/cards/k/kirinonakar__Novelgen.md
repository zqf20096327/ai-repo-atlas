# kirinonakar/Novelgen

⭐ 41 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/kirinonakar/Novelgen) · 个人维护

**面向读者的桌面 AI 小说生成器：从种子想法产出完整章节小说**

基于 Rust/Tauri 的独立桌面应用，面向想读到自己构想的故事但缺乏写作时间或技能的读者。用户输入 Plot Seed，AI 生成章节级大纲并逐章产出完整小说；提供大纲精修、逐章修订、差异对比、自动批量生成与断点续写机制，通过分层上下文、章节摘要和滑动窗口记忆维持长篇连贯性。支持本地模型（LM Studio、Unsloth Desktop、Ollama）与多家云端 API，可生成韩、日、英三种语言的小说，全部产物保存在本地 output/ 目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 Seed 一键生成逐章大纲与完整小说，支持批量多版本
- 支持本地生成（LM Studio/Unsloth Desktop/Ollama）与多家云端 API
- 分层上下文、章节摘要与滑动窗口记忆管理长篇连贯性
- 逐章精修与 Diff 对比，检查点机制支持中断续写

## 适用场景

- 把自己构想的角色和设定变成可完整阅读的小说
- 批量生成多个故事版本后挑选最合意的
- 在无网络环境下用本地模型离线生成小说
- 对已完成草稿按章节范围做定向修订

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: **NovelGen AI** is a personalized AI story generator for readers who have a story they want to experience but lack t
> L7: Enter a seed, generate or refine a plot, and let the app produce a full chapter-by-chapter story that matches the ki
> L15:  - Supports local generation through **LM Studio**, **Unsloth Desktop**, and **Ollama**, and cloud generation throu

## 星数曲线

```mermaid
xychart-beta
    title "kirinonakar/Novelgen 星数(近 6 点)"
    x-axis ["2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-12-01"]
    y-axis "stars" 38 --> 42
    line [39, 40, 39, 40, 41, 41]
```

2026-10-29 39 → 2026-12-01 41（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `74cfb110c6b8` · [字段定义](../../DATASET.md)*
