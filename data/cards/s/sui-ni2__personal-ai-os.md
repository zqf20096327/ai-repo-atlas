# sui-ni2/personal-ai-os

⭐ 56 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/sui-ni2/personal-ai-os) · 个人维护 · 中文 README

**本地优先、供应商中立的个人 AI 工作台，含聊天/记忆/工具审计**

本地优先的个人 AI 工作层：项目、上下文、经审核的记忆、工具调用与可审计执行属于工作区而非模型供应商，可在 OpenAI、Anthropic、本地 Ollama 之间更换后端而不迁移项目状态。提供 Next.js 前端（Chat/Memory/Repository/Projects/Settings）、FastAPI+SQLite 后端、SSE 流式执行协议、MCP 网关与隔离项目插件，支持 Docker 与 Windows 源码部署及手机 PWA 安装。无 API key 也可安全启动并验证隐私边界。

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

- OpenAI/Anthropic/Ollama 三种适配器共用一套流式接口
- 带白名单的 MCP 网关与 JSON-RPC 参考服务器
- 无 API key 的零成本启动路径与密钥脱敏验证
- 可安装的手机 PWA 与 HTTPS 单用户访问门

## 适用场景

- 在本地托管一个可换模型供应商的个人 AI 工作区
- 为长期项目维护上下文、记忆与可审计的工具执行记录
- 在无付费 API key 的情况下评估隐私边界与持久化行为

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
    x-axis ["2026-11-22", "2026-12-05", "2026-12-16", "2026-12-21"]
    y-axis "stars" 55 --> 60
    line [58, 59, 56, 56]
```

2026-11-22 58 → 2026-12-21 56（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `646ba840e232` · [字段定义](../../DATASET.md)*
