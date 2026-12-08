# obris-dev/openmagpie

⭐ 120 · Python · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/obris-dev/openmagpie) · [官网](https://www.openmagpie.ai) · 组织维护

**自托管开源社交监听工具，用本地 LLM 筛选相关帖子**

自托管的社交监听系统：将 X/Twitter、YouTube、Reddit、Hacker News、RSS/Atom、Product Hunt 等来源策展为 Feed，用户用自然语言描述关注标准，由任意 OpenAI 兼容端点运行的 LLM 对每条新帖评分，通过阈值者推送至 webhook、OpenBower 或日志。核心机制为 Feed/Watch 动作链（semantic_filter 门控 + 交付动作），配套 magpie CLI、后台调度器、YAML 配置与 make 升级流程。要求 Docker 与 uv，LLM 端点自备。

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

- 自然语言定义关注标准，本地 LLM 对帖子做语义评分过滤
- 支持 Ollama、vLLM、llama.cpp、LM Studio 及托管 API 等 OpenAI 兼容端点
- Feed/Watch 动作链：semantic_filter 门控，webhook/OpenBower/日志交付
- magpie CLI 支持设备流、个人访问 token 与 CI 环境变量登录

## 适用场景

- 监控社交平台上关于我产品的讨论和提问，及时回复
- 在 Reddit/HN 上寻找遇到我的产品能解决的问题的用户
- 把匹配到的帖子自动推送到 webhook 或 OpenBower 数据表
- 在公司自己的服务器上用自有模型做品牌舆情监控

## 场景标签

 · 领域:社交监听/舆情监控

## 证据(README 行号)

> L21: You curate sources into a feed, write a natural-language description of what's relevant (for example, "someone frus
> L67: OpenMagpie is BYO LLM; the dev stack doesn't bundle one. Whatever you already run almost certainly works, because *

## 星数曲线

```mermaid
xychart-beta
    title "obris-dev/openmagpie 星数(近 18 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 83 --> 123
    line [86, 94, 98, 100, 102, 103, 104, 106, 107, 108, 110, 111, 113, 117, 118, 119, 120, 120]
```

2026-11-08 86 → 2026-12-08 120（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `bf41c3bf2831` · [字段定义](../../DATASET.md)*
