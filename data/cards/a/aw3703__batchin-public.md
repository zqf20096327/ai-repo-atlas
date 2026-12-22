# aw3703/batchin-public

⭐ 73 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/aw3703/batchin-public) · [官网](https://batchin.tech) · 个人维护

**面向 agent 开发者的开源模型 API 网关与可验证计费回执工具链**

BatchIn 是一个开源模型网关项目，提供单一 USD 计费的 API 接入点，兼容 OpenAI 与 Anthropic 协议，主打开源前沿模型的访问；同时附带 AltData 物理/控制评测样例（纯 Python、零依赖）、Ed25519 签名的 VaaS 计费回执及离线验证 SDK、面向 IDE agent 的 MCP server。monorepo 含 TS/Python SDK、Vercel AI SDK provider、CLI 等包。通过改设 BASE_URL 环境变量接入，无需重写 SDK。私有 7 家族 Harbor 评测套件不公开，公开样例样本量小（n=10）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 兼容 OpenAI 与 Anthropic 协议的 API 网关，改环境变量即可接入
- 每次计费执行生成 RFC 8032 Ed25519 签名回执，支持离线验证
- 零依赖纯 Python 的物理/控制评测 harness，含 pass@k、Wilson CI 等统计
- monorepo 提供 TS/Python SDK、MCP server、CLI 与 Vercel AI SDK provider

## 适用场景

- 为 Claude Code、Cursor 等 agent 工具切换到开源模型网关
- 对模型 API 调用做可验证的签名回执与计费核对
- 在物理/控制任务上运行 OOD 评测并输出置信区间

## 场景标签

`模型网关` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L11: ### Open-Source Model Gateway · AltData Physics/RLVR Sample · VaaS Ed25519 Receipts · MCP Server
> L55: Coding agents (**Claude Code**, **Cline**, **Roo Code**, **Cursor**, **OpenHands**) burn millions of tokens on long
> L103: |MCP Server|`packages/mcp-server`|Model Context Protocol server for IDE agents|

## 星数曲线

```mermaid
xychart-beta
    title "aw3703/batchin-public 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-16", "2026-12-20", "2026-12-22"]
    y-axis "stars" 72 --> 90
    line [89, 81, 73, 73]
```

2026-11-23 89 → 2026-12-22 73（-16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `5526ae811926` · [字段定义](../../DATASET.md)*
