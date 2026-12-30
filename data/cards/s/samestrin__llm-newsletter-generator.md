# samestrin/llm-newsletter-generator

⭐ 15 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/samestrin/llm-newsletter-generator) · 个人维护

**把 RSS 订阅源经 LLM 生成带来源核查的简报草稿**

Python 包，读取 RSS/Atom 订阅源并用 LLM 生成纯文本简报：fast 模型为每条新闻写带引用的声明，逐条对照原文核查，不支持的声明标记为 flagged；reasoning 模型负责编辑（头条、主题、导语），输出 Markdown 与 HTML 邮件并附运行报告（含失败来源、被标记声明、每次调用的 token 与费用）。带人工审核页与 HTTP API，任何编辑都会清除批准状态；需要 Python 3.11+ 与 uv，模型端点为 OpenAI 兼容格式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每条声明引用原文段落，不支持来源的声明标记为 flagged 且保留可见
- embedding 调用将同一报道的多个来源聚合排序
- 运行报告列出失败来源、标记声明及每次模型调用的 token 与成本
- 可选 yourvoice.dev 按写作者语声重写散文并做前后一致性校验

## 适用场景

- 从技术订阅源生成供人工审核的周报草稿
- 维护按主题排序的多来源新闻聚合简报
- 在 HTTP API 后端托管简报起草与审核流程

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7: **llm-newsletter-generator** is a Python package that generates text-only newsletters from RSS feeds using LLMs. See
> L53: NEWSLETTER_FAST_MODEL=gpt-4o-mini NEWSLETTER_REASONING_MODEL=o4-mini NEWSLETTER_API_KEY=... \
> L82: The CLI talks to any OpenAI-compatible endpoint; all model settings come from the environment:

## 星数曲线

```mermaid
xychart-beta
    title "samestrin/llm-newsletter-generator 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-01 15 → 2026-12-30 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `cd167237339b` · [字段定义](../../DATASET.md)*
