# leeguooooo/agent-cli-to-api

⭐ 87 · Python · 推送 2026-12-23 · [GitHub](https://github.com/leeguooooo/agent-cli-to-api) · 个人维护 · 中文 README

**本地网关：把 Codex/Cursor/Claude/Gemini 等 CLI 暴露为 OpenAI 兼容 API**

基于 Python/FastAPI 的本地网关，将已登录的 agent CLI（OpenAI Codex、Cursor Agent、Claude Code、Gemini）转换为 OpenAI 兼容的 /v1/chat/completions、/v1/messages 等端点，供仅支持 OpenAI API 的 SDK 直接调用。支持按 model 前缀（cursor:/claude:/gemini:）多后端路由、流式输出、tool_calls 映射、reasoning effort 映射、token 自动刷新与回退机制；可将 ChatGPT 订阅的图像生成以 HTTP API 暴露且无需 OPENAI_API_KEY。提供一键安装脚本、launchd 服务与自动更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将四个 agent CLI 转为 OpenAI 兼容 /v1 API，含 Anthropic Messages 兼容端点
- 按 model 前缀的多后端路由与 codex-fast/cursor-fast 等预设
- 复用 codex login OAuth 暴露订阅内图像生成，无需 OPENAI_API_KEY
- token 刷新序列化、模型回退与自动更新（失败回滚）机制

## 适用场景

- 让只支持 OpenAI API 的 SDK 直接调用已订阅的 agent CLI
- 一个网关统一接入 Codex/Cursor/Claude/Gemini 多后端
- 把 ChatGPT Plus 订阅的图像生成作为 HTTP API 给程序调用
- Claude CLI 自定义端点（如小米 MiMo、腾讯混元）直接转成网关后端

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L18: - Many tools/SDKs only speak the OpenAI API (`/v1/chat/completions`) - this lets you plug agent CLIs into that ecos
> L7: An SDK request passes through the local gateway to a selected backend
> L251: - `POST /v1/chat/completions` (supports `stream`)

## 星数曲线

```mermaid
xychart-beta
    title "leeguooooo/agent-cli-to-api 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-15", "2026-12-31", "2027-01-02"]
    y-axis "stars" 84 --> 88
    line [85, 86, 87, 87]
```

2026-12-03 85 → 2027-01-02 87（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `d4da5c24763e` · [字段定义](../../DATASET.md)*
