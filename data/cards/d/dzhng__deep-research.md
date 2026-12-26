# dzhng/deep-research

⭐ 20,013 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/dzhng/deep-research) · 个人维护

**AI 深度研究助手：迭代搜索并生成研究报告**

用 TypeScript 实现的深度研究 agent：接收用户查询后，迭代生成 SERP 搜索查询、抓取并分析网页内容，根据发现递归拓展研究方向，最终输出带来源引用的 markdown 报告。研究广度与深度可通过参数配置，支持并发处理。依赖 Firecrawl API 做搜索与内容提取、OpenAI API（o3-mini）做推理，也可指向本地 LLM 或 Fireworks/DeepSeek R1 等兼容端点。代码量控制在 500 行以内以便理解与二次开发，提供 npm 与 Docker 两种运行方式。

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

## 动量与使用信号

- 维护:`declining` — 距上次 push 189.4 天,年发版 0,16 位贡献者
- 涨星:近 1 天 **+0**(自 20261016 起算)
- 安装:github 包 `release-assets` 月下载无数据
- 平台:— · 协议:OPENAI-API

## 能力要点

- 迭代式研究：生成搜索查询→处理结果→递归深挖
- 广度/深度可配置参数与后续问题澄清机制
- 输出含来源与引用的 markdown 报告
- 支持本地 LLM、DeepSeek R1、OpenRouter/Gemini 等兼容端点

## 适用场景

- 对任意主题做带来源的多轮深度调研
- 生成结构化研究报告供后续阅读引用
- 以最小实现为基础定制自己的研究 agent

## 场景标签

`科研工具` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: An AI-powered research assistant that performs iterative, deep research on any topic by combining search engines, we
> L5: The goal of this repo is to provide the simplest implementation of a deep research agent - e.g. an agent that can re

## 星数曲线

```mermaid
xychart-beta
    title "dzhng/deep-research 星数(近 24 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 19934 --> 20020
    line [19941, 19946, 19948, 19951, 19958, 19960, 19963, 19965, 19971, 19976, 19981, 19985, 19990, 19991, 19993, 19990, 19995, 19999, 19996, 20000, 20001, 20006, 20010, 20013]
```

2026-11-27 19,941 → 2026-12-26 20,013（+72）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c25d6d604186` · [字段定义](../../DATASET.md)*
