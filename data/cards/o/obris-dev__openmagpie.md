# obris-dev/openmagpie

⭐ 119 · Python · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/obris-dev/openmagpie) · [官网](https://www.openmagpie.ai) · 组织维护

**自托管开源社交监听：本地 LLM 筛选平台上的相关帖子**

自托管社交监听工具：将 X/Twitter、YouTube、Reddit、Hacker News、RSS/Atom、Product Hunt 等来源策展为 Feed，用户用自然语言描述关注点，由任意 OpenAI 兼容端点（Ollama、vLLM、llama.cpp、LM Studio 或托管 API）运行的 LLM 对新帖评分，匹配项经 semantic_filter 门槛后通过 webhook、OpenBower 信号或日志送达。Docker+uv 一键 quickstart，magpie CLI 管理认证、feed、watch 与 action 链，后台调度用 make 启停，Apache 2.0 许可，UI/托管版在路上。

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

- 自然语言描述监听标准，本地 LLM 对每条新帖评分过滤
- 支持 X/Twitter、YouTube、Reddit、Hacker News、RSS/Atom、Product Hunt 来源
- action 链架构：semantic_filter 门控后 webhook/OpenBower/日志交付，含即时与摘要两种模式
- BYO LLM：任何 OpenAI 兼容 /v1 端点均可，交付调用可逐条检查

## 适用场景

- 监控社媒上关于自己产品的讨论与提问并当天回应
- 监听用户对竞品的不满与替代品求推荐
- 自托管替代付费社交监听 SaaS，数据与模型自己掌控

## 场景标签

 · 领域:社交监听/舆情监控

## 证据(README 行号)

> L21: You curate sources into a feed, write a natural-language description of what's relevant (for example, "someone frus
> L67: OpenMagpie is BYO LLM; the dev stack doesn't bundle one. Whatever you already run almost certainly works, because *

## 星数曲线

```mermaid
xychart-beta
    title "obris-dev/openmagpie 星数(近 18 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 69 --> 123
    line [82, 73, 86, 94, 98, 100, 102, 103, 104, 106, 107, 108, 110, 111, 113, 117, 118, 119]
```

2026-11-02 82 → 2026-12-05 119（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `0012a46594e2` · [字段定义](../../DATASET.md)*
