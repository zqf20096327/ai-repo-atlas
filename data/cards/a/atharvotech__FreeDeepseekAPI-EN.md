# atharvotech/FreeDeepseekAPI-EN

⭐ 134 · JavaScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/atharvotech/FreeDeepseekAPI-EN) · [官网](https://instagram.com/atharvotech) · 个人维护 · 中文 README

**本地 OpenAI 兼容代理：把 DeepSeek 网页版接入各类 LLM 工具**

Node.js 编写的本地 API 代理，将已登录的 DeepSeek 网页聊天（chat.deepseek.com）封装为 OpenAI 兼容接口（/v1/chat/completions），并提供 Anthropic Messages 与 OpenAI Responses 两个兼容 shim，供 Open WebUI、LiteLLM、Claude Code 及 OpenAI SDK 类客户端调用。支持 SSE 流式、reasoning_content 分离输出、工具调用解析、按 agent 隔离会话、多账号池故障切换与图片上传。零 npm 依赖，需 Node 18+（认证流程需 22+）与 Chrome/Chromium 浏览器会话。README 自述为实验性项目，DeepSeek 内部 Web API 变更可能导致失效。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI/Anthropic/Responses 三种 API 兼容端点，支持流式 SSE
- 按 agent/user 隔离 DeepSeek 会话并复用聊天链以减少重复发送
- 多账号池：sticky 账号、自动故障切换与限流冷却
- 支持 systemd 服务与 rootless Podman 容器部署，内置 doctor 诊断命令

## 适用场景

- 把 DeepSeek 网页账号接入 Open WebUI 等本地前端
- 在 Claude Code / Anthropic SDK 工具链中使用 DeepSeek 模型
- 在 VPS 上以 systemd 或容器方式运行个人 API 端点

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L14: FreeDeepseekAPI starts a local API server for **DeepSeek Web Chat** (chat.deepseek.com) and lets you connect DeepSe
> L36: - **OpenAI-compatible API:** `POST /v1/chat/completions`

## 星数曲线

```mermaid
xychart-beta
    title "atharvotech/FreeDeepseekAPI-EN 星数(近 17 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 103 --> 136
    line [105, 107, 108, 111, 114, 116, 119, 120, 123, 124, 126, 127, 128, 130, 131, 133, 134]
```

2026-12-01 105 → 2026-12-30 134（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `78593f02ed1a` · [字段定义](../../DATASET.md)*
