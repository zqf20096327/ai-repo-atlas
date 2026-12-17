# obris-dev/openmagpie

⭐ 128 · Python · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/obris-dev/openmagpie) · [官网](https://www.openmagpie.ai) · 组织维护

**自托管的开源社交监听工具：监控社交媒体并按自然语言标准筛选提及**

OpenMagpie 是可自托管的开源社交监听工具，扫描 X/Twitter、YouTube、Reddit、Hacker News、RSS/Atom、Product Hunt 等平台的对话。用户策展来源为 feed，用自然语言描述相关性标准，由经 OpenAI 兼容端点运行的本地 LLM 对每条新帖打分，命中项通过 webhook、OpenBower 信号或日志送达。架构为 Feed/Watch/动作链模型，semantic_filter 门控后接 webhook/log 投递，支持即时或摘要模式、回填与后台调度。提供 magpie CLI，UI 尚未发布。运行需 Docker 与 uv，LLM 端点自备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 扫描 X/Twitter、YouTube、Reddit、Hacker News、RSS/Atom、Product Hunt 等来源
- 自然语言相关性描述 + 本地 LLM 对新帖语义打分（semantic_filter）
- BYO LLM：支持任意 OpenAI 兼容端点（Ollama/vLLM/llama.cpp/LM Studio/托管 API）
- Feed/Watch 动作链架构，webhook/OpenBower/日志投递，CLI 驱动

## 适用场景

- 监控各社交平台上关于我产品或行业的讨论与提问
- 本地 LLM 按自定义标准过滤信息流，只读命中项
- 将命中的帖子通过 webhook 推送到自有系统或 OpenBower

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L19: You scan social platforms and community sites (X/Twitter, YouTube, Reddit, Hacker News, RSS feeds, and more) lookin
> L21: You curate sources into a feed, write a natural-language description of what's relevant (for example, "someone frus
> L67: OpenMagpie is BYO LLM; the dev stack doesn't bundle one. Whatever you already run almost certainly works, because *

## 星数曲线

```mermaid
xychart-beta
    title "obris-dev/openmagpie 星数(近 17 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-17"]
    y-axis "stars" 101 --> 130
    line [103, 104, 106, 107, 108, 110, 111, 113, 117, 118, 119, 120, 122, 126, 127, 128, 128]
```

2026-11-18 103 → 2026-12-17 128（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b09284d90f43` · [字段定义](../../DATASET.md)*
