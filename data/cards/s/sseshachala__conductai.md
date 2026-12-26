# sseshachala/conductai

⭐ 32 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/sseshachala/conductai) · [官网](https://conductai.ai) · 个人维护

**AI Agent 运行时治理控制面：调用前拦截并审计每条模型/工具调用**

面向工程团队的 AI Agent 治理控制面：以一套策略对每次 LLM 调用、shell 工具与 MCP 调用在执行前判定 block/warn/audit/inject，fail-closed；每条决策写入 SHA-256 哈希链审计日志并支持一键验证。提供三个执行面——Guard 策略引擎、Router 通用 LLM 代理（任何 speaking 提供商 HTTP API 的 SDK 均可指向）、Lens 聊天界面；内置 15 个合规包（SOC 2、HIPAA、PCI DSS、EU AI Act 等）与 35 个预置 playbook。支持 curl 试用、pip 安装 CLI、docker compose 自托管与托管版。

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

- 策略在动作执行前判定 block/warn/audit/inject，fail-closed
- SHA-256 哈希链审计，工作区签名配置，篡改即拒绝
- Router 代理兼容任何提供商 HTTP API 协议的 SDK
- 15 个合规包（SOC 2/HIPAA/PCI DSS/EU AI Act/NIST AI RMF/ISO 42001）与 35 个 playbook

## 适用场景

- 为团队中所有 Claude Code/Cursor 会话统一套用治理策略
- 自托管审计日志以满足 SOC 2/HIPAA 等合规取证
- 上线前用 Discovery 模式只读观察团队的 AI 使用行为

## 场景标签

 · 领域:AI 基础设施/治理与合规

## 证据(README 行号)

> L50: A control plane for AI agents. One policy decides `block / warn / audit / inject` for every LLM call, every shell t
> L56: |**Guard**|Policy engine. Signed config, hash-chained audit, fail-closed.|
> L130: - **Router** — every LLM call by any SDK.

## 星数曲线

```mermaid
xychart-beta
    title "sseshachala/conductai 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-11-27 32 → 2026-12-26 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7daffccc3daf` · [字段定义](../../DATASET.md)*
