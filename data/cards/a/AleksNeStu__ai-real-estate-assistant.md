# AleksNeStu/ai-real-estate-assistant

⭐ 332 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/AleksNeStu/ai-real-estate-assistant) · [官网](https://realty.kittray.com) · 个人维护

**开源 AI 房产助手：自然语言检索自有房源，支持自托管**

面向房产搜索、财务分析与市场洞察的对话式助手：对自有房源目录建语义索引，支持自然语言查询（如"克拉科夫 50 万以内两居室"）并给出带出处的匹配结果。聊天背后挂有工具带（房贷计算、租买对比、ROI、TCO、估值与多年预测），检索采用 ChromaDB 混合语义+关键词并做 MMR 重排，查询复杂度分类器在 RAG、增强 RAG 与带工具 agent 间路由。支持 19 个 LLM 提供商与自动回退链、9 种语言、地图展示与 EU AI Act 合规标注。提供 Docker Compose、多平台一键部署与 GHCR 多架构镜像。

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

- 19 个 LLM 提供商，按请求可切换，带自动回退链（含本地 Ollama）
- ChromaDB 混合语义+关键词检索与 MMR 重排
- 聊天内财务工具带：房贷、租买对比、ROI、TCO、估值与多年预测
- 9 种语言，AI 输出带 EU AI Act 合规标签

## 适用场景

- 在自己的服务器上搭建房产语义搜索与问答
- 为房源目录添加自然语言查询与估值工具
- 对比不同 LLM 提供商并按请求路由

## 场景标签

`聊天机器人` `AI 助手` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L7: An open-source conversational assistant for property search, financial analysis
> L223: 2. **Hybrid RAG + vector search** — a query-complexity classifier routes

## 星数曲线

```mermaid
xychart-beta
    title "AleksNeStu/ai-real-estate-assistant 星数(近 9 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-21", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-06", "2026-12-07", "2026-12-16"]
    y-axis "stars" 324 --> 333
    line [325, 326, 325, 326, 327, 330, 331, 332, 332]
```

2026-11-17 325 → 2026-12-16 332（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `ee338f786454` · [字段定义](../../DATASET.md)*
