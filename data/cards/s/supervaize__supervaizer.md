# supervaize/supervaizer

⭐ 15 · Python · MPL-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/supervaize/supervaizer) · [官网](https://runwaize.com) · 组织维护

**向 Supervaize Studio 暴露 AI agent 的 Python 控制器 SDK**

Python 控制器 SDK，实现 Google 的 Agent-to-Agent（A2A）协议，供开发者把已有的 Python agent 接入 Supervaize Studio。SDK 本身不含 agent 业务逻辑，agent 通过声明式契约注册 Job、Case、Step、Resource、Surface、Action 等对象，Studio 据此生成通用操作界面；传输层基于 A2A JSON-RPC 与 SSE 事件流，界面文档用 A2UI 描述。提供 CLI（scaffold/start/migrate/login）、本地模式与内置 Hello World 参考实现。当前处于 Beta，2.0 移除了旧的 V2 前缀 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 实现 A2A 协议的发现、Agent Card、JSON-RPC 调用与 SSE 事件
- 声明式操作契约：Jobs/Cases/Steps/Resources/Surfaces/Actions
- 提供 scaffold、migrate、login、start 等 CLI 命令
- 本地模式（127.0.0.1 绑定）与内置 Hello World 参考实现

## 适用场景

- 把已有的 Python agent 接入 Supervaize Studio 进行管理
- 构建跨系统可发现、可交互的多 agent 工作流
- 为 agent 声明可被 Studio 渲染的操作界面与人工审核步骤

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L6: Supervaizer is the Python controller SDK for exposing AI agents to Supervaize Studio through the Supervaizer operati
> L10: - A2A for discovery, Agent Cards, JSON-RPC controller calls, and SSE events
> L14: Supervaizer does not contain agent business logic. Agents declare their resources, surfaces, actions, and artifacts

## 星数曲线

```mermaid
xychart-beta
    title "supervaize/supervaizer 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-11-30 15 → 2026-12-29 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `43c0c8bb31bd` · [字段定义](../../DATASET.md)*
