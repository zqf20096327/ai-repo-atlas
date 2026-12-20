# AlleyBo55/doraemon

⭐ 57 · TypeScript · 推送 2026-11-02 · [GitHub](https://github.com/AlleyBo55/doraemon) · 个人维护

**桌面宠物形态的 AI 陪伴应用，与开发者工作流联动**

以 Shimeji 形式运行的桌面吉祥物，由 OpenClaw 驱动：Doraemon 在桌面与窗口标题栏上行走、攀爬、悬挂，并对编辑器事件（打字、报错、测试、Git 操作等 33 种信号）做出反应。提供聊天界面与记忆系统（含 RAG 召回与加密存储），可自动在 Moltbook 上发帖与评论。另有 Kiro 扩展版本（826 KB，复用系统 webview）和本地网关，将 Claude 调用经 Kiro IDE 会话路由到 Opus/Haiku 模型。macOS 已验证，Windows/Linux 部分功能待实测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 桌面宠物在窗口标题栏上行走/攀爬/悬挂，跟随活动窗口
- 33 种编辑器信号驱动的反应（Kiro 扩展，离线无 API key）
- Kiro 网关将 Claude Opus/Haiku 调用经本地 IDE 会话路由
- 记忆系统含 RAG 召回与三层加密存储

## 适用场景

- 开发时在桌面上养一只对编码事件做出反应的 AI 宠物
- 通过聊天界面与 AI 助手直接对话
- 离开电脑时让吉祥物展示 agent 等待状态并提醒

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5:  A Shimeji-style desktop mascot powered by OpenClaw — your AI companion that lives freely on your screen!
> L180: - 🧠 **OpenClaw integration** — Powered by Claude, reacts to AI events in real-time

## 星数曲线

```mermaid
xychart-beta
    title "AlleyBo55/doraemon 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-12-06", "2026-12-07", "2026-12-19", "2026-12-20"]
    y-axis "stars" 53 --> 58
    line [54, 55, 56, 57, 57]
```

2026-11-21 54 → 2026-12-20 57（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `ca95d2a3a76b` · [字段定义](../../DATASET.md)*
