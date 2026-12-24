# AleksNeStu/ai-real-estate-assistant

⭐ 335 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/AleksNeStu/ai-real-estate-assistant) · [官网](https://demo.propvectorai.com) · 个人维护

**自托管房产搜索问答助手：自然语言查询并在地图上匹配房源与官方成交价**

开源自托管房产搜索应用：自然语言查询经自动过滤提取，在 ChromaDB 上做语义+关键词混合检索与 MMR 重排，匹配房源展示在地图上，并对照波兰公证成交价登记数据提供每平方米中位数与离散度。聊天后端挂载房贷、租购对比、ROI、TCO、估值与多年预测等工具，支持 9 种语言；浏览器端提供 5 个只读 WebMCP 工具。FastAPI + Next.js + Docker Compose 部署，19 个 LLM 提供商带自动回退链，无需 API key 即可启动内置演示模型；房源目录为演示数据而非实时挂牌。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言查询 → 过滤提取 → 混合 RAG 检索（ChromaDB + MMR 重排）
- 19 个 LLM 提供商自动回退链，可按请求头/参数逐请求选提供商
- 聊天后端工具链：房贷、租购对比、ROI、TCO、估值与多年价格预测
- 官方公证成交价登记的每平方米中位数统计，9 种语言界面

## 适用场景

- 用一句话在地图上找符合条件的二手房并对照官方成交价
- 自托管一套带房贷与 ROI 计算器的房产问答助手
- 上传自己的房源表（xlsx/csv）建立语义搜索目录
- 作为 FastAPI + Next.js + ChromaDB 的 RAG 参考部署栈

## 场景标签

`聊天机器人` `RAG` `语义搜索` · 领域:对话与助手

## 证据(README 行号)

> L88: |**Conversational search**|Natural-language queries with automatic filter extraction; hybrid semantic + keyword ret
> L97: 1. **Multi-provider LLM routing** — `19` providers with an automatic fallback
> L115: |LLM providers|OpenAI, Anthropic, Google, Grok, DeepSeek, MiniMax, OpenRouter, Together AI, Fireworks AI, HuggingF

## 星数曲线

```mermaid
xychart-beta
    title "AleksNeStu/ai-real-estate-assistant 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-06", "2026-12-07", "2026-12-18", "2026-12-21", "2026-12-24"]
    y-axis "stars" 324 --> 336
    line [325, 326, 327, 330, 331, 332, 334, 335, 335]
```

2026-11-25 325 → 2026-12-24 335（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `6a93f136ee20` · [字段定义](../../DATASET.md)*
