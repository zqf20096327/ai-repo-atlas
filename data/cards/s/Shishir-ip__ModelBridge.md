# Shishir-ip/ModelBridge

⭐ 4 · Kotlin · MIT · 推送 2026-12-09 · [GitHub](https://github.com/Shishir-ip/ModelBridge) · 个人维护

**把 Android 手机变成本地 AI API 网关：多密钥池自动限流切换**

运行在 Android 手机上的本地 API 网关应用：集中保管 15 家提供商的 API 密钥，在局域网内暴露一个 OpenAI 兼容的 Base URL 与本地密钥，供电脑上的 IDE 客户端接入；请求遇到 429/5xx 时自动冷却当前密钥并切换到下一个（可跨提供商）。内置 AI 聊天与 Agent 模式、图像生成、语音输入，并支持通过 MediaPipe/LiteRT 在手机本地运行小型开源 LLM。安装方式为下载 APK，手机与电脑需在同一 Wi-Fi。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一本地端点统一多提供商密钥，429/5xx 自动冷却并跨提供商切换
- 支持 OpenAI/Anthropic/Gemini 三种客户端协议，含 SSE 流式与工具调用翻译
- 内置聊天与 Agent 模式，支持网络搜索接地、图像生成、语音输入
- 端侧模型：MediaPipe/LiteRT 在手机本地运行 SmolLM/Qwen/DeepSeek/Gemma

## 适用场景

- IDE 里的免费/限流 API key 频繁断流时自动切换密钥
- 给 Cursor、Cline、Continue、Claude Code 等客户端提供统一 Base URL
- 无网络环境下用手机本地模型继续聊天
- 在手机上集中管理并加密备份多个提供商的 API 密钥

## 场景标签

`图像生成` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L23: ModelBridge keeps **all your keys from all your providers** on your phone and serves them through **one local endpo
> L54: - **15 provider presets + custom** — Gemini, Groq, OpenRouter, OpenAI, Anthropic, Mistral, DeepSeek, Together, Cere
> L58: - **Speaks 3 client protocols** — OpenAI, Anthropic and Gemini request/response formats, with streaming (SSE) and t

## 星数曲线

```mermaid
xychart-beta
    title "Shishir-ip/ModelBridge 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-30 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `82a181b02b84` · [字段定义](../../DATASET.md)*
