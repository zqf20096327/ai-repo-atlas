# GetBindu/Bindu

⭐ 9,894 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/GetBindu/Bindu) · [官网](https://docs.getbindu.com) · 组织维护

**为 AI agent 提供身份、通信与支付的接入层**

面向已构建 agent 的开发者：通过 bindufy() 一层包装，为 agent 提供加密身份（W3C DID/Ed25519 签名）、A2A JSON-RPC 通信协议、以及 x402 USDC 支付中间件。安全栈默认包含 mTLS、OAuth2（Ory Hydra）与 DID 签名三层校验。提供 Python/TypeScript/Kotlin 三种 SDK（共用 gRPC 核心），存储用 Postgres，调度用 Redis，支持 OpenTelemetry 可观测与 bindu deploy 云端部署。框架无关，handler 内部可任意选用 agent 框架。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一层 bindufy() 包装即上线：DID 身份、A2A 协议、x402 支付
- mTLS + OAuth2(Hydra) + DID 签名三层安全中间件默认启用
- Python/TypeScript/Kotlin SDK 共享同一 gRPC 核心与 DID
- x402 预配置 5 条 EVM 链 USDC 收款，支持任意 EVM 链扩展

## 适用场景

- 让自建 agent 以 A2A 协议与其他 agent 互相调用
- 给对外提供服务的 agent 加上按次 USDC 收费
- 多 agent 协作场景需要验证对方身份与消息签名
- 将本地 agent 通过隧道暴露到公网供外部调用

## 场景标签

 · 领域:AI agent 基础设施/协议层

## 证据(README 行号)

> L30:  The identity, communication, and payments layer for AI agents.
> L40: Bindu is all of that plumbing, behind one function call. You wrap your handler with `bindufy()`, and a few seconds 
> L42: There are SDKs for Python, TypeScript, and Kotlin, and they all share the same gRPC core. The language is a choice;

## 星数曲线

```mermaid
xychart-beta
    title "GetBindu/Bindu 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 9888 --> 9954
    line [9949, 9948, 9944, 9945, 9943, 9938, 9939, 9938, 9937, 9935, 9932, 9927, 9924, 9921, 9919, 9913, 9911, 9912, 9905, 9903, 9900, 9899, 9896, 9893, 9895, 9897, 9894]
```

2026-11-27 9,949 → 2026-12-26 9,894（-55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `43fdb8aeb1cc` · [字段定义](../../DATASET.md)*
