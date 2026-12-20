# eat-pray-ai/yutu

⭐ 755 · Go · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/eat-pray-ai/yutu) · [官网](https://yutu.ifor.dev) · 个人维护

**给开发者用 AI 自动化 YouTube 工作流的 CLI/MCP/Agent 工具**

yutu 是一个 Go 编写的工具，同时以三种形态提供：终端 CLI、MCP 服务器和内置 Agent（Miffy）。它调用 YouTube Data API v3（可选 Analytics/Reporting API）来自动化视频上传、评论/播放列表/频道品牌管理等工作流，并内置 YouTube 增长与 SEO 知识；还可通过 npx 安装 skill，为外部 AI Agent 提供 YouTube 领域知识与操作能力。需要 Google Cloud 项目与 OAuth 凭据。默认构建含 Gemini 支持，OpenAI/Anthropic/WebUI 需通过构建标签开启。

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

- CLI、MCP server、AI Agent 三种形态共享同一套 YouTube 操作
- mcp setup 一条命令接入 claude/opencode 等多个 AI Agent
- 提供 youtube-automation skill 扩展外部 Agent 的 YouTube 领域知识
- 提供 cryptographically signed attestation 供验证安装完整性

## 适用场景

- 从命令行批量上传和管理 YouTube 视频与播放列表
- 把 YouTube 操作作为 MCP 工具接入自己的 AI Agent
- 让内置 Agent 代为执行频道内容管理与 SEO 优化

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L22: `yutu` is a CLI, MCP server, and AI Agent to automate YouTube workflows — from uploading and optimizing videos to m
> L159: `yutu` provides an Agent mode (Miffy) to automate YouTube workflows. The Agent can retrieve, create, update, and d

## 星数曲线

```mermaid
xychart-beta
    title "eat-pray-ai/yutu 星数(近 19 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 727 --> 757
    line [730, 729, 730, 732, 736, 738, 739, 740, 741, 742, 744, 743, 746, 747, 748, 750, 753, 754, 755]
```

2026-11-20 730 → 2026-12-20 755（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5fc5bfef32b7` · [字段定义](../../DATASET.md)*
