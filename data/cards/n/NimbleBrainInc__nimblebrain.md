# NimbleBrainInc/nimblebrain

⭐ 29 · TypeScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/NimbleBrainInc/nimblebrain) · [官网](https://nimblebrain.ai) · 组织维护

**自托管 agent 运行时：部署 MCP 应用与定时多代理自动化**

开源的自托管运行时，在用户自有基础设施上运行 agent 与 MCP 应用：安装 MCP 应用后获得工具与侧边栏交互 UI，agent 可按需或按 cron 计划运行，支持多代理委托与技能驱动的提示组合。平台同时作为 MCP 客户端与服务器，通过 ToolRegistry 将连接器工具聚合为统一命名空间，并以 Streamable HTTP 端点向外部 MCP 客户端暴露工具。以 GHCR 容器镜像发布，本地开发需 Bun 与 Node.js 22+；运行时依赖 instance.json 启动。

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

- 同时作为 MCP 客户端与服务器，聚合远程连接器工具为统一命名空间
- MCP 应用安装后附带侧边栏交互 UI 与 agent-UI 数据同步
- 按需或 cron 计划运行 agent，支持多代理委托
- Skills（markdown+YAML）注入系统提示并按任务限定工具访问

## 适用场景

- 在自己的服务器上托管 MCP 应用与 agent 自动化
- 通过 cron 计划执行定时 agent 任务
- 将聚合后的工具集以 MCP 服务器形式提供给外部客户端

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L8: NimbleBrain Platform is the open-source runtime that runs agents and MCP apps on your systems, in your own infrastru
> L98: NimbleBrain is both an MCP **client** (connecting to remote connectors over HTTP/SSE, and to the platform's own cap
> L144: A connector is a remote MCP server the platform connects to over Streamable HTTP

## 星数曲线

```mermaid
xychart-beta
    title "NimbleBrainInc/nimblebrain 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-28", "2026-12-05", "2026-12-18", "2026-12-21"]
    y-axis "stars" 27 --> 31
    line [28, 29, 30, 29, 29]
```

2026-11-22 28 → 2026-12-21 29（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ca904c6af943` · [字段定义](../../DATASET.md)*
