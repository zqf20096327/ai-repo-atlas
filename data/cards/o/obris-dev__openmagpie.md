# obris-dev/openmagpie

⭐ 130 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/obris-dev/openmagpie) · [官网](https://www.openmagpie.ai) · 组织维护

**自托管的开源社交监听工具：本地 LLM 过滤社媒提及**

OpenMagpie 是一个可自托管的开源社交监听（social listening）系统。用户将 X/Twitter、YouTube、Reddit、Hacker News、RSS/Atom、Product Hunt 等来源策展为 Feed，用自然语言描述相关性标准，由本地 LLM 对每条新帖打分，匹配项经 webhook、OpenBower 信号或日志交付，其余丢弃。架构为 Feed/Watch/动作链（semantic_filter 门槛 + 交付动作），通过 magpie CLI 与 make 调度器运行，部署依赖 Docker 与 uv。Slack/LinkedIn 及 Facebook 等平台在路线图中。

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

- 自然语言相关性标准，本地 LLM 对新帖语义打分过滤
- Feed/Watch 动作链架构：semantic_filter 门槛 + webhook/log/OpenBower 交付
- BYO LLM：兼容任何 OpenAI /v1 端点（Ollama、vLLM、llama.cpp、LM Studio、托管 API）
- 支持 token 登录、后台调度、就地升级且数据保留

## 适用场景

- 监控社媒上关于自己产品的讨论并及时回复
- 设置自然语言标准过滤噪声，只读匹配结果
- 将匹配提及通过 webhook 推送到自有系统
- 在无头服务器上以 token 方式持续运行监听

## 场景标签

`工作流自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L21: You curate sources into a feed, write a natural-language description of what's relevant (for example, "someone frus
> L67: OpenMagpie is BYO LLM; the dev stack doesn't bundle one. Whatever you already run almost certainly works, because *
> L73: Set `ENGINE_MODEL` to the model you want to judge with. A 7B model judges in roughly 1 to 3 seconds on Apple Silico

## 星数曲线

```mermaid
xychart-beta
    title "obris-dev/openmagpie 星数(近 16 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-21", "2026-12-22"]
    y-axis "stars" 104 --> 132
    line [106, 107, 108, 110, 111, 113, 117, 118, 119, 120, 122, 126, 127, 128, 129, 130]
```

2026-11-23 106 → 2026-12-22 130（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `abe4fc94b6bc` · [字段定义](../../DATASET.md)*
