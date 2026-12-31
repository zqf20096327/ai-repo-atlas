# sandbaseai/cli

⭐ 185 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/sandbaseai/cli) · [官网](https://sandbaseai.github.io/cli/) · 组织维护 · 中文 README

**连接 27 个 AI 客户端的 CLI 与本地 MCP 服务器，检索模型/API 目录**

SandBase CLI 是一个终端工具与本地 MCP 服务器，将 Codex、Claude Code、Cursor、Gemini CLI 等 27 个 AI 客户端接入 5,200+ 模型与数据 API 目录，提供发现（discover）、检查输入 schema 与价格（inspect）、执行（run）、运行状态与成本追踪（runs）等命令。数据 API 提供每组织每日 100 次免费调用，模型按调用计费；发现与检查操作免费。要求 Node.js 20+，经 npm 或 Homebrew 安装，通过浏览器登录授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过本地 MCP 桥接为 27 个 AI 客户端提供统一连接，无需单独的提供商账户
- discover/inspect/run/runs/account 命令链：先查目录与价格、确认后再执行
- 数据 API 每组织每日 100 次免费调用，`sandbase inspect` 可在不调用时查看实时价格
- 离线目录浏览（`sandbase catalog --json`）与 doctor 只读自检

## 适用场景

- 在终端中为多个 AI 编码客户端统一配置模型与数据 API 接入
- 比较模型价格后再决定调用哪些端点
- 让 agent 按 discover→inspect→run 流程审计式调用搜索、媒体生成等 API

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L1: SandBase CLI and MCP server
> L18:  SandBase CLI connects AI clients to 5,200+ AI models and APIs
> L41: Connect your AI assistant to SandBase models and data APIs through the Model Context Protocol. Search, work with so

## 星数曲线

```mermaid
xychart-beta
    title "sandbaseai/cli 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-05", "2026-12-31"]
    y-axis "stars" 183 --> 187
    line [186, 185, 184, 185]
```

2026-12-02 186 → 2026-12-31 185（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `943bb1c1123c` · [字段定义](../../DATASET.md)*
