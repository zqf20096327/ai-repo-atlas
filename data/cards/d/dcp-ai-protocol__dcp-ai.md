# dcp-ai-protocol/dcp-ai

⭐ 23 · JavaScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/dcp-ai-protocol/dcp-ai) · [官网](https://dcp-ai.org) · 组织维护 · 中文 README

**为开放网络上的自主 AI agent 提供可移植问责协议与多语言 SDK**

DCP 定义面向 AI agent 的问责层：通过责任主体绑定、意图声明、策略决策、哈希链审计证据、护照身份与生命周期管理等构件，使任意验证方可核验 agent 的身份、声明与行为证据，无需中心化验证服务，采用 Ed25519 等密码学签名与 Merkle 证明，V2 引入混合后量子密码与 4 级安全分层。提供 TypeScript/Python/Go/Rust/WASM 五种 SDK、CLI、参考规格（DCP-01 至 DC-09）及 Express、FastAPI、LangChain、CrewAI、MCP 等框架集成；CLI 向导与浏览器 Playground 均为演示用途，其 PQ 密钥为模拟生成。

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

- 核心构件含责任主体绑定、Agent 护照、意图声明、策略结果与哈希链审计
- 5 种语言 SDK 全部支持 DCP v2.0 与混合后量子密码
- 4 级安全分层按意图与风险评分计算，验证方执行更严格模式
- 提供 Express/FastAPI/LangChain/CrewAI/OpenAI/MCP 等框架集成

## 适用场景

- 为多 agent 系统建立可核验的身份与审计链
- 金融交易、PII 访问等高敏场景按安全分层强制混合密码验证
- 在 LangChain/CrewAI 等框架中为 agent 调用附加签名审计回执

## 场景标签

 · 领域:AI agent 基础设施/协议

## 证据(README 行号)

> L24: The **Digital Citizenship Protocol (DCP)** defines a portable accountability layer for AI agents, allowing any veri
> L189: Create, sign, and verify Citizenship Bundles in your preferred language. All SDKs support DCP v2.0 and post-quantu
> L201: Drop-in DCP governance for popular AI and web frameworks.

## 星数曲线

```mermaid
xychart-beta
    title "dcp-ai-protocol/dcp-ai 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-26 23 → 2026-12-25 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `383bc062a734` · [字段定义](../../DATASET.md)*
