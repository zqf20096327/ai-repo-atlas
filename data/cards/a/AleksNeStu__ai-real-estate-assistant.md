# AleksNeStu/ai-real-estate-assistant

⭐ 332 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/AleksNeStu/ai-real-estate-assistant) · [官网](https://realty.kittray.com) · 个人维护

**自托管 AI 房产问答助手：自然语言搜房与财务分析**

面向房产搜索场景的对话式助手：用户以自然语言提问，系统基于自有房源目录做混合语义+关键词检索（ChromaDB、MMR 重排），并在聊天中提供抵押计算、租买对比、ROI、TCO、估值与多年价格预测等工具调用。支持 9 种语言、交互地图、文档上传问答与城市市场分析。部署方式包括托管平台一键部署、VPS Docker Compose、CI 自动部署与拉取 GHCR 镜像；默认用内置演示模型，接入自备 provider key 后切换。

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

- 混合 RAG + 向量检索（ChromaDB + MMR 重排），带查询复杂度分类路由
- 18 家 LLM 提供商路由与自动回退链，可按请求指定 provider
- 聊天背后的工具带：抵押计算、租买对比、ROI、TCO、CMA、AI 估值
- 9 种语言本地化，AI 输出带 EU AI Act 合规标签

## 适用场景

- 用自己的房源目录搭建自然语言搜房与问答站点
- 为购房客户提供抵押、租买对比、ROI 等财务分析工具
- 上传自有文档并对其提问，构建房产知识库
- 在自有 VPS 上私有化部署完整房产搜索与市场分析应用

## 场景标签

`聊天机器人` `RAG` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L7: An open-source conversational assistant for property search, financial analysis
> L190: |**Conversational search**|Natural-language queries with automatic filter extraction; hybrid semantic + keyword re
> L199: 1. **Multi-provider LLM routing** — `18` providers with an automatic fallback

## 星数曲线

```mermaid
xychart-beta
    title "AleksNeStu/ai-real-estate-assistant 星数(近 10 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-06", "2026-12-07", "2026-12-14"]
    y-axis "stars" 322 --> 333
    line [323, 325, 326, 325, 326, 327, 330, 331, 332, 332]
```

2026-11-15 323 → 2026-12-14 332（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `3e3b729bb63b` · [字段定义](../../DATASET.md)*
