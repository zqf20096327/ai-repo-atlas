# cogwheel0/conduit

⭐ 2,675 · Dart · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/cogwheel0/conduit) · [官网](https://conduit.mobile) · 个人维护

**面向自托管 LLM 用户的原生 iOS/Android/桌面客户端**

Conduit 是基于 Flutter 的原生移动与桌面应用，连接 Open WebUI、LibreChat 服务器、OpenAI 兼容端点、Ollama、OpenRouter 与 Hermes agent 服务器。功能包括 WebSocket 逐 token 流式输出、多模态输入、语音输入与通话、笔记、代码高亮与 Mermaid/LaTeX 渲染、iOS/Android 桌面小组件。支持 Open WebUI 的多种认证方式（密码、LDAP、JWT、SSO）与反向代理场景；凭据存于 Keychain/Keystore，聊天数据默认留在设备本地。支持 14 种语言界面，可从应用商店安装或从源码构建。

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

- 连接 Open WebUI、LibreChat、OpenAI 兼容端点、Ollama、OpenRouter 与 Hermes agent 六类连接方式
- WebSocket 逐 token 流式输出，支持后台运行不中断
- Apple On-Device 与 Private Cloud Compute 离线/隐私云模型接入（iOS 26/27）
- 14 语言界面，聊天数据优先存于本地设备

## 适用场景

- 在手机上访问自托管的 Open WebUI 或 LibreChat 服务器
- 直接连接本地 Ollama 或 LM Studio 端点对话
- 在反向代理和 SSO 认证的企业部署环境下移动登录
- 通过 Hermes 服务器查看和调度定时 agent 任务

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L10:  A native iOS and Android client for Open WebUI, LibreChat, your own model endpoints, and Hermes agents, with a des
> L101: |**Open WebUI**|Your self-hosted server|Full feature set: chats, folders, notes, channels, workspace, tools, web s
> L103: |**Direct**|OpenAI-compatible, Ollama, OpenRouter|Talk straight to a provider or a model on your own machine. No O

## 星数曲线

```mermaid
xychart-beta
    title "cogwheel0/conduit 星数(近 26 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2498 --> 2691
    line [2514, 2525, 2529, 2533, 2541, 2546, 2553, 2557, 2567, 2572, 2578, 2587, 2598, 2606, 2612, 2616, 2624, 2625, 2636, 2643, 2652, 2655, 2658, 2669, 2670, 2675]
```

2026-11-26 2,514 → 2026-12-25 2,675（+161）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `67da1fa4ce10` · [字段定义](../../DATASET.md)*
