# NimbleBrainInc/nimblebrain

⭐ 29 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/NimbleBrainInc/nimblebrain) · [官网](https://nimblebrain.ai) · 组织维护

**自托管运行时：在自有基础设施上运行 MCP 应用与 agent 自动化**

开源运行时平台，用于在自有基础设施上运行 agent 与 MCP 应用：以 MCP 客户端连接远程连接器并用 ToolRegistry 聚合工具，同时以 MCP 服务器形式经 Streamable HTTP 端点对外暴露工具集。提供 agent 循环（迭代上限默认 10、最大 25）、技能驱动的提示注入与工具范围限定、侧边栏交互 UI、按需或 cron 定时运行、工作区隔离配置。通过 Bun 运行，Docker 镜像发布于 GHCR，也支持本地开发模式。运行需配置身份标识文件 instance.json。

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

- 同时充当 MCP 客户端与服务器，经 ToolRegistry 聚合为统一工具命名空间
- 技能以 Markdown+YAML 定义，通过触发词与关键词两阶段匹配注入系统提示
- agent 循环带迭代上限与 token 预算控制，支持 cron 定时运行
- 实例级与工作区级双层配置实现工作区隔离

## 适用场景

- 在自有服务器上托管 MCP 应用与 agent 自动化任务
- 定时调度 agent 运行工具调用流程
- 将多个远程 MCP 服务器的工具聚合后提供给外部 MCP 客户端

## 场景标签

`Agent 框架` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L8: NimbleBrain Platform is the open-source runtime that runs agents and MCP apps on your systems, in your own infrastru
> L96: NimbleBrain is both an MCP **client** (connecting to remote connectors over HTTP/SSE, and to the platform's own cap
> L102: |`ModelPort`|LLM provider|`AnthropicModelAdapter` (prompt caching), `EchoModelAdapter` (tests)|

## 星数曲线

```mermaid
xychart-beta
    title "NimbleBrainInc/nimblebrain 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-28", "2026-12-05", "2026-12-18", "2026-12-19"]
    y-axis "stars" 27 --> 31
    line [28, 29, 30, 29, 29]
```

2026-11-20 28 → 2026-12-19 29（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `139a04bd5caf` · [字段定义](../../DATASET.md)*
