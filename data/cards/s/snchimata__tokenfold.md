# snchimata/tokenfold

⭐ 866 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/snchimata/tokenfold) · 个人维护

**本地可逆压缩 LLM 日志与 JSON 的 CLI/代理，减少上下文 token**

Tokenfold 在本地对工具结果中的重复日志字段与结构化 JSON 做可逆压缩，默认不调用额外 LLM，解码可恢复原始字节。它以 CLI、本地代理与 Python/Node.js/Rust SDK 形式提供：代理拦截 Claude Code、Codex 等客户端的请求并压缩符合条件的工具结果，也可通过 MCP 向 agent 暴露压缩工具，或经 OpenAI 兼容 drop-in 代理接入。提供 Select v3 可选模型按查询对段落排序选择。限制： savings 因数据而异，本地节省不等于账单节省。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地可逆压缩，默认零额外 LLM 调用、无第三方调用
- CLI/本地代理/Python/Node.js/Rust SDK 多种接入形式
- MCP 工具注册与 Claude Code、Codex、Gemini CLI、Cursor 等客户端路由
- Select v3 可选 CPU/GPU 模型按查询选择段落

## 适用场景

- 为 agent 会话压缩重复工具结果以降低 token 消耗
- 通过 OpenAI 兼容代理为自有应用接入压缩
- 用 dashboard 和 gain 报告度量本地 token 节省

## 场景标签

 · 领域:LLM 基础设施/上下文管理

## 证据(README 行号)

> L10: **Use fewer tokens for logs and JSON in Claude Code and Codex.** Tokenfold
> L124: Claude Code or Codex sends a request through the local Tokenfold proxy to your configured provider.
> L221: **Use MCP when you want the agent to choose.** Registering `tokenfold mcp serve`

## 星数曲线

```mermaid
xychart-beta
    title "snchimata/tokenfold 星数(近 24 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 398 --> 908
    line [440, 472, 492, 514, 479, 495, 573, 631, 636, 662, 694, 708, 724, 735, 740, 744, 753, 779, 789, 810, 826, 837, 855, 866]
```

2026-11-25 440 → 2026-12-24 866（+426）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9cd157d69e63` · [字段定义](../../DATASET.md)*
