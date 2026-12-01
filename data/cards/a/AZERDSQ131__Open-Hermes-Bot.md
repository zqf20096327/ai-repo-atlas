# AZERDSQ131/Open-Hermes-Bot

⭐ 48 · TypeScript · NOASSERTION · 推送 2026-11-17 · [GitHub](https://github.com/AZERDSQ131/Open-Hermes-Bot) · [官网](https://azerdsq131.github.io/Open-Hermes-Bot/) · 个人维护

**macOS 上连接自有 Hermes agent 的多 bot 聊天界面**

Electron 桌面应用，为运行在用户自己机器或服务器上的 Hermes agent 运行时提供 macOS 图形界面：侧栏管理多个 bot（Hermes profile）与群组，支持 @mentions、谁发言的房间规则、消息流式回显与会话恢复。应用本身不运行模型、不存会话，仅持有 Hermes API_SERVER_KEY（存 Keychain）；模型凭据由 Hermes 主机持有，支持 Nous Portal、ChatGPT/Codex、Claude Max、SuperGrok 等 OAuth 登录或 ~/.hermes/.env 中的 API key。提供 .dmg 安装包（arm64/x64）与源码运行方式，含手机端 Expo 应用，通过 Tailscale 访问同一会话。依赖已运行的 Hermes 主机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 agent 单窗口群聊：房间规则决定谁回答，支持 tapback 与中途转向
- 应用不持模型 key，凭据保留在 Hermes 主机，无账号无云端
- 模型选择按 bot 记忆，配额耗尽时同提供商自动换免费模型重试
- 自动更新（检查 releases 页后台下载）与源码构建流程

## 适用场景

- 在 Mac 上用一个窗口管理多个 Hermes bot 与群组会话
- 通过 SSH 隧道远程连接服务器上的 Hermes 主机
- 搭配手机端在同一 tailnet 下继续对话

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L53: This app is an **interface for Hermes**. It is not a harness.
> L56: conversations, executes the tools and calls the models. This app is the macOS
> L60: So the app runs no model and keeps no transcript: the conversation lives on the

## 星数曲线

```mermaid
xychart-beta
    title "AZERDSQ131/Open-Hermes-Bot 星数(近 8 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-26", "2026-12-01"]
    y-axis "stars" 39 --> 49
    line [45, 46, 47, 40, 46, 47, 48, 48]
```

2026-10-29 45 → 2026-12-01 48（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `6f49dcd150d3` · [字段定义](../../DATASET.md)*
