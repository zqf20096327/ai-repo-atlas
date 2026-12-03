# aw3703/batchin-public

⭐ 89 · Python · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/aw3703/batchin-public) · [官网](https://batchin.tech) · 个人维护 · 中文 README

**给 Agent 与企业负载提供高可用推理网关与可验证执行凭证**

BatchIn 是一个 AI 推理控制平面与多模型网关：通过对冲双派发（P90 TTFT 超阈值时并发竞速备用集群）、流式令牌指纹审计、零额外令牌的截断 JSON AST 自动修复，以及 Ed25519 签名并锚定 Base Sepolia L2 的执行凭证（VaaS）来处理上游 API 的延迟尖峰、供应商替换模型与输出截断问题。接入方式为 OpenAI 兼容 API、Vercel AI SDK、FastMCP（Cursor/Claude Desktop）与 cURL，提供 Docker Compose 本地部署与 make 发布检查命令。基准数据由其自述表格给出。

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

- 对冲双派发路由与 32 个模型的已验证路由矩阵
- 零额外令牌的流式 JSON AST 自动修复引擎
- Ed25519 签名、锚定 Base Sepolia L2 的执行凭证（VaaS）
- OpenAI SDK drop-in、FastMCP 工具与 ERC-8004/x402 微支付协议

## 适用场景

- 为自主 Agent 集群降低上游 API 的尾部延迟与 504 超时
- 审计并隔离伪造模型或降级的上游供应商
- 修复流式输出中被截断的 JSON 结构
- 为 Agent 执行记录生成链上可验证凭证

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: ### High-Availability AI Inference Control Plane, Hedged Multi-Model Gateway & Verifiable Agent Infrastructure.
> L30: **BatchIn** solves this through a unified, evidence-driven control plane:
> L34: - 📜 **Verifiable AI as a Service (VaaS)**: Cryptographic execution receipts signed via RFC 8032 Ed25519 and anchore

## 星数曲线

```mermaid
xychart-beta
    title "aw3703/batchin-public 星数(近 3 点)"
    x-axis ["2026-10-31", "2026-11-08", "2026-12-03"]
    y-axis "stars" 88 --> 92
    line [91, 89, 89]
```

2026-10-31 91 → 2026-12-03 89（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `438ed1c63676` · [字段定义](../../DATASET.md)*
