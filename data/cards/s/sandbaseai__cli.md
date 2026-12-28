# sandbaseai/cli

⭐ 184 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/sandbaseai/cli) · [官网](https://sandbaseai.github.io/cli/) · 组织维护 · 中文 README

**连接 26 个 AI 客户端与 4,500+ 模型/API 的 CLI 和本地 MCP 服务器**

SandBase CLI 通过本地 MCP 桥接将 Cursor、Claude Code、Codex 等 26 个 AI 客户端接入 SandBase 模型与数据 API 目录，支持搜索模型、查询价格、检查 schema 并执行调用，免于分别管理各厂商 API key。提供发现、检查、运行状态、余额查询等工具，数据 API 每组织每日 100 次免费额度，模型按调用计费。需 Node.js 20+，通过 npm 或 Homebrew 安装，浏览器授权后使用。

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

- 支持 26 个 AI 客户端的自动配置与连接
- discover→inspect→run 可审计工作流，运行前展示价格
- 本地 MCP 桥接无守护进程，密钥本地保存（0600 权限）
- 离线目录与只读 catalog 命令无需账号即可查看

## 适用场景

- 在多个 AI 编码工具中统一接入模型与数据 API
- 对比模型价格后再决定是否调用
- 让 agent 在花费前先发现并检查候选端点

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L14:  SandBase CLI connects AI clients to 4,500+ AI models and APIs
> L29: Connect your AI assistant to SandBase models and data APIs through the Model Context Protocol. Search, work with so
> L292: 2. API key saved locally (file permissions `0600`)

## 星数曲线

```mermaid
xychart-beta
    title "sandbaseai/cli 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-04", "2026-12-05", "2026-12-28"]
    y-axis "stars" 183 --> 187
    line [186, 185, 184, 184]
```

2026-11-29 186 → 2026-12-28 184（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `e9c71b5f3454` · [字段定义](../../DATASET.md)*
