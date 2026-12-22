# langchain-ai/streaming-cookbook

⭐ 59 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/langchain-ai/streaming-cookbook) · 组织维护

**LangChain/LangGraph 流式功能可运行示例集**

LangChain 官方维护的流式（streaming）示例集，覆盖 LangGraph、LangChain agents、Deep Agents 及 React/Angular/Svelte/Vue 前端 SDK。每个概念提供 TypeScript 和/或 Python 包，通过共享 .env 配置 provider key，用 pnpm 与 uv 运行；示例包括终端流式脚本、多模态故事书、生成式 UI、断线重连、自定义后端与代码评审 Deep Agent。注意：所有示例基于已声明弃用的 v3 event streaming API，仓库已停止维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一概念提供 TypeScript 与 Python 双实现，多个 Python 后端可对接同一 React 前端
- 覆盖流式协议、消息投影、子图/子代理发现、中断恢复与断线重连回放
- 示例涵盖生成式 UI（A2UI/OpenUI）与图像/音频/视频媒体流投影

## 适用场景

- 学习 LangGraph 与 LangChain agent 的流式事件用法
- 为 React/Vue/Angular/Svelte 前端接入 LangGraph 流式后端找参考实现
- 参考多模态流式输出（文本/图像/音频/视频）的示例结构

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L8: This cookbook collects runnable examples for the new streaming features across LangGraph, LangChain agents, Deep Age
> L53: Each concept below has a **TypeScript** and/or **Python** package. Several UI
> L4: > Every example here is built on event streaming (`streamEvents(..., { version: "v3" })`, `stream_events(..., versio

## 星数曲线

```mermaid
xychart-beta
    title "langchain-ai/streaming-cookbook 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-16", "2026-12-22"]
    y-axis "stars" 57 --> 60
    line [58, 59, 59]
```

2026-11-23 58 → 2026-12-22 59（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `0a12797685c8` · [字段定义](../../DATASET.md)*
