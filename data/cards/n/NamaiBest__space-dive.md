# NamaiBest/space-dive

⭐ 5 · Java · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/NamaiBest/space-dive) · 个人维护

**用语音在手机上代为操作 App 的开源 Android AI agent**

Space Dive 是一个 Android 应用（Android 12+，GPL-3.0）：用户说一句话，它通过无障碍服务读取屏幕标签，调用 ChatGPT 计划或 Claude API 生成操作步骤，再由本机代码逐步执行点按、输入、滑动直到完成。架构无中间服务器，直接使用用户自己的账号或 API key。安全规则以代码实现：发送、支付、删除等敏感操作必须用户手动确认。纯 Java 实现、无第三方库、约 400 KB。仅支持英语语音，不上架 Google Play，提供 APK 下载与源码自构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过无障碍服务读取屏幕标签，可操作普通 App 无需专门适配
- 使用用户自己的 ChatGPT 计划或 Claude API key，无中间服务器
- 安全规则由代码强制：发送/支付/删除等操作需用户点按确认
- 纯 Java、无 Gradle、约 400 KB，可在本机阅读和构建

## 适用场景

- 语音让手机打开应用并完成发消息、填表单等操作
- 双手不便时用语音控制手机设置与常用功能
- 按自己偏好定制哪些操作需要确认、哪些 App 禁止进入

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L12: Tap the start button, the home screen widget or the power button, and say what you need. Space Dive opens your apps
> L108: 4. **Plan.** ChatGPT or Claude proposes the next steps as text. It cannot touch the phone.

## 星数曲线

```mermaid
xychart-beta
    title "NamaiBest/space-dive 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2027-01-01 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e6705f87929f` · [字段定义](../../DATASET.md)*
