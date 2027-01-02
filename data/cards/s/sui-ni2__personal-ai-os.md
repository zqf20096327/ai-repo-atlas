# sui-ni2/personal-ai-os

⭐ 56 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/sui-ni2/personal-ai-os) · 个人维护 · 中文 README

**隐私优先、供应商中立的个人 AI 工作台：聊天、记忆、MCP 与可审计工具**

本地优先的个人 AI 工作空间，将项目、上下文、经审阅的记忆、工具与执行记录保存在工作区内而非绑定单一模型服务商。社区版本地运行，提供 Chat/Memory/Repository/Projects/Settings 视图、FastAPI + SQLite 持久化、SSE 执行协议、带白名单的 MCP 网关、隔离的项目插件，以及单用户访问口令门与密钥脱敏机制。支持 Docker Compose 或 Windows 脚本/手动源码方式运行；真实聊天需配置服务商凭证，无密钥也可启动并完成项目循环。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- OpenAI/Anthropic/Grok 远程适配器与可选本地 Ollama 共用一套流式接口
- 带白名单的 MCP 网关及 stdio/HTTP 连接器
- SSE 执行协议：tool_start/tool_result/error/done 事件可审计
- 无密钥亦可安全启动，密钥值不暴露且支持脱敏

## 适用场景

- 本地自托管一个可更换模型服务商的个人 AI 工作区
- 在保留项目状态与记忆的前提下切换 OpenAI/Anthropic/Grok 或本地 Ollama
- 通过 MCP 网关给对话接入受白名单管控的工具

## 场景标签

`AI 助手` `模型网关` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L8: **Personal AI OS is a local-first, provider-neutral workspace for long-running AI work.**
> L69: - OpenAI, Anthropic, Grok (xAI), and optional local Ollama adapters behind one streaming interface, with timeout,
> L73: - Allowlisted MCP gateway with a stateless JSON-RPC `system.echo` reference server plus

## 星数曲线

```mermaid
xychart-beta
    title "sui-ni2/personal-ai-os 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-16", "2027-01-02"]
    y-axis "stars" 55 --> 60
    line [58, 59, 56, 56]
```

2026-12-03 58 → 2027-01-02 56（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `d418f6f06cd3` · [字段定义](../../DATASET.md)*
