# aw3703/batchin-public

⭐ 81 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/aw3703/batchin-public) · [官网](https://batchin.tech) · 组织维护 · 中文 README

**面向 agent 开发者的可验证开源模型 API 网关**

BatchIn 是一个以开源前沿模型为主的 USD 计费 API 网关，同时兼容 OpenAI（/v1/chat/completions、/v1/responses）与 Anthropic（/v1/messages）双协议，供使用 Claude Code、Cursor 等 coding agent 的开发者通过改 BASE_URL 方式接入。每次计费执行生成 Ed25519 签名的 VaaS 回执，可经网页或 vaas-sdk 离线验证；另含 AltData 物理世界基准（v0.2-dev 预览）。monorepo 提供 TS/Python SDK、Vercel AI SDK provider、MCP server、CLI 与回执验证包，Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- OpenAI 与 Anthropic 双协议兼容，改环境变量即可接入，无需改 SDK
- 每次计费执行生成 Ed25519 签名的 VaaS 执行回执，可离线验证
- monorepo 提供 TS/Python SDK、Vercel AI SDK provider、MCP server 与 CLI
- AltData 物理世界基准套件用于检测静默量化与模型降级

## 适用场景

- 给 Claude Code/Cursor 等 agent 工具换一个统一计费的模型网关
- 需要为每次模型调用获取可验证签名的执行回执
- 通过一套 API 同时访问多家开源前沿模型

## 场景标签

`模型网关` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L22: Coding agents (**Claude Code**, **Cline**, **Roo Code**, **Cursor**, **OpenHands**) burn millions of tokens on long
> L26: - **Verifiable AI as a Service (VaaS)**: Every billable execution emits a cryptographically signed **RFC 8032 Ed255
> L75: |Vercel AI SDK Provider|`packages/ai-sdk`|Drop-in provider for Vercel AI SDK|

## 星数曲线

```mermaid
xychart-beta
    title "aw3703/batchin-public 星数(近 3 点)"
    x-axis ["2026-11-19", "2026-12-16", "2026-12-18"]
    y-axis "stars" 80 --> 90
    line [89, 81, 81]
```

2026-11-19 89 → 2026-12-18 81（-8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `8a1597a0262f` · [字段定义](../../DATASET.md)*
