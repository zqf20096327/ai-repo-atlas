# sectr-dev/sectr

⭐ 5 · Rust · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/sectr-dev/sectr) · [官网](https://sectr.dev) · 组织维护

**为 AI agent 前端与计算之间提供会话存储、流式与恢复的协调服务**

Sectr 定位为 agent 前端与计算之间的数据库与协调器：为基于 OpenAI Agents SDK、LangGraph、Pydantic AI 编写的 agent 添加两行代码，即可获得逐 token 流式输出、完整会话存储（journal）、挂起后精确恢复的持久化执行，以及工具调用的人工审批编排。提供统一 AG-UI/HTTP/SSE 端点对接 CopilotKit 等前端。可通过 sectr CLI 本地开发与部署到 Sectr Run、Lambda、Cloud Run 或自有容器，也可用 Docker Compose 自托管（Apache-2.0）。当前为 Beta，API 会有变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- agent 挂起时缩容到零，之后从 journal 精确恢复
- 内建工具审批：挂起等待人工决定后恢复执行
- 统一 AG-UI 端点适配 CopilotKit 及其他前端
- 支持 Sectr Run、Lambda、Cloud Run、自有容器或 Docker 自托管

## 适用场景

- 为已有 agent 加上流式输出与会话存储
- 工具调用需要人工审批后继续执行的流程
- 将 Python agent 部署到 Lambda/Cloud Run 等自有计算
- 自托管完整 agent 会话与协调栈

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L16: Sectr is the missing database and coordinator between an AI agent's frontend
> L24: Every agent you write gets the same APIs, durability, observability and debugging, whatever its framework or comput
> L40: - **Bring your framework:** the OpenAI Agents SDK, LangGraph and Pydantic AI, with more planned.

## 星数曲线

```mermaid
xychart-beta
    title "sectr-dev/sectr 星数(近 4 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-15", "2026-12-18"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-12 3 → 2026-12-18 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `a0c19feb346d` · [字段定义](../../DATASET.md)*
