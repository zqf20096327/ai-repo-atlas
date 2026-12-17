# tenuo-ai/tenuo

⭐ 115 · Rust · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/tenuo-ai/tenuo) · [官网](https://tenuo.ai) · 组织维护

**AI agent 任务级授权库：用签名 warrant 限制工具调用权限**

面向 AI agent 的任务级授权系统：以签名 warrant（凭证）形式限定 agent 可调用的工具及参数值，授权在多级委托中只能收窄，验证在服务本地离线完成，无需中心服务器。提供 Python、TypeScript、Rust SDK，可在 agent 运行时内部、MCP 服务器、API 边界、持久工作流等 enforcement 点集成，并输出审计日志与签名撤销列表。核心 Apache-2.0 开源，另提供可选的托管控制面 Tenuo Cloud。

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

- 签名 warrant 同时限定工具与参数值，持有密钥方可使用
- 委托只能收窄权限，整条链可从受信根验证
- 离线本地验证，无中心服务器调用，检查延迟低于 50μs
- 覆盖 OpenAI/LangChain/LangGraph/CrewAI/AutoGen/MCP/A2A 等集成点

## 适用场景

- 限制客服 agent 只能执行规定额度内的退款操作
- 跨框架、跨组织的多级 agent 委托中保持权限收窄
- MCP 服务器或 API 网关处对 agent 工具调用做强制校验
- 为被劫持 agent 场景设置工具边界的硬性限制

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3:  Task-scoped authorization for AI agents.
> L14: **Let agents act on real systems with only the authority each task needs.** Every tool call is checked before it ru
> L116: Tenuo uses the same warrant format and attenuation rules everywhere. Pick the enforcement point that fits. Authori

## 星数曲线

```mermaid
xychart-beta
    title "tenuo-ai/tenuo 星数(近 8 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-11-26", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-17"]
    y-axis "stars" 107 --> 116
    line [108, 109, 110, 111, 113, 114, 115, 115]
```

2026-11-18 108 → 2026-12-17 115（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `8e9a59fd995f` · [字段定义](../../DATASET.md)*
