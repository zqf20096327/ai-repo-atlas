# obris-dev/openmagpie

⭐ 132 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/obris-dev/openmagpie) · [官网](https://www.openmagpie.ai) · 组织维护

**自托管的开源社交媒体监听工具：本地 LLM 筛选帖子**

OpenMagpie 是可自托管的开源社交监听系统，扫描 X/Twitter、YouTube、Reddit、Hacker News、RSS/Atom、Product Hunt 等平台的公开讨论，按用户提供的自然语言相关性描述，用本地或托管的 OpenAI 兼容 LLM 对新帖子打分，命中项送至 webhook、日志或 OpenBower 信号，其余丢弃。通过 compose 安装提供服务端，附 magpie CLI 管理 feed、watch、认证与回填；界面 UI 尚在开发中。LLM 端点需自备（BYO LLM）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言相关性描述驱动本地 LLM 对帖子打分过滤
- 覆盖 X/Twitter、YouTube、Reddit、HN、RSS/Atom、Product Hunt 等来源
- 支持 Ollama/vLLM/llama.cpp/LM Studio 等 OpenAI 兼容端点
- 安装即输出 HTTPS（自动获取证书）与 magpie CLI/Token 认证

## 适用场景

- 监控各平台提到我产品的讨论和提问并及时回复
- 用自然语言设定筛选标准，只看命中帖子而非全部信息流
- 自托管监听并将命中结果推送到自己的 webhook

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L19: You scan social platforms and community sites (X/Twitter, YouTube, Reddit, Hacker News, RSS feeds, and more) lookin
> L21: You curate sources into a feed, write a natural-language description of what's relevant (for example, "someone frus
> L78: OpenMagpie is BYO LLM; the dev stack doesn't bundle one. Whatever you already run almost certainly works, because *

## 星数曲线

```mermaid
xychart-beta
    title "obris-dev/openmagpie 星数(近 18 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 104 --> 134
    line [106, 107, 108, 110, 111, 113, 117, 118, 119, 120, 122, 126, 127, 128, 129, 130, 132, 132]
```

2026-11-25 106 → 2026-12-24 132（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `02088a7c8592` · [字段定义](../../DATASET.md)*
