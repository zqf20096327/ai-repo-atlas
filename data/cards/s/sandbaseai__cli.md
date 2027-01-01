# sandbaseai/cli

⭐ 185 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/sandbaseai/cli) · [官网](https://sandbaseai.github.io/cli/) · 组织维护 · 中文 README

**把 27 个 AI 客户端接入 8500+ 模型与 API 的 CLI/MCP 服务**

SandBase CLI 是本地 CLI 与 MCP 服务器：通过 MCP 桥接将 Claude Code、Codex、Cursor、Gemini CLI 等 27 类客户端连接到 8,500+ 模型与数据 API（搜索、社交、爬取、电商、金融、图像/视频/音频生成），支持按任务发现模型（discover）、读取输入模式与定价（inspect）、确认后运行（run）并追踪运行状态与花费。数据 API 提供每组织每日 100 次免费调用，发现与检查不产生费用。需要 Node.js 20+，通过浏览器登录授权。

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

- 支持 27 个客户端目标，含 19 个 CLI 适配器与 Claude Desktop、ChatGPT 等
- discover→inspect→run 的可审计 agent 工作流，发现与检查免费
- 本地 MCP 桥按需启动，doctor 命令校验凭据与配置
- 提供 npm、Homebrew 与带 SHA-256 校验的发布包三种安装方式

## 适用场景

- 在多个 AI 编码客户端间共用一套 SandBase 模型与数据 API 连接
- 让 agent 先查定价再决定调用哪个模型或数据 API
- 从终端搜索模型并追踪运行状态与账户余额

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Connect 27 AI clients with @sandbaseai/cli. Search 8,500+ models and APIs, inspect prices, and track runs from your
> L41: Connect your AI assistant to SandBase models and data APIs through the Model Context Protocol. Search, work with so
> L288: │   Your Agent    │  MCP    │  Local Bridge │  HTTPS  │    SandBase API     │

## 星数曲线

```mermaid
xychart-beta
    title "sandbaseai/cli 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-31", "2027-01-01"]
    y-axis "stars" 183 --> 187
    line [186, 185, 184, 185, 185]
```

2026-12-03 186 → 2027-01-01 185（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b7535a4808e3` · [字段定义](../../DATASET.md)*
