# obris-dev/openmagpie

⭐ 128 · Python · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/obris-dev/openmagpie) · [官网](https://www.openmagpie.ai) · 组织维护

**自托管社交聆听工具：LLM 过滤社媒提及并推送匹配**

自托管的开源社交聆听系统：将 X/Twitter、YouTube、Reddit、Hacker News、RSS/Atom、Product Hunt 等来源策展为 Feed，用户用自然语言描述关注标准，由通过 OpenAI 兼容端点运行的本地或托管 LLM 对每条新帖打分，匹配项经 webhook、OpenBower 信号或日志送达。核心机制为 Feed/Watch 两级结构与 action chain（semantic_filter 门槛+投递动作），支持回填、后台调度与 make upgrade 原地升级（数据保留）。需 Docker 与 uv，LLM 端点自备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言标准 + 本地 LLM 对新帖语义打分过滤
- Feed/Watch 结构与 action chain（semantic_filter→webhook/log）
- 支持 Ollama/vLLM/llama.cpp/LM Studio 等 OpenAI 兼容端点
- magpie CLI 管理 feed/watch/令牌/回填，后台调度可 cron 化

## 适用场景

- 监控 Reddit/HN 等社区里对产品的讨论与提问
- 在用户表达痛点当天发现并回复相关提及
- 把匹配的帖子推送到自有 webhook 或 OpenBower 信号做富化

## 场景标签

 · 领域:营销/舆情监控

## 证据(README 行号)

> L21: You curate sources into a feed, write a natural-language description of what's relevant (for example, "someone frus
> L67: OpenMagpie is BYO LLM; the dev stack doesn't bundle one. Whatever you already run almost certainly works, because *

## 星数曲线

```mermaid
xychart-beta
    title "obris-dev/openmagpie 星数(近 17 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-18"]
    y-axis "stars" 101 --> 130
    line [103, 104, 106, 107, 108, 110, 111, 113, 117, 118, 119, 120, 122, 126, 127, 128, 128]
```

2026-11-19 103 → 2026-12-18 128（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `aa9a2851c918` · [字段定义](../../DATASET.md)*
