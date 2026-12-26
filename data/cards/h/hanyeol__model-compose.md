# hanyeol/model-compose

⭐ 136 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/hanyeol/model-compose) · 个人维护

**用单个 YAML 声明式编排 AI 管线、Agent 与 MCP 服务的工具**

受 docker-compose 启发的 AI 编排工具：以一个 YAML 文件定义模型、Agent、工作流、工具与记忆等组件，通过协议适配器（HTTP/WebSocket/MCP）、组合引擎与运行时执行器构建聊天 API、RAG 管线、自主 Agent 和 MCP 服务器，无需编写编排代码。支持本地模型（PyTorch/vLLM/llama.cpp）与云端 API 混用，令牌、音频块与视频帧作为一等值在隔离组件间流式传输；内置 Gradio Web UI 自动生成、Redis 队列横向扩展、Docker 等多种运行时与人工审批暂停恢复机制。以 Python 包发布，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 YAML 文件声明式定义 100+ 组件的 AI 工作流
- 同一 YAML 可在本地、Docker、virtualenv、进程等运行时运行
- 任意工作流一行配置即可转为 MCP 服务器
- 令牌/音频块/视频帧端到端流式传输为一等值

## 适用场景

- 不写代码快速搭建带 Web UI 的聊天 API 或 RAG 管线
- 声明式构建使用工具的多步自主 Agent
- 把已有工作流以 MCP 形式接入 Claude、ChatGPT、Cursor
- 编排本地开源模型与云 API 混合的多模态处理管线

## 场景标签

`工作流自动化` `RAG` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L15: Build chat APIs, RAG pipelines, autonomous agents, and MCP servers without writing orchestration code — then run th
> L212: - **100+ components** — models, agents, HTTP/WebSocket clients, vector/graph stores, shell, browsers, and more

## 星数曲线

```mermaid
xychart-beta
    title "hanyeol/model-compose 星数(近 12 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 118 --> 137
    line [119, 121, 124, 123, 125, 126, 128, 129, 134, 135, 136, 136]
```

2026-11-27 119 → 2026-12-26 136（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `624c2ebfc76d` · [字段定义](../../DATASET.md)*
