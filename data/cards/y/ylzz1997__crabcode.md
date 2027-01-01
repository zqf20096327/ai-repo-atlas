# ylzz1997/crabcode

⭐ 17 · Python · 推送 2026-12-26 · [GitHub](https://github.com/ylzz1997/crabcode) · 个人维护 · 中文 README

**终端里的 Python AI 编码助手，前后端分离，兼容 Claude Code**

终端 AI 编码助手，采用前后端分离架构：crabcode-core 引擎负责 API 调用、工具执行、提示词构建、会话管理与 MCP 集成，暴露纯异步事件流接口；crabcode-cli 提供基于 rich + prompt_toolkit 的交互式 REPL。可选组件包括语义代码检索（USearch 向量索引）与多协议网关（REST/SSE/WebSocket/gRPC），可将核心引擎作为网络服务供 VSCode 扩展、Web UI 等客户端接入。提供会话分叉、持久目标、队列/转向式追问、检查点回滚、子代理与团队协作、定时任务等机制，通过 pip 安装，需配置 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- core/cli/search/gateway 四模块分离，core 暴露纯异步事件流接口
- 可选网关以 HTTP/gRPC/WebSocket 暴露服务，支持 password/publickey/mixed 认证
- 队列与转向两种追问模式、/goal 持久目标、/fork 会话分叉
- 快照检查点回滚、子代理与多代理团队协作、cron/间隔定时任务

## 适用场景

- 在终端里通过对话让 AI 代理读写代码并执行工具
- 将编码代理作为后端服务接入 VSCode 扩展或 Web UI
- 长任务中用持久目标、计划与检查点管理多轮会话
- 用语义检索在大型代码库中做自然语言代码查找

## 场景标签

`编码 Agent` `Agent 框架` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L7: AI coding assistant in the terminal — a Python reimplementation with a clean, frontend-backend separated architectur
> L13: - **crabcode-core**: The engine. Handles API calls, tool execution, prompt construction, session management, and MC

## 星数曲线

```mermaid
xychart-beta
    title "ylzz1997/crabcode 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-03 17 → 2027-01-01 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7e879d096d48` · [字段定义](../../DATASET.md)*
