# garfiec/Librechat-Mobile

⭐ 190 · Kotlin · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/garfiec/Librechat-Mobile) · [官网](https://garfiec.com/Librechat-Mobile/) · 个人维护

**LibreChat 的 Android/iOS 原生移动客户端**

Switchboard 是 LibreChat 服务端的原生移动客户端，基于 Kotlin Multiplatform/Compose Multiplatform 构建，兼容 LibreChat v0.8.4–v0.9.0-rc1。功能包括 SSE 流式对话、消息分支、双模型对比、Agents 市场与 MCP 配置、定时聊天、离线缓存会话、端上语音听写、Artifacts 内嵌渲染，以及多账户多服务器切换。Android 提供签名 APK（Obtainium/F-Droid/Google Play/GitHub Releases），iOS 处于 TestFlight 公测，另提供未签名 ipa 供侧载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 兼容 LibreChat v0.8.4–v0.9.0-rc1 服务端，支持多账户多服务器切换
- 对话功能覆盖 SSE 流式、消息分支、双模型并排对比、Side Chats
- Agents 市场、MCP 服务器配置、Skills 创建与导入、定时聊天
- 离线缓存会话与后台预取，端上语音听写加云回退

## 适用场景

- 在手机上连接自己部署的 LibreChat 服务端聊天
- 在移动设备上对比两个模型的同题回答
- 在信号不佳时离线阅读已缓存的对话
- 在手机上配置和管理 Agents 与 MCP 服务器

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  A native LibreChat mobile client for Android and iOS.
> L16: > **Backend compatibility:** Tested against LibreChat **v0.8.4 – v0.9.0-rc1**. Older releases may work but are not 

## 星数曲线

```mermaid
xychart-beta
    title "garfiec/Librechat-Mobile 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-27", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 170 --> 191
    line [171, 173, 175, 178, 179, 180, 181, 183, 184, 185, 188, 190, 190]
```

2026-12-04 171 → 2027-01-02 190（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `6ca6a0a6c7e7` · [字段定义](../../DATASET.md)*
