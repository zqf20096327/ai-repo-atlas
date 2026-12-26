# aw3703/batchin-public

⭐ 73 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/aw3703/batchin-public) · [官网](https://batchin.tech) · 个人维护

**面向开源模型调用方的 OpenAI/Anthropic 兼容 API 网关**

提供单一网关端点 api.batchin.tech，以 OpenAI 与 Anthropic 兼容协议路由多个开源模型（Kimi、MiniMax、GLM、DeepSeek、Qwen 等），按 USD 计费，现有客户端无需改写 SDK 即可接入。附带 TypeScript/Python SDK、Vercel AI SDK provider、MCP server、CLI、Ed25519 签名用量回执及离线验证 SDK，并提供纯 Python、零依赖的本地模型一致性评测工具。主服务为托管 API；仓库内包以 Apache-2.0 许可发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 与 Anthropic 兼容端点，支持 Claude Code、Cursor 等客户端直接指向
- 对计费执行附带 RFC 8032 Ed25519 签名回执，可离线零网络验证
- 提供 MCP server 供 IDE/desktop agent 查询模型目录、状态与回执验证
- benchmarks/altdata-sample 提供零依赖物理/控制评测，含 OpenEnv/verifiers/Inspect AI 适配器

## 适用场景

- 用现有 OpenAI SDK 代码切换到开源模型而无需改写客户端
- 获取可审计的签名用量回执以核对模型与 token 计费
- 在 IDE agent 中通过 MCP 接入模型目录与回执验证
- 本地运行数值任务一致性评测，检测量化或模型替换导致的回归

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A single OpenAI- and Anthropic-compatible API gateway for coding agents and developers running open-source models 
> L14: Point any OpenAI- or Anthropic-compatible client (Claude Code, Cline, Roo Code, Cursor, OpenHands, or the standard 

## 星数曲线

```mermaid
xychart-beta
    title "aw3703/batchin-public 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-16", "2026-12-20", "2026-12-26"]
    y-axis "stars" 72 --> 90
    line [89, 81, 73, 73]
```

2026-11-27 89 → 2026-12-26 73（-16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `0cf89db4ed3d` · [字段定义](../../DATASET.md)*
