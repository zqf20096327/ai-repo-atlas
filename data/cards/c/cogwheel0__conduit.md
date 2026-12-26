# cogwheel0/conduit

⭐ 2,679 · Dart · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/cogwheel0/conduit) · [官网](https://conduit.mobile) · 个人维护

**自托管 LLM 服务器的原生 iOS/Android/桌面客户端**

用 Flutter 构建的 Open WebUI 与 LibreChat 原生移动客户端，也可直连 OpenAI 兼容端点、Ollama、OpenRouter、Apple 本地模型与 Hermes agent 服务器。功能覆盖 WebSocket 流式对话、代码/LaTeX/Mermaid 渲染、语音输入与通话、桌面小组件、文件与多模态上传；针对反向代理认证（Authelia、oauth2-proxy 等）做了适配，凭据存于 Keychain/Keystore。需 iOS 16 或 Android 7.0+；服务器端未开放的功能不显示。聊天数据默认留在设备上，不经维护者后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六种连接方式：Open WebUI、LibreChat、Direct、Apple On-Device、Apple PCC、Hermes
- 覆盖 Open WebUI 全部认证路径，支持主流反向代理与会话捕获
- Token 级流式输出，支持多模态上传、语音输入与语音通话
- 14 种语言界面，凭据存于平台安全存储

## 适用场景

- 在手机上使用自托管的 Open WebUI 或 LibreChat
- 通过 Tailscale 从外网访问家中的模型服务器
- 直连本地 Ollama 或 LM Studio 模型而无需账户
- 用 Apple Intelligence 在符合条件的设备上离线对话

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L10:  A native iOS and Android client for Open WebUI, LibreChat, your own model endpoints, and Hermes agents, with a des
> L84: screen. Conduit is a real Flutter app built to close that gap, and as of 4.0 it
> L103: |**Direct**|OpenAI-compatible, Ollama, OpenRouter|Talk straight to a provider or a model on your own machine. No O

## 星数曲线

```mermaid
xychart-beta
    title "cogwheel0/conduit 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2510 --> 2694
    line [2525, 2529, 2533, 2541, 2546, 2553, 2557, 2567, 2572, 2578, 2587, 2598, 2606, 2612, 2616, 2624, 2625, 2636, 2643, 2652, 2655, 2658, 2669, 2670, 2675, 2679]
```

2026-11-27 2,525 → 2026-12-26 2,679（+154）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `ee396958da5e` · [字段定义](../../DATASET.md)*
