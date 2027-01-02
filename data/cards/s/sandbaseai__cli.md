# sandbaseai/cli

⭐ 185 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/sandbaseai/cli) · [官网](https://sandbaseai.github.io/cli/) · 组织维护 · 中文 README

**连接 27 种 AI 客户端的 CLI/MCP 网关：搜模型、查价格、跑工具**

SandBase 提供一个 CLI 与 MCP server，把 Codex、Claude Code、Cursor 等 27 类客户端接入 8,500+ 模型与数据 API 目录，提供发现、inspect 定价、run/异步查询、余额与免费配额跟踪。数据 API 每组织每天 100 次免费调用，模型按调用计费；发现与检查操作免费。安装需 Node.js 20+，支持 npm、Homebrew、归档校验等方式；另提供 SandBase Harness 自托管 agent 运行时与可安装 Skills。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条 MCP 连接接入 8,500+ 模型与数据 API，无需逐个注册提供商账号
- 27 个客户端目标，19 个 CLI 适配器支持自动检测
- discover→inspect→run 的可审计工作流，定价/延迟/可用性实时返回
- doctor 命令验证凭据、MCP 桥与 Skill 配置，unregister 可回滚

## 适用场景

- 为本地 AI 编码客户端统一配置模型与数据 API 访问
- 调用模型前用 inspect 核对实时价格与输入 schema
- 让 agent 先做免费发现与检查，再确认执行付费调用
- 从终端搜索、检查并运行数据 API（搜索、社交、爬取、电商、金融）

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L18:  SandBase CLI connects AI clients to 8,500+ AI models and APIs
> L43: Connect your AI assistant to SandBase models and data APIs through the Model Context Protocol. Search, work with so
> L224: - **CLI adapters (19)** Codex · Claude Code · Cursor · Windsurf · Gemini CLI · OpenCode · Hermes · OpenClaw · Curs

## 星数曲线

```mermaid
xychart-beta
    title "sandbaseai/cli 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-31", "2027-01-02"]
    y-axis "stars" 183 --> 186
    line [185, 184, 185, 185]
```

2026-12-04 185 → 2027-01-02 185（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `116defd1cdaa` · [字段定义](../../DATASET.md)*
