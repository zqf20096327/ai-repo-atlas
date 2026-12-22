# lbliii/bengal

⭐ 50 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/lbliii/bengal) · [官网](https://lbliii.github.io/bengal/) · 个人维护

**面向写文档者的 Python 静态站点生成器，含 AI 可读输出**

纯 Python 实现的静态站点生成器，要求 Python 3.14+，利用自由线程实现并行与增量构建。读取 Markdown、Jupyter notebook 与 Python/CLI/OpenAPI 源码生成文档站点，内置模板引擎、语法高亮、搜索索引、RSS、断链检测，并提供 llms.txt、agent manifests、per-page JSON 等 AI 可读输出格式。通过 pip 安装，提供站点脚手架向导、dev server 与健康检查命令。当前状态为 Alpha。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 基于 Python 3.14 自由线程的并行与增量构建
- 生成 llms.txt、agent manifests、per-page JSON 供 AI agent 读取
- 支持 Jupyter notebook 渲染与 Python/CLI/OpenAPI autodoc
- 内置 8 种站点模板与交互式脚手架向导

## 适用场景

- 为项目搭建带版本与 API 参考的文档站
- 发布带标签、订阅与社交卡片的博客
- 从 Jupyter notebook 生成可分享的分析页面
- 让 AI agent 能索引与导航站点内容

## 场景标签

 · 领域:开发工具/文档生成

## 证据(README 行号)

> L20: Bengal is a static site generator where the entire stack is Python you can read, debug, and extend. No JavaScript t
> L25: - **AI-native output** — Generates llms.txt, agent manifests, per-page JSON, and Content Signals so AI agents can d

## 星数曲线

```mermaid
xychart-beta
    title "lbliii/bengal 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 49 --> 51
    line [50, 50]
```

2026-11-23 50 → 2026-12-22 50（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `0fcacce09697` · [字段定义](../../DATASET.md)*
