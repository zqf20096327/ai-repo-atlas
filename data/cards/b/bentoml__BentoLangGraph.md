# bentoml/BentoLangGraph

⭐ 13 · Python · 推送 2026-12-10 · [GitHub](https://github.com/bentoml/BentoLangGraph) · 组织维护

**用 BentoML 将 LangGraph Agent 部署为 REST API 的参考实现**

提供以 BentoML 服务化 LangGraph Agent 应用的参考工程：将 Agent 暴露为 REST API，支持同步与基于队列的异步两种调用方式，可本地运行或部署到 Docker/Kubernetes。LLM 侧可选择外部 API（如 Claude 3.5 Sonnet、Ministral 8B），或与 Agent 服务一同部署自托管的开源模型。代码设计为可改写的基础模板，用于构建定制化 Agent 方案。附 DuckDuckGo 搜索工具限流的排查与替换示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 LangGraph Agent 暴露为 REST API
- 同步与异步（队列）两种调用方式
- 支持本地、Docker、Kubernetes 三种部署形态
- 可搭配外部 LLM API 或自托管开源 LLM

## 适用场景

- 把 LangGraph Agent 快速封装成 REST API 供系统集成
- 在 Kubernetes 上部署 Agent 服务
- 自托管开源 LLM 与 Agent 一起部署

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: This repo demonstrates how to serve LangGraph agent application with BentoML.
> L7: - **AI Agent Serving**: Serving LangGraph Agent as REST API for easy integration
> L12: This project serves as a reference implementation designed to be hackable, providing a foundation for building and 

## 星数曲线

```mermaid
xychart-beta
    title "bentoml/BentoLangGraph 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-03 13 → 2027-01-02 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `3819acc663f0` · [字段定义](../../DATASET.md)*
