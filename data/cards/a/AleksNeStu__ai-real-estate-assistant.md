# AleksNeStu/ai-real-estate-assistant

⭐ 332 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/AleksNeStu/ai-real-estate-assistant) · [官网](https://realty.kittray.com) · 个人维护

**自托管房产问答助手：RAG 语义检索自己的房源目录**

面向房产搜索、财务分析与市场洞察的开源对话助手：对自有房源目录建立语义索引，自然语言查询经混合检索（ChromaDB + MMR 重排）返回匹配房源并列出出处；聊天内嵌抵押计算、租买对比、ROI、CMA、估值等工具，支持 9 种语言。提供 FastAPI 后端 + Next.js 前端，Docker Compose 自托管、托管平台一键部署或 CI 部署三种方式；查询复杂度分类器在纯 RAG、增强 RAG 与带工具 Agent 间路由。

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

- 17 个 LLM 提供商多路由，自动回退链，按请求头/参数选择
- 混合 RAG + ChromaDB 向量检索与 MMR 重排
- 内置财务工具链：抵押计算、rent-vs-buy、ROI、TCO、CMA、多年期估值预测
- 支持自托管、托管平台与 CI 部署，发布多架构 GHCR 镜像

## 适用场景

- 用自己的房源目录搭建自然语言房产搜索与问答
- 为购房客户在聊天中做抵押、租金对比、ROI 与估值分析
- 按城市/街区做房产市场趋势分析
- 上传自有文档建立可查询的房产知识库

## 场景标签

`RAG` `聊天机器人` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L7: An open-source conversational assistant for property search, financial analysis
> L190: |**Conversational search**|Natural-language queries with automatic filter extraction; hybrid semantic + keyword re
> L217: |LLM providers|OpenAI, Anthropic, Google, Grok, DeepSeek, MiniMax, OpenRouter, Together AI, Fireworks AI, HuggingF

## 星数曲线

```mermaid
xychart-beta
    title "AleksNeStu/ai-real-estate-assistant 星数(近 12 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-06", "2026-12-07"]
    y-axis "stars" 319 --> 333
    line [320, 321, 322, 323, 325, 326, 325, 326, 327, 330, 331, 332]
```

2026-11-07 320 → 2026-12-07 332（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `13b777fd97bf` · [字段定义](../../DATASET.md)*
