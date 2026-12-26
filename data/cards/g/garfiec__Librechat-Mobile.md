# garfiec/Librechat-Mobile

⭐ 184 · Kotlin · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/garfiec/Librechat-Mobile) · [官网](https://garfiec.com/Librechat-Mobile/) · 个人维护

**LibreChat 原生 Android/iOS 客户端：手机端访问自建聊天服务**

Switchboard 是 LibreChat 的原生移动客户端，基于 Kotlin Multiplatform/Compose 构建，适配服务端 v0.8.4–v0.8.9+dev。功能覆盖流式聊天、多账号多服务器切换、双模型对比、Agent 交互与 MCP 配置、定时对话、离线缓存会话、语音输入与 TTS、内联渲染 Mermaid/SVG/HTML 等 artifacts。Android 通过 APK/Obtainium/F-Droid/Google Play 分发，iOS 处于 TestFlight 公测，需自行部署 LibreChat 服务端。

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

- 原生 Android/iOS 应用，适配 LibreChat v0.8.4–v0.8.9+dev
- 双模型对比、Side Chats、Agent 提问确认与 MCP 服务器配置
- 会话离线缓存与后台预取，支持多账号多服务器切换
- APK 带 Sigstore 构建溯源证明与固定签名密钥

## 适用场景

- 在手机上使用自己部署的 LibreChat 服务
- 多账号管理多个 LibreChat 服务器并快速切换
- 网络不稳定时离线阅读历史会话

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5:  A native LibreChat mobile client for Android and iOS.
> L16: > **Backend compatibility:** Tested against LibreChat **v0.8.4 – v0.8.9 +dev** (partial sync to an untagged `dev` c
> L46: - **Everything where you'd look for it** — your model, its settings, tools, and attachments sit together right wher

## 星数曲线

```mermaid
xychart-beta
    title "garfiec/Librechat-Mobile 星数(近 14 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-26"]
    y-axis "stars" 166 --> 185
    line [167, 168, 169, 170, 171, 173, 175, 178, 179, 180, 181, 183, 184, 184]
```

2026-11-27 167 → 2026-12-26 184（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `b3ab13818add` · [字段定义](../../DATASET.md)*
