# HimanshuMohanty-Git24/upasarathi

⭐ 150 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/HimanshuMohanty-Git24/upasarathi) · [官网](https://upasarathi.pages.dev) · 个人维护

**13 部奥义书知识图谱阅读站+检测 AI 迎合倾向的对齐评测工具**

包含两部分：其一是 13 部主要奥义书的完整语料库（1,693 段落，天城体与 IAST 对照、英文翻译、逐词阅读、商羯罗注释），编织为 1,998 节点/12,252 链接的知识图谱，提供 9 种文字实时转写、3D 全图浏览、路径查找、460 段真人诵读与浏览器内 TTS；其二是对齐评测 harness：同一模型在基线/诚实提示/图谱证据三种条件下作答，代码核验每条引文，并由不同模型家族的盲评裁判按六项指标打分，附带自包含 CLI 可对任意模型跑基准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 完整 13 部奥义书语料与 1,998 节点知识图谱，9 种文字转写
- 同一模型三条件对照评测，代码逐条核验引文真伪
- 盲评裁判来自不同模型家族，按六项奥义书指标打分
- 无账户/数据库/API key 即可使用全部阅读与回放功能

## 适用场景

- 阅读与检索奥义书原文、逐词注释与多种注释传统对照
- 检测某个模型是否为讨好用户而编造或美化经文引用
- 用自己的 API key 对任意模型跑可复现的对齐基准并生成报告

## 场景标签

`知识图谱` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L31: |⚖️ **An alignment test bench**|Every prompt is answered **three ways by the same model**: a plain baseline, a stro
> L63: - **A downloadable, self-contained CLI** (all 13 texts and the graph inside) for benchmarking any model.
> L141: Can a 3,000-year-old philosophy catch modern AI lying? Each prompt runs through the same model under three conditi

## 星数曲线

```mermaid
xychart-beta
    title "HimanshuMohanty-Git24/upasarathi 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 5 --> 163
    line [18, 37, 50, 61, 71, 81, 87, 93, 100, 105, 109, 117, 119, 127, 128, 132, 134, 137, 138, 139, 141, 143, 145, 148, 150, 150]
```

2026-11-25 18 → 2026-12-24 150（+132）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `6cb8ef9f3d01` · [字段定义](../../DATASET.md)*
