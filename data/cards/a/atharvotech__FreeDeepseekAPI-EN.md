# atharvotech/FreeDeepseekAPI-EN

⭐ 136 · JavaScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/atharvotech/FreeDeepseekAPI-EN) · [官网](https://instagram.com/atharvotech) · 个人维护 · 中文 README

**本地 API 代理：将 DeepSeek 网页版转为 OpenAI/Anthropic 兼容接口**

基于 Node.js 的零 npm 依赖本地代理服务器，把登录后的 DeepSeek Web Chat 会话暴露为 OpenAI 兼容端点，并提供 Anthropic Messages 与 OpenAI Responses 风格的 shim。支持 SSE 流式、reasoning_content 分离输出、工具调用解析、多账户池与按 agent 的会话隔离，支持图片上传。部署方式覆盖源码运行、systemd 服务与 rootless Podman 容器，附带 doctor 诊断命令。需用户自有浏览器会话，不绕过登录/验证码；README 声明仅供教育与本地测试用途。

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

- OpenAI/Anthropic/Responses 三种 API 兼容端点，含流式 SSE 与工具调用解析
- 多账户池：粘性账户、自动故障转移与限流冷却
- 按 agent id 隔离 DeepSeek 会话并复用 parent_message_id 链
- 零 npm 依赖，仅要求 Node.js 18+（auth 需 22+）

## 适用场景

- 把 DeepSeek 网页账号接入 Open WebUI 等 OpenAI 兼容客户端
- 在 Claude Code 中通过 Anthropic shim 使用 DeepSeek 模型
- 在 VPS 上以 systemd 或 Podman 容器方式长期运行个人代理

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L14: FreeDeepseekAPI starts a local API server for **DeepSeek Web Chat** (chat.deepseek.com) and lets you connect DeepSe
> L36: - **OpenAI-compatible API:** `POST /v1/chat/completions`
> L44: - **Multi-account pool:** sticky accounts, automatic failover, and rate-limit cooldowns

## 星数曲线

```mermaid
xychart-beta
    title "atharvotech/FreeDeepseekAPI-EN 星数(近 19 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 105 --> 138
    line [107, 108, 111, 114, 116, 119, 120, 123, 124, 126, 127, 128, 130, 131, 133, 134, 135, 136, 136]
```

2026-12-04 107 → 2027-01-02 136（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `0a299956171c` · [字段定义](../../DATASET.md)*
