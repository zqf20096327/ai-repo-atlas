# kekePower/cognito-ai-search

⭐ 284 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/kekePower/cognito-ai-search) · [官网](https://blog.kekepower.com/blog/2025/may/30/new_release_-_cognito_ai_search_120.html) · 个人维护

**自托管的隐私 AI 搜索页：本地 LLM 生成答案+SearXNG 搜索**

自托管的搜索页面，由两部分组成：通过 Ollama 接入本地 LLM（如 LLaMA/Mistral）生成 AI 回答，以及调用自托管 SearXNG 实现聚合多个搜索引擎的匿名网页搜索。设计目标是数据不出本机，对话与搜索记录不被第三方收集，支持离线使用本地 AI。提供 Docker Hub 预构建镜像，通过环境变量配置 Ollama/SearXNG 地址与默认模型；浏览器要求 Chrome/Edge 111+、Firefox 128+、Safari 16.4+。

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

- 通过 Ollama 集成本地 AI 模型，对话数据留在本机
- 自托管 SearXNG 元搜索，聚合多来源结果且不记录查询
- 提供 Docker 预构建镜像，环境变量配置接入点
- 支持 IPv6 配置与明暗主题

## 适用场景

- 自托管一个不记录搜索记录的聚合搜索入口
- 用本地模型离线获得 AI 问答
- 在家庭服务器上搭建隐私优先的 AI 搜索页

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L3: Cognito AI Search offers a secure and private way to find information and get answers. It's designed for individuals
> L22: Imagine having an AI assistant that operates entirely on your own computer. Cognito AI Search makes this possible b
> L30: When you need to search the wider internet, Cognito AI Search uses a self-hosted instance of SearXNG. This is a pow

## 星数曲线

```mermaid
xychart-beta
    title "kekePower/cognito-ai-search 星数(近 3 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-12-10"]
    y-axis "stars" 282 --> 285
    line [283, 284, 284]
```

2026-11-11 283 → 2026-12-10 284（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `47b41ef865ea` · [字段定义](../../DATASET.md)*
