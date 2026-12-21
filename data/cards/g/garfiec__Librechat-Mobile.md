# garfiec/Librechat-Mobile

⭐ 181 · Kotlin · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/garfiec/Librechat-Mobile) · [官网](https://garfiec.com/Librechat-Mobile/) · 个人维护

**LibreChat 的 Android/iOS 原生移动客户端**

名为 Switchboard 的开源应用，以 Compose Multiplatform 原生实现对 LibreChat 服务端的移动端接入，兼容 LibreChat v0.8.4–v0.8.9+dev。功能覆盖流式对话、消息分支、多模型对比、Agents 与 MCP 配置、Skills、定时对话、Artifacts 内联渲染、离线缓存已读会话、多服务器多账号切换、语音听写与 TTS。Android 提供 APK/Obtainium/F-Droid/Google Play，iOS 经 TestFlight 公测或侧载，连接时需在服务端 .env 增加一行配置。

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

- 连接任意标准 LibreChat 服务器，输入 URL 即可接入
- 本地缓存会话支持离线阅读与全量搜索
- 双模型同问对比与 Agents/MCP/Skills 支持
- 发布 APK 带签名证书与 SLSA 构建来源验证

## 适用场景

- 在手机上连接自建的 LibreChat 服务器聊天
- 弱网或无网环境下继续阅读过往会话
- 同时对比两个模型的回答

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  A native LibreChat mobile client for Android and iOS.
> L150: The app works with any standard LibreChat server. During onboarding, you'll enter your server URL (e.g., `https://

## 星数曲线

```mermaid
xychart-beta
    title "garfiec/Librechat-Mobile 星数(近 14 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 164 --> 182
    line [165, 166, 167, 168, 169, 170, 171, 173, 175, 178, 179, 180, 181, 181]
```

2026-11-22 165 → 2026-12-21 181（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a71a33ed96bf` · [字段定义](../../DATASET.md)*
