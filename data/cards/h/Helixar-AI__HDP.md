# Helixar-AI/HDP

⭐ 19 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/Helixar-AI/HDP) · [官网](https://helixar.ai/about/labs/hdp/) · 组织维护

**为 agentic AI 系统提供人类委托的密码学审计链协议**

HDP 是一个开放协议与 SDK 集合：当人把任务委托给 AI agent、agent 再逐级转委时，对委托上下文与 agent 活动进行签名、编码与离线验证，形成防篡改的托管链记录。核心 SDK 提供 issue/extend/verify 令牌能力，并为 MCP、CrewAI、Grok/xAI、AutoGen、LangChain、LlamaIndex、Microsoft agent-framework 提供中间件包；另含面向机器人执行的 HDP-P 守护模块。协议已提交 IETF Internet-Draft。README 明确边界：它不是授权或访问凭证协议，验证仅证明记录完整，授权决策需由各服务自身的访问控制系统做出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Ed25519 签名的委托链令牌，离线验证、无网络调用
- 为 MCP/CrewAI/Grok/AutoGen/LangChain/LlamaIndex/agent-framework 提供中间件包
- 物理 AI 模块：执行前校验 EDT 签名并拦截超限动作
- 协议规范以 IETF Internet-Draft 形式发布

## 适用场景

- 为多级 agent 委托链保留可审计的签名记录
- 给 MCP 服务器附加委托来源审计中间件
- 机器人动作执行前校验委托与安全边界

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L36: HDP (Human Delegation Provenance) is an open protocol that captures, structures, cryptographically signs, and verif
> L40: **Who it is for:** developers building AI agents with Grok/xAI, CrewAI, MCP servers, or any OpenAI-compatible API w
> L54: |`@helixar_ai/hdp`|npm|TypeScript|Any|Core SDK: issue, extend, verify HDP tokens|

## 星数曲线

```mermaid
xychart-beta
    title "Helixar-AI/HDP 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-21", "2026-12-26"]
    y-axis "stars" 17 --> 20
    line [19, 18, 19, 19]
```

2026-11-27 19 → 2026-12-26 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `12b73057d77d` · [字段定义](../../DATASET.md)*
