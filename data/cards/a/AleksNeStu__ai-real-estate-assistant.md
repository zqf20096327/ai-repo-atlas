# AleksNeStu/ai-real-estate-assistant

⭐ 332 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/AleksNeStu/ai-real-estate-assistant) · [官网](https://realty.kittray.com) · 个人维护

**自然语言房产搜索助手：RAG 检索自有房源并做财务分析**

一个面向房产场景的开源对话助手：用户用自然语言提问（如克拉科夫 50 万以内两居室），系统对自有房源目录做语义检索并返回匹配房源，附来源标注。聊天背后带工具集（房贷计算、租买对比、ROI、TCO、估值与多年价格预测），支持 9 种语言。检索采用 ChromaDB 混合语义+关键词方案并做 MMR 重排；17 个 LLM 提供商可按请求路由并自动回退。MIT 许可，可部署到托管平台、自建 VPS 或拉取发布镜像。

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

- 自然语言搜索房源，混合 RAG + ChromaDB 向量检索与 MMR 重排
- 17 个 LLM 提供商路由与自动回退链，可按请求头/参数选择模型
- 聊天内置房贷、租买对比、ROI、TCO、CMA 与 AI 估值工具
- 三种部署路径：托管平台、自建 VPS（docker compose）、GHCR 镜像

## 适用场景

- 对自有房源目录搭建自然语言搜索与问答
- 为买家/租户提供房贷、租买对比与投资回报测算
- 按城市/街区查看市场趋势与区域分析
- 自托管部署并导入自己的房源数据文件

## 场景标签

`聊天机器人` `RAG` `语义搜索` · 领域:对话与助手

## 证据(README 行号)

> L7: An open-source conversational assistant for property search, financial analysis
> L190: |**Conversational search**|Natural-language queries with automatic filter extraction; hybrid semantic + keyword re
> L199: 1. **Multi-provider LLM routing** — `17` providers with an automatic fallback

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `c5b13c0e9d70` · [字段定义](../../DATASET.md)*
