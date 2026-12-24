# sui-ni2/personal-ai-os

⭐ 56 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/sui-ni2/personal-ai-os) · 个人维护 · 中文 README

**隐私优先、供应商中立的个人 AI 工作台（聊天/记忆/工具审计/MCP）**

本地优先的个人 AI 工作台：项目、上下文、经审核的记忆、工具与可审计执行归属于工作区而非单一模型供应商，可更换 AI 服务而项目状态留在用户手中。含 Next.js 前端（Chat/Memory/Repository/Projects/Settings）、FastAPI + SQLite 后端、SSE 执行协议、允许清单式 MCP 网关、移动 PWA 与 GPT Live 实时语音（WebRTC，密钥不落浏览器）。社区版本地运行；云账户与计费功能未上线。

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

- OpenAI/Anthropic 远程适配器与默认关闭的本地 Ollama 适配器共用一个流式接口
- 允许清单式 MCP 网关，支持 HTTP 与固定别名 stdio 连接器
- SSE 执行协议（tool_start/tool_result/audit），执行痕迹可审计且不暴露私密思维链
- 无 API key 也能安全启动的零成本 Docker Compose 路径

## 适用场景

- 在本地自托管一个不绑定单一供应商的个人 AI 聊天与项目工作区
- 为项目维护经审核的长期记忆与可审计的工具执行记录
- 通过 MCP 网关接入自定义工具服务器
- 在手机上以 PWA 形式安装访问自己的 AI 工作台

## 场景标签

`AI 助手` `Agent 记忆` `语音 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L8: **Personal AI OS is a local-first, provider-neutral workspace for long-running AI work.**
> L22: Follow 5-minute evaluation after installation/startup to create a Project, use **Projects → Control** for Task/Deci
> L69: - OpenAI, Anthropic, and optional local Ollama adapters behind one streaming interface, with timeout,

## 星数曲线

```mermaid
xychart-beta
    title "sui-ni2/personal-ai-os 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-05", "2026-12-16", "2026-12-24"]
    y-axis "stars" 55 --> 60
    line [58, 59, 56, 56]
```

2026-11-25 58 → 2026-12-24 56（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `3077fa5bf975` · [字段定义](../../DATASET.md)*
