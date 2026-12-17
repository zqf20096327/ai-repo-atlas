# ben-vargas/ai-sdk-provider-claude-code

⭐ 375 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/ben-vargas/ai-sdk-provider-claude-code) · 个人维护

**让开发者经 Vercel AI SDK 调用 Claude Agent SDK 的社区提供者**

一个 Vercel AI SDK 的社区 provider，通过官方 @anthropic-ai/claude-agent-sdk 与 Claude Code CLI 接入 Claude 模型。维护五条版本线（4.x 对应 AI SDK v7 至 0.x 对应 v4），v2 起迁移到 Claude Agent SDK 并改为显式配置（默认不加载系统提示与文件系统设置）。支持流式输出、会话管理（创建/恢复/分叉/删除）、MCP 与图像输入，以及经 CLI outputFormat 的原生结构化输出校验。非官方，与 Anthropic/Vercel 无隶属关系，需 Node.js ≥ 22、Zod ^4.1.8，ESM-only。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 Claude Agent SDK 封装为 Vercel AI SDK provider，支持多版本线（v4–v7）
- 支持原生结构化输出：CLI 按 schema 校验并在不匹配时要求模型重试
- 支持会话管理、MCP、回调、query-controller 与图像输入
- format 关键词客户端剥离等 CLI 结构化输出限制的缓解机制

## 适用场景

- 在 Vercel AI SDK 应用中以统一接口调用 Claude 模型
- 需要流式文本与结构化 JSON 输出的 Node.js 应用
- CI/CD 与多租户场景下显式配置 Claude 运行环境

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L12: **ai-sdk-provider-claude-code** lets you use Claude via the Vercel AI SDK through the official `@anthropic-ai/claud
> L103: This release ports the provider to AI SDK v7 / `LanguageModelV4`, adds first-class Claude Agent SDK callback, quer
> L106: - ESM-only package output; CommonJS `require()` is no longer available

## 星数曲线

```mermaid
xychart-beta
    title "ben-vargas/ai-sdk-provider-claude-code 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-22", "2026-11-26", "2026-12-07", "2026-12-10", "2026-12-17"]
    y-axis "stars" 372 --> 376
    line [373, 374, 373, 374, 375, 375]
```

2026-11-18 373 → 2026-12-17 375（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e62d64d022a0` · [字段定义](../../DATASET.md)*
