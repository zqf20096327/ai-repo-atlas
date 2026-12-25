# AleksNeStu/ai-real-estate-assistant

⭐ 335 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/AleksNeStu/ai-real-estate-assistant) · [官网](https://demo.propvectorai.com) · 个人维护

**自然语言找房助手：语义检索房源并在地图上展示官方成交价**

自托管的开源房产搜索对话应用：自然语言查询经查询复杂度分类路由到 RAG、增强 RAG 或带工具的 agent，基于 ChromaDB 做混合语义+关键词检索与 MMR 重排；聊天背后挂载按揭、租买对比、ROI、TCO 与多年估价预测等工具。前端 Next.js、后端 FastAPI，支持 10 种语言，房源列表为演示目录而非实时房源；助手回答需配置模型 key 或本地模型。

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

- 混合 RAG + 向量检索（ChromaDB + MMR 重排），自动从句子抽取过滤条件
- 19 个 LLM 提供商与自动回退链，含 Ollama 等本地运行时
- 聊天内置按揭、租买对比、ROI、TCO、估价等工具
- 波兰公证成交价登记册的城市中位价与离散度展示

## 适用场景

- 用一句话搜房并在地图上看匹配房源与官方价格
- 查询某城市每平米官方成交中位数
- 自托管为自有房源目录搭建语义搜索与 AI 问答
- 通过浏览器内 WebMCP 工具调用搜索与估价能力

## 场景标签

`聊天机器人` `RAG` `语义搜索` · 领域:对话与助手

## 证据(README 行号)

> L7: An open-source conversational assistant for property search, financial analysis
> L88: |**Conversational search**|Natural-language queries with automatic filter extraction; hybrid semantic + keyword ret
> L100: 2. **Hybrid RAG + vector search** — a query-complexity classifier routes

## 星数曲线

```mermaid
xychart-beta
    title "AleksNeStu/ai-real-estate-assistant 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-06", "2026-12-07", "2026-12-18", "2026-12-21", "2026-12-25"]
    y-axis "stars" 324 --> 336
    line [325, 326, 327, 330, 331, 332, 334, 335, 335]
```

2026-11-26 325 → 2026-12-25 335（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `e921848ab97b` · [字段定义](../../DATASET.md)*
