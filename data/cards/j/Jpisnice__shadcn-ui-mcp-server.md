# Jpisnice/shadcn-ui-mcp-server

⭐ 3,140 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Jpisnice/shadcn-ui-mcp-server) · 个人维护

**给 AI 助手提供 shadcn/ui 组件信息与代码的 MCP 服务器**

一个 Model Context Protocol 服务器，向 AI 助手开放 shadcn/ui v4 的组件源码、演示、区块与元数据，支持 React、Svelte、Vue、React Native 四种实现，可切换 Radix/Base UI 原语库。传输上提供 stdio、Streamable HTTP 与 dual 三种模式，HTTP 模式为无状态端点适配多客户端部署，支持 Docker Compose 与 MCPB 一键安装。通过 GitHub API 拉取数据并内置缓存与限流处理，GitHub token 可选用于提高速率限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 React/Svelte/Vue/React Native 四种 shadcn 实现的组件源码与区块
- 支持 stdio、Streamable HTTP、dual 三种传输模式（MCP spec 2026-07-28）
- npx 一行启动，提供 Claude Desktop .mcpb 一键安装包与 Docker Compose 部署
- GitHub API 智能缓存与限流处理，参数自动补全

## 适用场景

- 让 AI 编辑器/Agent 在写 UI 时直接获取 shadcn 组件的用法与源码
- 多客户端生产环境通过无状态 HTTP 端点横向扩展部署
- 对比同一组件在四种框架下的实现方式
- 快速获取仪表盘、表单等完整区块做原型

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L11: A Model Context Protocol (MCP) server that provides AI assistants with comprehensive access to shadcn/ui v4 compone
> L52: The server implements the **2026-07-28 MCP specification** (via MCP TypeScript SDK v2) and stays compatible with 20
> L199: - **AI-Powered Development** - Let AI assistants build UIs with shadcn/ui

## 星数曲线

```mermaid
xychart-beta
    title "Jpisnice/shadcn-ui-mcp-server 星数(近 19 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 3113 --> 3141
    line [3115, 3116, 3117, 3120, 3121, 3123, 3122, 3125, 3127, 3131, 3132, 3134, 3133, 3134, 3135, 3136, 3138, 3139, 3139]
```

2026-12-04 3,115 → 2027-01-02 3,139（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `0d2cd7aa88b0` · [字段定义](../../DATASET.md)*
