# obris-dev/openmagpie

⭐ 128 · Python · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/obris-dev/openmagpie) · [官网](https://www.openmagpie.ai) · 组织维护

**自托管社交监听工具：本地 LLM 过滤社媒相关讨论**

开源、可自托管的社交监听系统。用户从 X/Twitter、YouTube、Reddit、Hacker News、RSS/Atom、Product Hunt 等来源策展 Feed，用自然语言描述相关性标准，由通过 OpenAI 兼容端点运行的 LLM 对每条新帖打分，匹配项经 webhook、OpenBower 信号或日志交付。架构基于 Feed/Watch/动作链：semantic_filter 门控，webhook/log/bower 投递，支持即时与摘要两种模式。通过 magpie CLI 与 make 管理运行、调度与升级；需要 Docker、uv 与自带 LLM 端点。UI 尚未发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自然语言相关性标准 + LLM 对新帖打分的语义过滤
- 支持 Ollama/vLLM/llama.cpp/LM Studio 等 OpenAI 兼容端点，默认 Ollama 本地运行
- Feed/Watch 动作链架构，webhook/OpenBower/日志多路投递
- magpie CLI 支持设备流与个人访问 token 认证，含后台调度与原地升级

## 适用场景

- 监控社媒上关于自己产品的讨论并及时回复
- 用自然语言规则过滤 Reddit/HN 等社区的相关帖子
- 自托管场景下用本地模型做内容筛选
- 把匹配的帖子推送到 webhook 或 OpenBower 信号做后续处理

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L21: You curate sources into a feed, write a natural-language description of what's relevant (for example, "someone frus
> L67: OpenMagpie is BYO LLM; the dev stack doesn't bundle one. Whatever you already run almost certainly works, because *
> L130: A `Feed` is a reusable, curated stream (a set of sources plus an item log). A `Watch` subscribes to one or more fe

## 星数曲线

```mermaid
xychart-beta
    title "obris-dev/openmagpie 星数(近 18 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16"]
    y-axis "stars" 100 --> 130
    line [102, 103, 104, 106, 107, 108, 110, 111, 113, 117, 118, 119, 120, 122, 126, 127, 128, 128]
```

2026-11-17 102 → 2026-12-16 128（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `bafca5c5a377` · [字段定义](../../DATASET.md)*
