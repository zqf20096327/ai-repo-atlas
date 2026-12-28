# cogwheel0/conduit

⭐ 2,690 · Dart · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/cogwheel0/conduit) · [官网](https://conduit.mobile) · 个人维护

**面向自托管 LLM 用户的原生移动/桌面聊天客户端**

用 Flutter 编写的 Open WebUI、LibreChat 及自有模型端点的原生 iOS/Android 客户端，另有 macOS/Windows/Linux 桌面版。连接方式覆盖 Open WebUI 全功能集、LibreChat（beta）、OpenAI 兼容端点/Ollama/OpenRouter 直连、Apple 本地与云端模型、Hermes agent 服务器。聊天记录优先存于本地设备，不经维护者后端。需要 iOS 16/Android 7.0 以上；从 App Store/Google Play 安装，也可从源码构建。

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
- 支持反向代理认证（oauth2-proxy/Authelia/Authentik 等）与 LDAP/SSO/JWT
- 原生渲染代码块、Mermaid、LaTeX、推理与工具调用折叠区
- 凭据存于 Keychain/Keystore，支持 Tailscale 访问家庭服务器

## 适用场景

- 在手机上使用自托管的 Open WebUI 或 LibreChat 服务
- 不带 Open WebUI 服务器直连本地 Ollama 或 OpenRouter 模型
- 在移动端查看和审批 Hermes agent 的工具执行与定时任务
- 在符合条件的 iOS 设备上离线使用 Apple 本地模型对话

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L10:  A native iOS and Android client for Open WebUI, LibreChat, your own model endpoints, and Hermes agents, with a des
> L84: screen. Conduit is a real Flutter app built to close that gap, and as of 4.0 it
> L94: ## Ways to connect

## 星数曲线

```mermaid
xychart-beta
    title "cogwheel0/conduit 星数(近 26 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 2518 --> 2705
    line [2533, 2541, 2546, 2553, 2557, 2567, 2572, 2578, 2587, 2598, 2606, 2612, 2616, 2624, 2625, 2636, 2643, 2652, 2655, 2658, 2669, 2670, 2675, 2679, 2685, 2690]
```

2026-11-29 2,533 → 2026-12-28 2,690（+157）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `56a79e42589e` · [字段定义](../../DATASET.md)*
