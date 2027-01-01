# techdev-haris/byok-ai-chat

⭐ 4 · Dart · MIT · 推送 2026-12-24 · [GitHub](https://github.com/techdev-haris/byok-ai-chat) · 个人维护

**自带密钥的多模态 AI 聊天应用，供 Android 与 Windows 使用**

基于 Flutter 与 Material 3 构建的 BYOK（自带密钥）AI 聊天客户端，用户填入自己的 API 密钥即可直接调用 OpenRouter、Google Gemini、Anthropic、OpenAI、Ollama 或自定义端点，支持 4 种原生协议格式。功能包括 SSE 流式输出、Markdown 渲染、图片附件（Vision）、语音转文字输入、按会话自定义系统提示词与参数，聊天记录与密钥均存于本地（SQLite 与系统安全存储），请求直连所选服务商。Windows 版内置仅绑定 127.0.0.1 的本地代理，可将配置的模型暴露给 VS Code、Codex、OpenCode 等 OpenAI 兼容工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个预设服务商与 4 种原生协议格式，支持自定义端点
- 多模态聊天：SSE 流式、图片附件、语音转文字
- API 密钥仅存于系统安全存储，无中间服务器与遥测
- Windows 内置 loopback 本地代理，跨协议翻译并暴露给桌面编码工具

## 适用场景

- 用自有 API 密钥在手机或 Windows 上多模型聊天
- 在聊天中发送图片或语音并选择不同模型切换
- 把已配置的模型接入 VS Code、Codex、OpenCode 等编码工具

## 场景标签

`聊天机器人` `多模态` · 领域:对话与助手

## 证据(README 行号)

> L17: **BYOK AI Chat** is a free, open-source, privacy-first AI chat application built with Flutter and Material 3. Conne
> L19: On Windows, BYOK AI Chat also includes a **loopback-only Local AI Proxy** (`127.0.0.1`) that exposes all your confi
> L25: - **Multimodal Chat** — Real-time SSE token streaming, Markdown rendering with syntax-highlighted code blocks, came

## 星数曲线

```mermaid
xychart-beta
    title "techdev-haris/byok-ai-chat 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-25 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `28b2a8747dd8` · [字段定义](../../DATASET.md)*
