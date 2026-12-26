# NimbleBrainInc/nimblebrain

⭐ 29 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/NimbleBrainInc/nimblebrain) · [官网](https://nimblebrain.ai) · 组织维护

**自托管的 MCP 应用与 agent 自动化运行时**

开源运行时，在用户自有基础设施上运行 agent 与 MCP 应用：安装 MCP 应用可获得带侧边栏交互 UI 的工具集，agent 支持按需触发或 cron 定时运行，并实现 ext-apps host 与工具循环（默认 10 次迭代上限）。架构上同时充当 MCP 客户端与服务器，ToolRegistry 将远程连接器工具聚合进统一命名空间；以 Docker 镜像（GHCR）或 Bun 源码方式部署，HTTP API 全部走工作区隔离与鉴权。运行时本身不执行 agent，需配套 agent worker。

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

- 同时作为 MCP 客户端与服务器，聚合远程连接器工具到统一命名空间
- MCP 应用附带侧边栏交互 UI 与 agent-UI 数据同步
- 支持按需或 cron 定时运行的 agent 自动化
- Skills 机制注入系统提示并按任务限定工具访问

## 适用场景

- 在自有服务器上自托管 MCP 应用与工具聚合入口
- 为团队工作区配置定时运行的 agent 自动化任务
- 将已安装工具集通过 MCP 端点暴露给外部客户端

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L8: NimbleBrain Platform is the open-source runtime that runs agents and MCP apps on your systems, in your own infrastru
> L98: NimbleBrain is both an MCP **client** (connecting to remote connectors over HTTP/SSE, and to the platform's own cap

## 星数曲线

```mermaid
xychart-beta
    title "NimbleBrainInc/nimblebrain 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-05", "2026-12-18", "2026-12-26"]
    y-axis "stars" 27 --> 31
    line [28, 29, 30, 29, 29]
```

2026-11-27 28 → 2026-12-26 29（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `9c3ff545ddc1` · [字段定义](../../DATASET.md)*
