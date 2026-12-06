# sui-ni2/personal-ai-os

⭐ 59 · Python · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/sui-ni2/personal-ai-os) · 个人维护 · 中文 README

**本地优先、供应商中立的个人 AI 工作台，含聊天/记忆/MCP**

本地优先的个人 AI 工作区：项目、上下文、经审核的记忆、工具与可审计执行归属工作区而非单一模型供应商，可在不迁移项目状态的情况下更换 AI 服务。技术栈为 Next.js 前端加 FastAPI/SQLite 后端，提供 SSE 流式执行协议、带白名单的 MCP 网关、隔离的项目插件（含 P5 每日复核流程）与可安装的手机 PWA。社区版本地运行，云端账户/计费/托管路由尚未上线；无 API key 也可通过 Docker 无密钥路径验证启动与隐私边界。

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

- OpenAI、Anthropic 与可选本地 Ollama 三种适配器统一到一个流式接口，含超时/取消/重试/限流处理
- 带允许列表的 MCP 网关，支持 HTTP 与固定命令别名 stdio 连接器
- 重启安全的对话历史与执行痕迹，项目过滤持久化
- GPT Live 走服务器中继的 WebRTC，密钥不下发浏览器

## 适用场景

- 在本地自托管一个跨供应商的个人 AI 聊天与项目工作区
- 为长周期 AI 任务保留项目上下文与经审核的记忆
- 通过 MCP 网关接入自定义工具并保留可审计执行痕迹

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L8: **Personal AI OS is a local-first, provider-neutral workspace for long-running AI work.**
> L14: It is not an account switcher and it is not a thin chat client. The goal is a durable personal AI
> L69: - OpenAI, Anthropic, and optional local Ollama adapters behind one streaming interface, with timeout,

## 星数曲线

```mermaid
xychart-beta
    title "sui-ni2/personal-ai-os 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-12-05", "2026-12-06"]
    y-axis "stars" 57 --> 60
    line [58, 59, 58, 59, 59]
```

2026-11-06 58 → 2026-12-06 59（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `5d71ca0eee21` · [字段定义](../../DATASET.md)*
