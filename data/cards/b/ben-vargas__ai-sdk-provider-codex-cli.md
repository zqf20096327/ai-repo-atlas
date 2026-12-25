# ben-vargas/ai-sdk-provider-codex-cli

⭐ 75 · TypeScript · MIT · 推送 2026-11-02 · [GitHub](https://github.com/ben-vargas/ai-sdk-provider-codex-cli) · 个人维护

**让 AI SDK 通过 Codex CLI 调用 ChatGPT 订阅的社区 provider**

Vercel AI SDK v7 的社区 provider 包，通过 spawn OpenAI Codex CLI 使开发者能用 ChatGPT Plus/Pro 订阅（OAuth 登录）或 OPENAI_API_KEY 调用模型。提供两种模式：codexExec 每次调用新起进程，codexAppServer 为持久 JSON-RPC 客户端、支持真实增量流式与有状态线程；配合 generateText/streamText/generateObject 使用。仅支持 Node >= 22，ESM-only，依赖已安装并认证的 Codex CLI 0.156.x。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双 provider 架构：codexExec 进程模式与 codexAppServer 持久 JSON-RPC 模式
- app-server 模式支持增量文本 delta 流式与有状态线程
- listModels() 按已装 Codex CLI 发现可用模型 slug
- 支持图像输入（本地二进制与远程 URL）与 Zod JSON 对象生成

## 适用场景

- 用 ChatGPT 订阅在 AI SDK 应用中调用 Codex CLI 模型
- 在 CI 或本地脚本中非交互式自动化调用模型
- 需要实时监控工具执行事件的流式场景

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: A community provider for Vercel AI SDK v7 that integrates OpenAI's Codex CLI (for example `gpt-6-astra`) using your
> L17: - `codexExec`: non-interactive `codex exec` (spawn a new process per call)
> L22: - Node-only (spawns a local process); supports CI and local dev

## 星数曲线

```mermaid
xychart-beta
    title "ben-vargas/ai-sdk-provider-codex-cli 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-10", "2026-12-22", "2026-12-25"]
    y-axis "stars" 71 --> 76
    line [72, 73, 74, 75, 75]
```

2026-11-26 72 → 2026-12-25 75（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `5316bb2bbf95` · [字段定义](../../DATASET.md)*
