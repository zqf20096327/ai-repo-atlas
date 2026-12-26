# Aotricx/Clodex

⭐ 25 · Go · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Aotricx/Clodex) · 个人维护

**在 Claude Code 中运行 GPT/Codex 模型的本地代理**

单个静态 Go 二进制，运行在 127.0.0.1:8484 的本地代理：把 Claude Code 的 Anthropic Messages 请求（含工具、流式、推理设置）翻译为 ChatGPT Codex 后端的 Responses 协议，用已有 ChatGPT 订阅 OAuth 凭据（~/.codex/auth.json）认证，无需 OpenAI API key。clodex claude 一键启动并配置 ANTHROPIC_BASE_URL 与自动压缩参数；仅支持这一对组合，不接入其他 provider。绑定本机回环地址，本地端口无鉴权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 Anthropic Messages API 请求翻译为 Codex Responses 协议，双向流式转换
- 复用 ChatGPT 订阅 OAuth 登录，无需 API key；兼容 Codex CLI 的 auth.json
- clodex claude 一键启动：自动设端口、模型 ID 与上下文压缩参数
- 提供 clodex serve 前台模式，供手动接入其他 Anthropic 兼容客户端

## 适用场景

- 在 Claude Code 工作流中直接使用 GPT/Codex 模型
- Claude 用量受限时切换到已付费的 ChatGPT 订阅继续工作
- 在 SSH/无浏览器服务器上通过设备码登录使用

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: It's a single static Go binary with no runtime dependencies, no OpenAI API keys, and no multi-provider router bolte
> L57: Claude Code --(Anthropic HTTP/SSE)--> Clodex --(Codex Responses HTTP/SSE)--> ChatGPT Codex backend
> L78: Clodex only does one pairing: ChatGPT Codex models inside Claude Code, using your ChatGPT subscription OAuth login.

## 星数曲线

```mermaid
xychart-beta
    title "Aotricx/Clodex 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-26"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-12-19 25 → 2026-12-26 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `7c1df1ce8275` · [字段定义](../../DATASET.md)*
