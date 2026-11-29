# AleksNeStu/ai-real-estate-assistant

⭐ 327 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/AleksNeStu/ai-real-estate-assistant) · [官网](https://realty.kittray.com) · 个人维护 · 中文 README

**自托管房产问答助手：自然语言检索自有房源并给金融分析**

开源对话式房产助手，覆盖房源检索、金融分析与市场洞察：对自有房源目录做语义索引，支持自然语言查询（如“克拉科夫 50 万以下两居室”）。聊天后台带工具集（房贷计算、租买对比、ROI、TCO、估值与多年价格预测），检索采用 ChromaDB 混合语义+关键词与 MMR 重排，含查询复杂度分类器路由。提供 17 个 LLM 供应商接入与自动回退链、9 种语言、FastAPI 后端与 Next.js 前端，支持托管平台一键部署、VPS compose、CI 部署或直接拉取 GHCR 多架构镜像。Quick start 无需 API key 即可用内置演示模型。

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

- 17 个 LLM 供应商路由与自动回退链，按请求切换模型
- 混合 RAG + 向量检索（ChromaDB + MMR 重排）
- 聊天内置工具集：房贷、租买对比、ROI、TCO、CMA、估值预测
- 多种部署路径：Render 一键、VPS compose、CI 自动部署、GHCR 多架构镜像

## 适用场景

- 在自己的服务器上为自有房源目录搭建自然语言搜索
- 给房产网站加聊天助手与房贷/ROI 等金融计算工具
- 用示例 Excel/CSV 样表试跑房源导入与分析链路

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L7: An open-source conversational assistant for property search, financial analysis
> L190: |**Conversational search**|Natural-language queries with automatic filter extraction; hybrid semantic + keyword re
> L202: 2. **Hybrid RAG + vector search** — a query-complexity classifier routes

## 星数曲线

```mermaid
xychart-beta
    title "AleksNeStu/ai-real-estate-assistant 星数(近 10 点)"
    x-axis ["2026-10-27", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 319 --> 328
    line [320, 321, 322, 323, 325, 326, 325, 326, 327, 327]
```

2026-10-27 320 → 2026-11-29 327（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `2f8e0c094e53` · [字段定义](../../DATASET.md)*
