# pkill37/gitshaman.com

⭐ 79 · TypeScript · 推送 2026-12-03 · [GitHub](https://github.com/pkill37/gitshaman.com) · [官网](https://gitshaman.com) · 个人维护

**面向开发者的静态优先语义代码浏览与本地仓库分析工具**

GitShaman 由两部分组成：gitshaman.com 是静态优先的 Next.js 源码浏览站，提供精选指南、VS Code 风格工作区、索引搜索与语义图；CLI 则对本地 Git 仓库建立 SQLite 源码索引（符号、引用、文件关系、全文搜索），并可将代码块转为嵌入向量以支持语义搜索。默认嵌入提供方为本机 Ollama 的 embeddinggemma 模型，Ollama 不可用时仍可产出结构性索引。需 Node.js 22+ 与 npm，源码构建安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI 对本地 Git 仓库生成符号/引用/全文搜索的 SQLite 索引
- 嵌入向量驱动的语义代码搜索，默认 Ollama embeddinggemma 本地运行
- 可选 OpenRouter 作为嵌入提供方，凭据经环境变量注入
- gitshaman share 通过 GitHub PR 向精选语料库贡献公共仓库分析

## 适用场景

- 在自己的 Git 仓库中建立索引并用自然语言查找相关代码
- 本地浏览与分析大型代码库（如 Android 平台快照）
- 为公开仓库生成可复现的分析配方并贡献到精选合集

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5: GitShaman is a static-first Next.js source browser. It combines curated guides, a VS Code-like
> L84: If Ollama is unavailable, `analyze` still produces structural indexes and reports skipped
> L65: `gitshaman embed` converts chunks of the analyzed source code into embeddings: lists of numbers

## 星数曲线

```mermaid
xychart-beta
    title "pkill37/gitshaman.com 星数(近 4 点)"
    x-axis ["2026-11-06", "2026-11-10", "2026-12-05", "2026-12-06"]
    y-axis "stars" 76 --> 80
    line [77, 78, 79, 79]
```

2026-11-06 77 → 2026-12-06 79（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `3b350a27bf40` · [字段定义](../../DATASET.md)*
