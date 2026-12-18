# sui-ni2/personal-ai-os

⭐ 56 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/sui-ni2/personal-ai-os) · 个人维护 · 中文 README

**本地优先的隐私个人 AI 工作台：聊天、记忆、可审计工具与 MCP**

一个本地优先、提供商中立的个人 AI 工作空间，将项目、上下文、复核后的记忆、工具与可审计执行都归属于工作区而非单一模型服务商，用户可更换 AI 服务而项目状态保持自控。提供 Next.js 应用外壳（Chat/Memory/Repository/Projects/Settings）、FastAPI + SQLite 持久化、SSE 执行协议、允许清单式 MCP 网关与隔离的项目插件。当前为 v0.4.0 社区版，本地运行；云账户与计费功能未上线。无 API key 也可启动做无键评估，真实聊天需配置提供商。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- OpenAI、Anthropic 与可选本地 Ollama 适配器共用一个流式接口，含超时、取消与限流归一化
- 允许清单式 MCP 网关，支持 HTTP 与固定命令别名的 stdio 连接器
- 重启安全的会话历史与执行轨迹恢复，项目级过滤
- 可安装的手机 PWA 外壳，GPT Live 经服务端 WebRTC 中转，密钥不进浏览器

## 适用场景

- 本地自托管一个数据留存在自己机器上的 AI 工作台
- 在不绑定单一模型服务商的情况下维护长期项目上下文与记忆
- 通过 MCP 网关接入自定义工具并保留可审计执行轨迹
- 无 API key 时先做零成本启动与隐私边界验证

## 场景标签

`AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L8: **Personal AI OS is a local-first, provider-neutral workspace for long-running AI work.**
> L63: - Next.js App Shell with Chat, Memory, Repository, Projects, and Settings views.
> L69: - OpenAI, Anthropic, and optional local Ollama adapters behind one streaming interface, with timeout,

## 星数曲线

```mermaid
xychart-beta
    title "sui-ni2/personal-ai-os 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-12-05", "2026-12-16", "2026-12-18"]
    y-axis "stars" 55 --> 60
    line [58, 59, 56, 56]
```

2026-11-19 58 → 2026-12-18 56（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `374666ebb894` · [字段定义](../../DATASET.md)*
