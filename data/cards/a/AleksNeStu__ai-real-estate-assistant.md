# AleksNeStu/ai-real-estate-assistant

⭐ 335 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/AleksNeStu/ai-real-estate-assistant) · [官网](https://demo.propvectorai.com) · 个人维护

**开源 AI 房产问答助手：自然语言检索自有房源并做财务分析**

基于 RAG 与向量检索的房产对话助手：对自有房源目录做语义索引，支持自然语言查询并自动抽取过滤条件，检索层为 ChromaDB 混合语义+关键词检索加 MMR 重排；聊天背后挂载按揭计算、租买对比、ROI、TCO、估值与多年预测等工具，另有地图聚类、城市行情分析和 9 种语言界面。技术栈为 FastAPI + Next.js + PostgreSQL/SQLite，19 个 LLM 提供方带自动回退链，支持 Docker 自托管、托管平台与 Kubernetes 部署，MIT 许可。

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

- 自然语言查询房源，混合语义+关键词检索（ChromaDB + MMR 重排）
- 19 个 LLM 提供方，按请求头/参数选择模型并自动回退
- 聊天内置财务工具：按揭、租买对比、ROI、TCO、AI 估值与多年预测
- 查询复杂度分类器在纯 RAG、增强 RAG 与带工具 Agent 间路由

## 适用场景

- 在自己的服务器上搭建房源问答与搜索站点
- 让客户用一句话按预算和户型筛选房源
- 上传自己的房源表格（xlsx/csv）建立语义索引
- 为房源生成估值、ROI 与城市行情分析

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L7: An open-source conversational assistant for property search, financial analysis
> L122: |**Conversational search**|Natural-language queries with automatic filter extraction; hybrid semantic + keyword re
> L137: 3. **A complete reference stack** — FastAPI + Next.js `16` + ChromaDB, Docker

## 星数曲线

```mermaid
xychart-beta
    title "AleksNeStu/ai-real-estate-assistant 星数(近 9 点)"
    x-axis ["2026-11-23", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-06", "2026-12-07", "2026-12-18", "2026-12-21", "2026-12-22"]
    y-axis "stars" 324 --> 336
    line [325, 326, 327, 330, 331, 332, 334, 335, 335]
```

2026-11-23 325 → 2026-12-22 335（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `62c0b5d3dd20` · [字段定义](../../DATASET.md)*
