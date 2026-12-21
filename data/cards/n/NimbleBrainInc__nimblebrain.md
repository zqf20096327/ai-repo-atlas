# NimbleBrainInc/nimblebrain

⭐ 29 · TypeScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/NimbleBrainInc/nimblebrain) · [官网](https://nimblebrain.ai) · 组织维护

**自托管 agent 运行时：在自己的基础设施上运行 agent 与 MCP 应用**

NimbleBrain 是一个开源运行时平台，以 Docker 镜像（GHCR）或本地 Bun/Node 源码方式运行，用于承载 MCP 应用与 agent 自动化：安装 MCP 应用后提供交互式 UI、工具聚合、cron 定时运行与多 agent 委派。它同时是 MCP 客户端（连接远程 connector）和 MCP 服务器（通过每工作区 /mcp/<wsId> Streamable HTTP 端点对外暴露工具）。提供带认证的 HTTP API、基于 YAML frontmatter 的技能系统（触发词+关键词两阶段匹配）、按工作区隔离的配置边界。运行时自身不含 agent，每轮对话由独立 agent worker 执行。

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

- 同时作为 MCP 客户端与 MCP 服务器，ToolRegistry 聚合所有 connector 工具到统一命名空间
- 支持 cron 定时任务、多 agent 委派与应用侧边栏 UI 数据同步
- Skills 系统注入系统提示并按任务限定工具访问范围
- 按工作区隔离 connector、工具注册表与数据目录

## 适用场景

- 在自己的服务器上运行带定时调度能力的 agent 任务
- 聚合多个远程 MCP 服务器的工具并对外统一暴露
- 为 MCP 应用提供交互式 UI 托管环境

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L8: NimbleBrain Platform is the open-source runtime that runs agents and MCP apps on your systems, in your own infrastru
> L98: NimbleBrain is both an MCP **client** (connecting to remote connectors over HTTP/SSE, and to the platform's own cap
> L10: Ships as container images on GHCR (`ghcr.io/nimblebraininc/nimblebrain-runtime`, `ghcr.io/nimblebraininc/nimblebrai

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `4de82b2b18e2` · [字段定义](../../DATASET.md)*
