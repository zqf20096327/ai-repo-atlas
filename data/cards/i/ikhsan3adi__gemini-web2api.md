# ikhsan3adi/gemini-web2api

⭐ 91 · Go · MIT · 推送 2026-12-23 · [GitHub](https://github.com/ikhsan3adi/gemini-web2api) · 个人维护 · 中文 README

**把 Gemini 网页版转成 OpenAI/Anthropic 兼容 API 的 Go 代理**

以 Go 编写的代理服务，将 Google Gemini 网页接口封装为 OpenAI、Anthropic Messages 及 Google 原生三套 API 端点，支持 SSE 流式、工具调用、图像上传、多账号池（故障转移/冷却）与内置管理 Web UI。认证基于浏览器导入的 Cookie，支持 TLS 指纹模拟以绕过 WAF。提供单个静态二进制、Go 安装、源码构建与 Docker 四种运行方式，带后台守护与状态管理命令。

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
- 多账号池管理：独立代理、自动故障转移与冷却，内置 /admin 管理界面
- 工具调用与图像输入（Scotty Resumable Upload 协议、内置图片压缩）
- 单静态二进制、零运行时依赖，支持后台守护运行

## 适用场景

- 让支持 OpenAI API 的客户端（Cherry Studio/ChatBox）接入 Gemini 网页账号
- 配置 Claude Code 使用 Anthropic Messages 端点
- 以 Codex CLI/Gemini CLI 通过本地代理调用模型
- 集中管理多个 Gemini 账号并自动轮换

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: High-performance Go proxy converting Google Gemini's web interface into OpenAI-compatible and Anthropic Messages API
> L14: - **OpenAI Compatible**: Drop-in replacement for `/v1/chat/completions`, `/v1/models`, and `/v1/responses` (Codex C
> L15: - **Anthropic Compatible**: `/v1/messages` and `/v1/messages/count_tokens` with SSE streaming for Claude Code 🔥.
> L17: - **Multi-Account Pool & Easy Management**: Manage multiple Gemini accounts with per-account proxies, automatic fai

## 星数曲线

```mermaid
xychart-beta
    title "ikhsan3adi/gemini-web2api 星数(近 17 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 65 --> 93
    line [67, 68, 67, 68, 70, 71, 72, 74, 73, 75, 76, 79, 82, 86, 89, 91, 91]
```

2026-11-27 67 → 2026-12-26 91（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `adc511dffa8c` · [字段定义](../../DATASET.md)*
