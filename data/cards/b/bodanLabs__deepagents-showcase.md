# bodanLabs/deepagents-showcase

⭐ 11 · Python · 推送 2026-02-05 · [GitHub](https://github.com/bodanLabs/deepagents-showcase) · 组织维护

**演示如何用 LangChain Deep Agents 构建分层多步 AI 系统的全栈示例**

一个可运行的全栈聊天示例工程：FastAPI 后端运行一个基于 OpenAI 的 Deep Agent，通过 SSE 流式返回结果；React + assistant-ui 前端展示聊天界面、工具调用、推理过程与文件预览。工程演示任务分解、规划、子 Agent 委派与长时间运行的编排方式，采用 pnpm monorepo 组织前后端，提供源码启动与 Docker Compose 两种运行路径，后端需配置 OpenAI API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- FastAPI 后端经 /api/chat 与 /api/chat/stream 以 SSE 流式输出
- React 18 + assistant-ui 前端展示工具调用、推理与文件预览
- 支持 git clone 源码与 Docker Compose 两种运行方式
- 通过环境变量配置模型（OPENAI_MODEL，默认 openai:gpt-4o-mini）

## 适用场景

- 学习 Deep Agents 的任务分解与子 Agent 委派机制
- 作为带流式工具调用展示的聊天应用起点
- 参考其 FastAPI + SSE + assistant-ui 的前后端集成方式

## 场景标签

`Agent 框架` `多智能体` `聊天机器人` `教程课程` · 领域:Agent 开发

## 证据(README 行号)

> L3: A full-stack chat application that showcases **LangChain Deep Agents** with a FastAPI backend and a React frontend b
> L9: - **`apps/api`** — FastAPI service that runs a Deep Agent (OpenAI), exposes `/api/chat` and `/api/chat/stream`, and 
> L16: |Backend|Python 3.11+, FastAPI, LangChain, Deep Agents, OpenAI|

## 星数曲线

```mermaid
xychart-beta
    title "bodanLabs/deepagents-showcase 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-02 10 → 2027-01-01 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `c27e3fd65ce0` · [字段定义](../../DATASET.md)*
