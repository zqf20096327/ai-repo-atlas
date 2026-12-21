# ikhsan3adi/gemini-web2api

⭐ 79 · Go · MIT · 推送 2026-12-14 · [GitHub](https://github.com/ikhsan3adi/gemini-web2api) · 个人维护

**将 Gemini 网页版转为 OpenAI/Anthropic 兼容 API 的 Go 代理**

Go 编写的代理服务，把 Google Gemini 网页接口转换为 OpenAI、Anthropic Messages 及 Google 原生三种 API 格式，供现有客户端直接接入。依赖浏览器 Cookie 做认证，支持 SSE 流式、图像上传（Scotty 协议）、函数调用、多轮会话保持与上下文压缩。单静态二进制、零运行时依赖，提供 TLS 指纹伪装以绕过数据中心 IP 被拒的场景。模型按账户名单在启动时自动注册，非订阅账户请求高层模型会回退到可用槽位。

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

- OpenAI/Anthropic/Google 原生三套 API 端点兼容，支持 Claude Code 与 Codex CLI 接入
- 图像 base64/URL 上传、函数调用、`@think=N` 思考深度调节
- 动态模型发现：启动时从账户名单自动注册新模型
- TLS 指纹伪装（chrome/edge/safari）绕过 WAF 拦截

## 适用场景

- 让 Claude Code / Codex CLI 等工具通过本地代理调用 Gemini 账号
- 在 Cherry Studio、ChatBox 等 OpenAI 客户端中接入 Gemini 网页版
- 自托管一个无运行时依赖的 Gemini API 网关

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: High-performance Go proxy converting Google Gemini's web interface into OpenAI-compatible and Anthropic Messages API
> L16: - **OpenAI Compatible**: Drop-in replacement for `/v1/chat/completions`, `/v1/models`, and `/v1/responses` (Codex C
> L17: - **Anthropic Compatible**: `/v1/messages` and `/v1/messages/count_tokens` with SSE streaming for Claude Code 🔥.

## 星数曲线

```mermaid
xychart-beta
    title "ikhsan3adi/gemini-web2api 星数(近 15 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 61 --> 80
    line [62, 64, 65, 67, 68, 67, 68, 70, 71, 72, 74, 73, 75, 76, 79]
```

2026-11-22 62 → 2026-12-21 79（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `5e7b74b3e12c` · [字段定义](../../DATASET.md)*
