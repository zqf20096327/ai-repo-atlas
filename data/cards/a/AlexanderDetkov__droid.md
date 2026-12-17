# AlexanderDetkov/droid

⭐ 112 · Kotlin · GPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/AlexanderDetkov/droid) · [官网](https://getdroid.app/) · 个人维护

**在 Android 手机上代你操作各类 App 完成任务的 AI agent**

一个运行在 Android 14+ 手机上的开源 AI agent：用户说出需求，它在独立的隐藏屏幕上模拟点按与输入来操作几乎任意 App，跨应用汇集信息并完成任务，结果以小应用形式呈现。支持免账号的免费模型、ChatGPT 账号或 Claude 计划，无需自建服务器，登录凭据留在本地。通过 arm64 APK 安装，免 root 需开启无线调试配对；自带离线语音模型（多语种），构建需 JDK 17 与 Android SDK，GPL 3.0 许可。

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

- GUI agent 模式：在独立屏幕上点按与输入，兼容几乎任意 App
- 多任务并行执行，长按电源键语音发起请求
- 提供免费模型、ChatGPT 账号或 Claude 计划三种 AI 接入方式
- 免 root 走无线调试配对，无 Droid 服务器，登录留在手机

## 适用场景

- 让 AI 代我跨多个 App 填表、预约、汇总信息
- 双手占用或收起手机时并行交给它执行任务
- 不想把账号交给第三方服务器、希望本地可控的用户

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  An AI that uses your apps for you.
> L17: - **Uses your apps.** It taps and types the way you do, on a screen of its own, so it works with almost any app.
> L22: - **Your choice of AI.** Free models with no account, your ChatGPT account, or a Claude plan.

## 星数曲线

```mermaid
xychart-beta
    title "AlexanderDetkov/droid 星数(近 14 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 5 --> 121
    line [14, 56, 69, 82, 88, 98, 99, 104, 106, 107, 109, 111, 112, 112]
```

2026-11-27 14 → 2026-12-17 112（+98）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `cb7936e877f1` · [字段定义](../../DATASET.md)*
