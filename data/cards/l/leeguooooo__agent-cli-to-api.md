# leeguooooo/agent-cli-to-api

⭐ 86 · Python · 推送 2026-12-14 · [GitHub](https://github.com/leeguooooo/agent-cli-to-api) · 个人维护 · 中文 README

**将 agent CLI 暴露为 OpenAI 兼容 API 的本地网关**

一个用 Python/FastAPI 编写的 HTTP 网关，把 Codex、Cursor Agent、Claude Code、Gemini 四种 agent CLI 封装为 OpenAI 兼容的 /v1/chat/completions、/v1/messages 等端点，客户端按 model 前缀路由到不同后端；复用各 CLI 的本地 OAuth 登录态，无需单独 API key 即可调用，并支持流式输出、工具调用映射、图像生成代理、token 刷新序列化与 /healthz 健康检查。面向已有 OpenAI SDK 工具链、希望接入 agent CLI 生态的开发者。要求各后端 CLI 先行安装并完成本地登录，macOS 提供 launchd 服务与自动更新脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 4 种 agent CLI 统一为 OpenAI/Anthropic 兼容 HTTP API，按 model 前缀路由后端
- 复用 codex login 等 OAuth 登录态，无需 OPENAI_API_KEY，可代理订阅版图像生成并内联返回 PNG
- 支持流式输出、tools/tool_choice 映射、推理力度降级与模型回退机制
- 提供一键安装脚本、launchd 服务、每小时自动更新及失败回滚

## 适用场景

- 让只支持 OpenAI API 的现有 SDK/工具直接调用 Codex、Claude 等 agent CLI
- 把 ChatGPT Plus/Pro 订阅的图像生成能力以 HTTP API 形式暴露给自己的应用
- 在本地或反向代理后以单一网关管理多个 CLI 后端

## 场景标签

`模型网关` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L3: Expose popular **agent CLIs** as a small **OpenAI-compatible** HTTP API (`/v1/*`).
> L7: Think of it as **LiteLLM for agent CLIs**: you point existing OpenAI SDKs/tools at `base_url`, and choose a backend 
> L16: - Many tools/SDKs only speak the OpenAI API (`/v1/chat/completions`) - this lets you plug agent CLIs into that ecos

## 星数曲线

```mermaid
xychart-beta
    title "leeguooooo/agent-cli-to-api 星数(近 3 点)"
    x-axis ["2026-11-19", "2026-12-15", "2026-12-18"]
    y-axis "stars" 84 --> 87
    line [85, 86, 86]
```

2026-11-19 85 → 2026-12-18 86（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `4beac4f03a97` · [字段定义](../../DATASET.md)*
