# sethbang/venice-py

⭐ 16 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/sethbang/venice-py) · [官网](https://venice-docs.sbang.dev/) · 个人维护

**为开发者提供的 Venice.ai API 非官方异步 Python SDK**

面向 Python 3.11+ 的社区维护 SDK，封装 Venice.ai API：聊天补全、流式输出、函数调用、图像生成、语音合成、视频生成、嵌入及 Venice 专属能力（角色个性、网页搜索、决策模型、网页抓取）。支持 TEE 端到端加密通信、x402 加密货币钱包充值（Ethereum/Solana），带 CLI 交互式聊天与 4 个可安装的 Claude Code skills，使用 Pydantic 类型化响应与限流机制。非官方，与 Venice AI 无隶属关系。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- async-first 客户端及同步版本，支持 chat/图像/视频/音乐/音频/嵌入多端点
- TEE 可信执行环境 E2EE：enclave 证明 + secp256k1 ECDH 端到端加密，fail-closed 校验
- x402 钱包计费：SIWE/EIP-4361 认证，支持 Ethereum 与 Solana 充值
- 内置 4 个 Claude Code skills 与 CLI 交互式聊天

## 适用场景

- 在 Python 应用中调用 Venice.ai 生成文本、图像、视频或语音
- 需要端到端加密的隐私敏感对话场景
- 用加密货币钱包为 Venice.ai 账户充值并查询余额
- 在 Claude Code 中获得 Venice SDK 用法指导

## 场景标签

`图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L3: venice-py — unofficial, community-maintained Python SDK for Venice.ai
> L13: **Production-ready Python SDK for Venice.ai with enterprise-grade rate limiting, intelligent scheduling, and compre
> L17: > **This is an unofficial, community-maintained SDK for Venice.ai.**

## 星数曲线

```mermaid
xychart-beta
    title "sethbang/venice-py 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-17", "2026-12-27"]
    y-axis "stars" 15 --> 18
    line [16, 17, 16, 16]
```

2026-11-28 16 → 2026-12-27 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c273cf09f9b3` · [字段定义](../../DATASET.md)*
