# moguiyu/NewsPrism

⭐ 18 · Python · MIT · 推送 2026-11-21 · [GitHub](https://github.com/moguiyu/NewsPrism) · [官网](https://newsprism.pages.dev) · 个人维护 · 中文 README

**自托管多语言新闻监测工具：聚合多来源报道生成中文日报**

自托管新闻分析工具，从 12 个国家/语言的 46 个来源采集文章，按真实世界事件聚类（LLM 单次调用聚类，失败时回退到嵌入聚类），做多维影响力评估与角度总结，渲染为静态 HTML 中文日报。含来源分级门控、编辑 👍/👎 反馈每周校准权重、跨日时间线与 Good News 栏目。部署方式为 Docker Compose 单机或源码本地开发，需配置 OpenAI 兼容 LLM API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 事件聚类（单次 API 调用）并自动回退到嵌入聚类
- 按任务路由 LLM 提供商，支持默认与回退模型配置
- 编辑 👍/👎 反馈每周校准影响力权重并沉淀编辑策略备忘
- 静态 HTML 报告，含系统/亮/暗三种主题

## 适用场景

- 跟踪同一事件在不同国家/立场媒体中的报道框架差异
- 自托管每天一份多来源中文新闻摘要
- 通过反馈逐步调校选题权重以匹配个人编辑偏好

## 场景标签

`工作流自动化` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: NewsPrism is a self-hosted news analysis tool built around one idea: the same event, read from many directions, gets
> L19: - LLM-driven event clustering (single API call) groups articles by real-world event identity, not just topic overla
> L28: - Per-task LLM routing: name your providers once (DeepSeek, OpenRouter, any OpenAI-compatible endpoint), then pick 

## 星数曲线

```mermaid
xychart-beta
    title "moguiyu/NewsPrism 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-26 18 → 2026-12-25 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `efa3a210de48` · [字段定义](../../DATASET.md)*
