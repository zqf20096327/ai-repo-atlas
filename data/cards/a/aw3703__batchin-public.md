# aw3703/batchin-public

⭐ 89 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/aw3703/batchin-public) · [官网](https://batchin.tech) · 个人维护 · 中文 README

**面向 AI Agent 的推理网关与可验证控制面，降低尾延迟与故障**

BatchIn 定位为 AI 推理控制面/网关：通过双路对冲分发在 P90 TTFT 超阈值时并发竞速主路由与备用集群，提供流式输出指纹审计的防伪造检查器、零额外 token 的截断 JSON AST 自动修复，以及基于 Ed25519 签名并锚定 Base Sepolia L2 的执行回执（VaaS）。支持 HTTP 402 微支付与 ERC-8004 结算。兼容 OpenAI SDK/Vercel AI SDK 调用，提供 FastMCP 工具接入 Cursor 与 Claude Desktop，Docker Compose 本地部署，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Hedged Dual-Dispatch 双路竞速路由与 504 超时治理
- 零额外 token 的流式 JSON AST 自动修复
- Ed25519 签名回执锚定 Base Sepolia L2 的可验证审计（VaaS）
- OpenAI SDK 兼容 drop-in 与 FastMCP 工具接入

## 适用场景

- 给自主 Agent 集群提供低尾延迟的多模型路由
- 对上游供应商输出做防伪造/降级审计
- 需要可验证执行回执的企业 AI 审计场景

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: ### High-Availability AI Inference Control Plane, Hedged Multi-Model Gateway & Verifiable Agent Infrastructure.
> L30: **BatchIn** solves this through a unified, evidence-driven control plane:

## 星数曲线

```mermaid
xychart-beta
    title "aw3703/batchin-public 星数(近 3 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-12-07"]
    y-axis "stars" 88 --> 92
    line [91, 89, 89]
```

2026-11-07 91 → 2026-12-07 89（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `63d3fd12c66b` · [字段定义](../../DATASET.md)*
