# AlexanderDetkov/droid

⭐ 134 · Kotlin · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/AlexanderDetkov/droid) · [官网](https://getdroid.app/) · 个人维护

**替你在安卓手机上操作应用的 AI 代理**

Droid 是一款运行在 Android 13 及以上设备上的开源 AI 代理：在独立的隐藏屏幕上代替用户点击和输入，跨多个应用完成查找与操作任务，同时用户可继续使用手机。任务结果以小型应用界面呈现；支持长按电源键语音提问，提供十余种语言的界面与语音输入。登录凭据保留在本地，无自有服务器。通过 APK 安装，免 root 需开启无线调试配对；自建需 JDK 17 与 Android SDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在独立屏幕上模拟点击与输入，适配各类安卓应用
- 多任务并行执行，用户可同时使用手机
- 可选免费模型、ChatGPT 账号或 Claude 计划作为后端
- APK 安装并支持 Obtainium 自动更新，签名密钥公开 SHA-256

## 适用场景

- 让 AI 代为在多个应用间填写表单、完成事务
- 不依赖厂商服务器的本地手机自动化
- 免账号先试用的手机 agent 体验

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Droid is an AI that uses your Android apps for you, on a screen of its own, while you keep using your phone. No pla
> L17: - **Uses your apps.** It taps and types the way you do, on a screen of its own, so it works with almost any app.
> L22: - **Your choice of AI.** Free models with no account, your ChatGPT account, or a Claude plan.

## 星数曲线

```mermaid
xychart-beta
    title "AlexanderDetkov/droid 星数(近 21 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 63 --> 140
    line [69, 82, 88, 98, 99, 104, 106, 107, 109, 111, 112, 113, 116, 117, 123, 127, 129, 130, 131, 132, 134]
```

2026-11-29 69 → 2026-12-28 134（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `0522a43a89ca` · [字段定义](../../DATASET.md)*
