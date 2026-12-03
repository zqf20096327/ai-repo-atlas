# AleksNeStu/ai-real-estate-assistant

⭐ 330 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/AleksNeStu/ai-real-estate-assistant) · [官网](https://realty.kittray.com) · 个人维护

**房产搜索与市场分析的开源 AI 对话助手（RAG）**

面向房产场景的对话式助手：用户以自然语言查询房源，系统在自建目录上构建语义索引，提供混合语义+关键词检索（ChromaDB + MMR 重排）、按查询复杂度路由到 RAG / 增强 RAG / 带工具 Agent。聊天背后附带贷款计算、租买对比、ROI、TCO、估值与多年价格预测等工具，支持 9 种语言、交互式地图、城市市场分析与文档上传问答。提供 Docker Compose、GitHub Container Registry 镜像、Render 一键部署与 CI 自托管工作流，支持无 API key 的内置演示模型。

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

- 17 个 LLM 提供商的多路路由与自动 fallback 链
- 混合语义+关键词检索：ChromaDB + MMR 重排
- 聊天内财务工具：贷款、租买对比、ROI、TCO、估值与多年预测
- 多路径部署：Docker Compose / GHCR 多架构镜像 / Render / CI 自托管

## 适用场景

- 在自己的房源目录上搭建自然语言搜索与问答
- 为购房者提供贷款、ROI、租买对比等计算工具
- 生成城市与街区的市场分析报告
- 上传自己的文档并就内容向助手提问

## 场景标签

`聊天机器人` `RAG` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L190: |**Conversational search**|Natural-language queries with automatic filter extraction; hybrid semantic + keyword re
> L199: 1. **Multi-provider LLM routing** — `17` providers with an automatic fallback
> L217: |LLM providers|OpenAI, Anthropic, Google, Grok, DeepSeek, MiniMax, OpenRouter, Together AI, Fireworks AI, HuggingF

## 星数曲线

```mermaid
xychart-beta
    title "AleksNeStu/ai-real-estate-assistant 星数(近 11 点)"
    x-axis ["2026-10-31", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03"]
    y-axis "stars" 319 --> 331
    line [320, 321, 322, 323, 325, 326, 325, 326, 327, 330, 330]
```

2026-10-31 320 → 2026-12-03 330（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `317fedfc2166` · [字段定义](../../DATASET.md)*
