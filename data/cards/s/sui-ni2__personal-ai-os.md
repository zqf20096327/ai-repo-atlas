# sui-ni2/personal-ai-os

⭐ 56 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/sui-ni2/personal-ai-os) · 个人维护 · 中文 README

**隐私优先、可换模型供应商的本地个人 AI 工作台**

本地优先的 workspace：项目、上下文、经审核的记忆、工具与可审计执行都归属工作区而非单一模型供应商，用户可在不迁移项目状态的情况下更换 AI 服务。技术栈为 Next.js 前端 + FastAPI 后端 + SQLite 持久化，支持 SSE 流式协议、带白名单的 MCP 网关与 stdio/HTTP 连接器、可安装的手机 PWA。社区版本地运行；云端托管账号与计费尚未开放。无供应商配置时应用仍可安全启动并做密钥脱敏，聊天功能需自行配置供应商凭据。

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

- OpenAI/Anthropic/Grok/Ollama 统一流式适配器，含超时、取消、限流归一化
- 带 HTTP 出口白名单的 MCP 网关与固定 argv 的 stdio 连接器
- SSE 执行协议（tool_start/tool_result 等事件）与重启安全的会话历史
- 无 API key 的零成本 Docker 启动路径与密钥脱敏验证

## 适用场景

- 在本地自托管一个可审计工具执行的个人 AI 工作台
- 在多个模型供应商之间切换而不迁移项目状态
- 通过 Ollama 本地模型做不产生计费调用的离线测试

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L8: **Personal AI OS is a local-first, provider-neutral workspace for long-running AI work.**
> L69: - OpenAI, Anthropic, Grok (xAI), and optional local Ollama adapters behind one streaming interface, with timeout,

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `fef17791b005` · [字段定义](../../DATASET.md)*
