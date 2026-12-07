# sandbaseai/cli

⭐ 184 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/sandbaseai/cli) · [官网](https://sandbaseai.github.io/cli/) · 组织维护 · 中文 README

**把 25 种 AI 客户端接入 2900+ 模型与数据 API 的 CLI/MCP 桥**

SandBase CLI 是一个本地 MCP 桥与命令行工具：运行 connect 完成浏览器 OAuth 授权后，将 Claude Code、Cursor、Codex 等客户端配置到统一的 SandBase API，可调用 LLM、图像、视频、音频模型及搜索、社交、爬取、电商、金融类数据 API。提供 discover/inspect/run 等工具与 doctor、catalog、unregister 命令；数据 API 每组织每日 100 次免费调用，之后按次计费。需要 Node.js 20+；无后台进程。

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

- 一条命令为 25 个客户端自动配置本地 MCP 桥，支持回滚（unregister）
- 统一账户调用 2900+ 模型/API，无需分别管理各家密钥
- discover/inspect 先行确认模式与价格后再计费执行，运行记录可查
- GitHub 发布附带 SHA-256 校验，支持 npm/Homebrew 安装

## 适用场景

- 在多个 AI 编码工具间共享同一套模型与数据 API 接入
- 让 agent 通过 sandbase_* 工具搜索数据并调用图像/视频模型
- 无本地客户端时直接在终端用 API key 调用模型与数据 API

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L14:  SandBase CLI connects AI clients to 2,900+ AI models and APIs
> L24: Connect your AI assistant to SandBase models and data APIs through the Model Context Protocol. Search, work with so
> L52: inspect, and run available SandBase models and APIs through the local MCP bridge.

## 星数曲线

```mermaid
xychart-beta
    title "sandbaseai/cli 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 183 --> 187
    line [184, 185, 186, 185, 184, 184]
```

2026-11-07 184 → 2026-12-07 184（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `45be8ac00a29` · [字段定义](../../DATASET.md)*
