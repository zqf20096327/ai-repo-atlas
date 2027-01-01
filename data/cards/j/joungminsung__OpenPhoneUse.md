# joungminsung/OpenPhoneUse

⭐ 335 · Kotlin · MIT · 推送 2026-12-31 · [GitHub](https://github.com/joungminsung/OpenPhoneUse) · [官网](https://joungminsung.github.io/OpenPhoneUse/) · 组织维护 · 中文 README

**Android 手机上的 AI 代理应用：替你读屏、点按、输入完成任务**

开源 Android 应用，通过无障碍服务读取屏幕并执行点按、输入、滚动、切换应用等操作，按自然语言指令完成比价、改设置、设闹钟等任务，无需 PC、root 或 ADB。AI 模型由用户自选（ChatGPT 登录或 API key），除模型外全部计算在本机运行。内置支付/删除/发送前的强制确认、Stop 按钮、密码由用户输入等安全机制；依赖 Android 11+，需开启无障碍权限，屏蔽截屏的应用（部分银行/支付类）无法操作。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 AccessibilityService 读取屏幕并执行点按/输入/滚动/切换应用
- 支持 ChatGPT、Claude、Gemini、Grok、OpenRouter、Ollama 等模型接入
- 支付与安全变更前强制确认，无自有服务器
- 支持按时/地/通知/日历触发的 Routine 重复任务

## 适用场景

- 用自然语言让手机自动比价、设闹钟、改系统设置
- 为长辈一键调大字体与显示尺寸
- 把重复操作固化为由时间/地点/通知触发的例行任务

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L7:  OpenPhoneUse is a free, open-source Android app that lets an AI agent use your phone for you.
> L117: 1. **It reads the screen.** Android's AccessibilityService gives it the text and buttons, and a screenshot shows i
> L122: Everything except the AI model runs on the phone. Architecture

## 星数曲线

```mermaid
xychart-beta
    title "joungminsung/OpenPhoneUse 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 49 --> 361
    line [75, 79, 87, 92, 98, 107, 115, 122, 128, 139, 147, 158, 168, 184, 225, 239, 247, 257, 263, 271, 280, 291, 298, 303, 321, 328, 335]
```

2026-12-03 75 → 2027-01-01 335（+260）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `5e2ebf20c22d` · [字段定义](../../DATASET.md)*
