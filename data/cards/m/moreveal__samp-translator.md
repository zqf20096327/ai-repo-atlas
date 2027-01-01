# moreveal/samp-translator

⭐ 10 · Rust · 推送 2026-12-31 · [GitHub](https://github.com/moreveal/samp-translator) · [官网](https://moreveal.github.io/samp-translator/) · 个人维护

**SA-MP 游戏聊天与对话框的实时翻译插件，支持离线与在线模型**

面向 SA-MP（GTA San Andreas 联机）玩家的 Windows ASI 插件，将聊天、对话框、气泡与 3D 标签就地翻译，并在发送前预览回复的目标语言译文。内置基于 Firefox Translations 的离线翻译，首次使用时下载约 31 MiB 语言包，无需 API key、GPU、Python 或 MoonLoader；也可通过 OpenAI Chat Completions 兼容端点接入在线模型，最多携带六条近期聊天记录作为上下文，支持本地回退与分功能区选择翻译方式。兼容 SA-MP 0.3.7 与 0.3.DL 的多个版本，完整游戏内验证仍在进行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 Firefox Translations 离线翻译，语言包一次性下载后本地运行
- 通过 OpenAI Chat Completions 兼容端点接入多种服务，可携带最多六条聊天上下文
- 聊天、对话框、气泡、3D 标签、物体文字分功能独立开关与回退设置
- 发送前回复预览，草稿在本地保留，原始文本悬停可见

## 适用场景

- 在俄语服务器游玩时实时阅读聊天与对话
- 发送回复前预览并编辑服务器语言的译文
- 无 API key 环境下离线翻译游戏文本

## 场景标签

 · 领域:游戏工具/机器翻译

## 证据(README 行号)

> L9: **Offline translation** runs on your PC. Download the language pack once. No API key required.
> L29: **The built-in translator recognizes game terms without chat history.** For English ↔ Russian, a small model checks

## 星数曲线

```mermaid
xychart-beta
    title "moreveal/samp-translator 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `af909802e646` · [字段定义](../../DATASET.md)*
