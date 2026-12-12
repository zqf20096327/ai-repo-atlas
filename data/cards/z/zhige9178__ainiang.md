# zhige9178/ainiang

⭐ 3 · HTML · AGPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/zhige9178/ainiang) · 个人维护 · 中文 README

**安卓本地优先的 AI 角色聊天 App，无需服务器与账号**

单文件 HTML 架构运行于 Android WebView 的 AI 聊天应用，内置 20 个动漫风格角色人格，支持自定义角色、角色卡 JSON 导入导出。通过用户自行配置的第三方 AI 端点产生对话，提供好感度系统（0-100）、隐藏偏好解锁、基于遗忘曲线的长期记忆、记忆星系可视化、流式输出与语风学习等功能。无服务器、无账号、数据本地存储，API 密钥用 Android Keystore + AES-GCM 加密。限制：内容过滤仅为前端单层正则，需 WebView/Chrome 80+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 20 个内置人格 + 自定义角色，角色卡可 JSON 导出分享
- 好感度/心情/精力曲线系统与可选病娇模式
- 基于 FSRS 类遗忘曲线的长期记忆与记忆星系可视化
- 无服务器无账号，API 密钥经 Android Keystore 加密

## 适用场景

- 在安卓手机上与动漫角色进行角色扮演聊天
- 自建角色人格并通过角色卡分享给朋友
- 重视隐私、希望聊天数据不上传的本地 AI 对话

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: > A local-first AI chat app for Android. 20 anime-style AI personas with their own personalities, plus whatever char
> L7: > No server. No account. Nothing uploaded. Chat runs on whatever AI endpoint you plug in.
> L104: - **20 built-in personas** — each with a distinct personality, speech pattern, and set of hidden preferences. Clau

## 星数曲线

```mermaid
xychart-beta
    title "zhige9178/ainiang 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `3739ee838f14` · [字段定义](../../DATASET.md)*
