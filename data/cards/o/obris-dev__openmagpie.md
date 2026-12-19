# obris-dev/openmagpie

⭐ 128 · Python · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/obris-dev/openmagpie) · [官网](https://www.openmagpie.ai) · 组织维护

**自托管社交监听工具：用本地 LLM 过滤社媒相关讨论**

自托管的开源社交监听系统：从 X/Twitter、YouTube、Reddit、Hacker News、RSS/Atom、Product Hunt 抓取公开讨论，用户以自然语言描述相关标准，经由任意 OpenAI 兼容端点（默认 Ollama 本地运行）的 LLM 对每条新帖子打分，命中项送 webhook、日志或 OpenBower。核心机制是 Feed（源流）+ Watch（动作链），以 semantic_filter 阈值门控，支持即时或摘要投递、回填与 cron 调度。安装需 Docker 与 uv，通过 magpie CLI 操作，Web UI 尚在开发中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言描述标准，LLM 对帖子语义打分过滤
- 支持任意 OpenAI 兼容 LLM 端点（Ollama/vLLM/llama.cpp/LM Studio/托管 API）
- 监听 X/Twitter、YouTube、Reddit、Hacker News、RSS/Atom、Product Hunt
- Feed+Watch 动作链架构，webhook 即时/摘要投递，CLI 管理与 CI token 支持

## 适用场景

- 监控社媒上关于自家产品的讨论并及时回复
- 追踪用户遇到的、自己产品能解决的问题
- 监控 Reddit/RSS 等社区中的相关话题线索

## 场景标签

`工作流自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L19: You scan social platforms and community sites (X/Twitter, YouTube, Reddit, Hacker News, RSS feeds, and more) lookin
> L21: You curate sources into a feed, write a natural-language description of what's relevant (for example, "someone frus

## 星数曲线

```mermaid
xychart-beta
    title "obris-dev/openmagpie 星数(近 17 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-19"]
    y-axis "stars" 101 --> 130
    line [103, 104, 106, 107, 108, 110, 111, 113, 117, 118, 119, 120, 122, 126, 127, 128, 128]
```

2026-11-20 103 → 2026-12-19 128（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d6f6ba9bfb6b` · [字段定义](../../DATASET.md)*
