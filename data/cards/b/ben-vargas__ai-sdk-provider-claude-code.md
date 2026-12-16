# ben-vargas/ai-sdk-provider-claude-code

⭐ 375 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/ben-vargas/ai-sdk-provider-claude-code) · 个人维护

**让 Vercel AI SDK 通过 Claude Agent SDK 调用 Claude 的社区 provider**

非官方社区维护的 Vercel AI SDK provider：通过官方 @anthropic-ai/claude-agent-sdk 与 Claude Code CLI 接入 Claude 模型，支持 AI SDK v4–v7 多版本线（4.x 稳定支持 v7，旧版本线分别打 tag 维护）。提供会话管理（创建/恢复/分叉/删除）、流式输出、原生结构化输出（CLI 校验 schema 并自动重试），并逐版本记录破坏性变更与迁移指南。运行需 Node.js ≥22、Zod ^4.1.8，ESM-only；部分 V4 接口（files/skills/workflow 序列化）尚未实现。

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

- 多版本线并行维护：4.x/AI SDK v7 稳定，v4–v6 各有 npm tag
- 会话管理：创建、恢复、分叉、检查与删除
- 原生结构化输出：CLI 校验 schema 并请求模型重试，客户端剥离 format 关键字缓解静默回退
- 支持 Claude Agent SDK 的回调、query-controller、MCP 与图像输入

## 适用场景

- 在 Vercel AI SDK 应用中以统一接口调用 Claude 模型
- 需要结构化输出的生成任务（对象/数组/choice schema）
- 多租户或 CI/CD 环境下显式配置系统提示与设置来源
- 从旧版 provider 迁移并追踪破坏性变更

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L12: **ai-sdk-provider-claude-code** lets you use Claude via the Vercel AI SDK through the official `@anthropic-ai/claud
> L101: This release ports the provider to AI SDK v7 / `LanguageModelV4`, adds first-class Claude Agent SDK callback, quer

## 星数曲线

```mermaid
xychart-beta
    title "ben-vargas/ai-sdk-provider-claude-code 星数(近 6 点)"
    x-axis ["2026-11-17", "2026-11-22", "2026-11-26", "2026-12-07", "2026-12-10", "2026-12-16"]
    y-axis "stars" 372 --> 376
    line [373, 374, 373, 374, 375, 375]
```

2026-11-17 373 → 2026-12-16 375（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `34eed278f703` · [字段定义](../../DATASET.md)*
