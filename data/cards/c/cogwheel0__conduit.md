# cogwheel0/conduit

⭐ 2,655 · Dart · GPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/cogwheel0/conduit) · [官网](https://conduit.mobile) · 组织维护

**自托管 LLM 服务的 iOS/Android/桌面原生客户端**

用 Flutter 构建的移动端与桌面端聊天客户端，连接 Open WebUI、LibreChat 自托管服务器、OpenAI 兼容端点、Ollama、OpenRouter 与 Hermes agent 服务器。聊天记录优先存储在设备本地，不经维护者后端。支持 WebSocket 流式输出、多模态输入、语音输入与语音通话、桌面小组件、反向代理认证（Authelia/Authentik 等）、凭证存于 Keychain/Keystore。从 App Store 或 Google Play 安装，也可从源码构建；依赖所连接服务器暴露的功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 连接 Open WebUI/LibreChat/Ollama/OpenRouter/Apple 端模型/Hermes 六类接入方式
- 设备本地优先的聊天存储，凭证存于平台安全存储
- WebSocket 流式输出、原生渲染 Mermaid/LaTeX/代码块
- 覆盖 Open WebUI 全部认证路径与常见反向代理方案

## 适用场景

- 在手机上访问自托管的 Open WebUI/LibreChat 实例
- 直连本地 Ollama 或 OpenAI 兼容端点聊天
- 通过 Hermes 服务器运行和审批定时 agent 任务
- 经反向代理或 Tailscale 访问家中的服务器

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L10:  A native iOS and Android client for Open WebUI, LibreChat, your own model endpoints, and Hermes agents, with a des
> L101: |**Open WebUI**|Your self-hosted server|Full feature set: chats, folders, notes, channels, workspace, tools, web s
> L103: |**Direct**|OpenAI-compatible, Ollama, OpenRouter|Talk straight to a provider or a model on your own machine. No O

## 星数曲线

```mermaid
xychart-beta
    title "cogwheel0/conduit 星数(近 25 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 2472 --> 2671
    line [2488, 2492, 2505, 2514, 2525, 2529, 2533, 2541, 2546, 2553, 2557, 2567, 2572, 2578, 2587, 2598, 2606, 2612, 2616, 2624, 2625, 2636, 2643, 2652, 2655]
```

2026-11-22 2,488 → 2026-12-21 2,655（+167）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `fda5213dcdd4` · [字段定义](../../DATASET.md)*
