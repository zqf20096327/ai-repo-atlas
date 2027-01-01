# cogwheel0/conduit

⭐ 2,714 · Dart · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/cogwheel0/conduit) · [官网](https://conduit.mobile) · 个人维护

**连接 Open WebUI/LibreChat/本地模型端点的原生移动与桌面 LLM 客户端**

用 Flutter 构建的 iOS/Android 原生客户端，另提供 macOS/Windows/Linux 桌面版，面向自托管 LLM 服务用户。支持六种连接方式：Open WebUI、LibreChat (beta)、直连 OpenAI 兼容端点/Ollama/OpenRouter、Apple 本地模型、Apple 私有云计算及 Hermes agent。核心机制包括 WebSocket 逐 token 流式输出、后台不断流、凭据存于 Keychain/Keystore、聊天数据优先留在本地设备；支持 LDAP/SSO/OAuth 及反向代理认证，随 Open WebUI 版本跟进。服务器未暴露的功能按权限隐藏。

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

- 六种连接方式：Open WebUI、LibreChat、直连、Apple 本地/PCC、Hermes agent
- WebSocket 逐 token 流式输出，应用后台切换不断流
- 凭据存于 Keychain/Keystore，聊天数据优先留在本地设备
- 14 种语言界面，支持 iOS 主屏幕小组件与 App Intents

## 适用场景

- 在手机上使用自托管的 Open WebUI 或 LibreChat 服务
- 直连本地 Ollama 或 LM Studio 端点聊天
- 通过 Tailscale 在外网访问家中的模型服务器
- 连接 Hermes agent 并审批敏感工具调用

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L10:  A native iOS and Android client for Open WebUI, LibreChat, your own model endpoints, and Hermes agents, with a des
> L103: |**Direct**|OpenAI-compatible, Ollama, OpenRouter|Talk straight to a provider or a model on your own machine. No O
> L84: screen. Conduit is a real Flutter app built to close that gap, and as of 4.0 it

## 星数曲线

```mermaid
xychart-beta
    title "cogwheel0/conduit 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2537 --> 2730
    line [2553, 2557, 2567, 2572, 2578, 2587, 2598, 2606, 2612, 2616, 2624, 2625, 2636, 2643, 2652, 2655, 2658, 2669, 2670, 2675, 2679, 2685, 2690, 2706, 2708, 2714]
```

2026-12-03 2,553 → 2027-01-01 2,714（+161）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `1f0c4bcf5ced` · [字段定义](../../DATASET.md)*
