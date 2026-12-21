# hybroai/hybro

⭐ 26 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/hybroai/hybro) · [官网](https://hybro.ai) · 组织维护

**连接本地与远程 AI agent 的开源互操作平台**

Hybro AI 是面向 agent 互操作的开源基础设施：独立构建的本地与远程 agent 通过 A2A 协议通信协作、执行多步工作流，用户通过检查规则（Allow/Deny/Ask）控制 agent 调用。后端为异步 FastAPI，前端为 Next.js 仪表板，提供实时 SSE 流、agent 时间线、A2A Inspector、执行房间与 MCP 网关。单个 Docker 镜像内含 UI、API、MCP 网关、MongoDB 与五个内置 agent；模型提供商需在浏览器设置中配置后方可使用 LLM 相关 agent，Echo Agent 与 MCP 无需密钥即可工作。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 A2A 协议的 agent 互操作与消息路由
- 单容器运行 UI、API、MCP 网关、MongoDB 与内置 agent
- 检查规则按 agent 与 Allow/Deny/Ask 控制调用
- 内置 MCP 网关，客户端经 Bearer token 接入

## 适用场景

- 让多个专项 agent 在执行房间协作完成多步任务
- 注册自建 A2A agent 并用子网分组管理
- 通过 MCP 客户端远程调用 agent 并处理审批问答

## 场景标签

`Agent 框架` `多智能体` `工作流自动化` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L16: Hybro AI is open-source interoperability infrastructure for AI agents. It lets independently built local and remote
> L23: Hybro AI allows developers and teams to deploy, coordinate, and inspect clusters of autonomous AI agents. Powered b

## 星数曲线

```mermaid
xychart-beta
    title "hybroai/hybro 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-21"]
    y-axis "stars" 19 --> 27
    line [20, 23, 25, 26, 26]
```

2026-11-22 20 → 2026-12-21 26（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `004bc44dbab4` · [字段定义](../../DATASET.md)*
