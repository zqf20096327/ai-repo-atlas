# picteus/picteus

⭐ 22 · TypeScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/picteus/picteus) · [官网](https://www.picteus.com) · 组织维护

**面向创作者的本地优先 AI 图像资产编目与编排框架**

Picteus 是一个本地优先的桌面与服务器平台，用于对 AI 生成图像资产进行编目、检查、标注与编排，通过结构化与向量持久层（SQLite + Chroma DB）支撑，并以扩展运行时连接本地与远程机器学习服务。架构含 NestJS 后端（OpenAPI 3.1 REST API）、React 前端、Electron 桌面壳、Python/TypeScript SDK 与内置扩展；内置集成覆盖 ComfyUI、Ollama、Claude、Gemini、Midjourney、Replicate 及 MCP 服务器。桌面端提供 Windows x64 与 macOS ARM 安装包，服务器端提供 Docker 镜像。许可证为 AGPL-3.0，目前处于 beta 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地优先架构：SQLite 关系元数据 + Chroma 向量嵌入检索
- 扩展机制：Python/TypeScript SDK 与隔离扩展运行时，含 MCP 服务器集成
- 本地与云双通道接入 ComfyUI、Ollama、Claude、Gemini、Midjourney、Replicate
- 提供桌面安装包与 Docker 容器两种分发形式

## 适用场景

- 对 AI 生成图像进行本地编目、分面检索与向量相似度搜索
- 通过 MCP 将图像搜索与工具暴露给 AI agent
- 以扩展方式接入本地 ComfyUI/Ollama 推理与云端生成服务
- 服务器/无头环境下用 Docker 部署资产编目服务

## 场景标签

`图像生成` `知识库管理` `语义搜索` · 领域:内容生成

## 证据(README 行号)

> L10: **Extensible local-first framework for indexing and orchestrating AI image assets.**
> L24: Picteus is a local-first desktop and server platform designed to catalog, inspect, annotate, and orchestrate AI-gen
> L67: - **Agentic interoperability**: Model Context Protocol (MCP) server integration, exposing Picteus tools and image s

## 星数曲线

```mermaid
xychart-beta
    title "picteus/picteus 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-26 22 → 2026-12-25 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `75c857525689` · [字段定义](../../DATASET.md)*
