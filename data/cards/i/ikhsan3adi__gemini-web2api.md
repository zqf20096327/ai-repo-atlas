# ikhsan3adi/gemini-web2api

⭐ 91 · Go · MIT · 推送 2026-12-23 · [GitHub](https://github.com/ikhsan3adi/gemini-web2api) · 个人维护

**将 Gemini 网页版转为 OpenAI/Anthropic 兼容 API 的 Go 代理**

用 Go 编写的代理服务，把 Google Gemini 网页接口封装为 OpenAI 兼容（/v1/chat/completions、/v1/models、/v1/responses）与 Anthropic Messages API（/v1/messages）端点，另支持 Google 原生 /v1beta 端点。通过浏览器 Cookie 认证，零成本调用；提供工具调用、图像上传、会话状态延续、TLS 指纹伪装绕过 WAF、动态模型发现注册等机制。以单一静态二进制发布，也可 Docker 或源码构建运行，后台模式自带 pid/日志管理。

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

- 提供 OpenAI、Anthropic Messages 与 Google 原生三套兼容 API 端点
- 支持工具调用、多模态图像上传与 @think=N 思考深度调节
- TLS 指纹伪装（tls-client）绕过 Cloudflare/WAF
- 动态模型发现：启动时从账户 roster 自动注册新模型

## 适用场景

- 让 Claude Code、Codex CLI、Cherry Studio 等客户端接入 Gemini 网页账号
- 为多轮 Agent 工作流提供带上下文延续的会话支持
- 在无官方 API Key 的环境下以 Cookie 方式调用 Gemini

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: High-performance Go proxy converting Google Gemini's web interface into OpenAI-compatible and Anthropic Messages API
> L16: - **OpenAI Compatible**: Drop-in replacement for `/v1/chat/completions`, `/v1/models`, and `/v1/responses` (Codex C
> L17: - **Anthropic Compatible**: `/v1/messages` and `/v1/messages/count_tokens` with SSE streaming for Claude Code 🔥.

## 星数曲线

```mermaid
xychart-beta
    title "ikhsan3adi/gemini-web2api 星数(近 17 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 62 --> 91
    line [64, 65, 67, 68, 67, 68, 70, 71, 72, 74, 73, 75, 76, 79, 82, 86, 89]
```

2026-11-25 64 → 2026-12-24 89（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `60cd167d02d3` · [字段定义](../../DATASET.md)*
