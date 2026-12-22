# GulshanArora7/kindly-app

⭐ 3 · Kotlin · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/GulshanArora7/kindly-app) · 个人维护

**Android 语音助手：在授权应用内代用户操作手机，本地安全门控**

开源 Android AI 语音助手，通过无障碍服务在用户授权的应用内执行打开应用、读屏、点击、滚动、输入等操作，支持语音或文字下达指令。手机直连用户自选的模型服务商（自带 API key），模型只以文本提出下一步动作，本地的规则化安全门决定每步是否执行：发送、删除、通话需确认，支付/预订的最终按钮从不代按，敏感信息在发送前于手机端遮蔽。新安装默认 dry run，无账号、无服务器、APK 约 27 MB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 无障碍服务驱动，可操作任意授权应用而非固定接入清单
- 本地安全门分级裁决每一步：Allowed/需确认/交还用户/拒绝
- 卡号、密码、PIN 等敏感信息在发送给模型前于手机端遮蔽
- 自带 API key、无服务器、无账号，新装默认 dry run

## 适用场景

- 免手动在 WhatsApp 发消息、加日历事件、放音乐、叫车
- 跨两个购物应用搜索并比较价格与费用
- 以语音滚动、加购等指令完成购物流程但自行付款

## 场景标签

`语音 Agent` `GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L24: Tell Kindly what you want, by voice or by typing, and it does it in your apps: it opens them,
> L34: - **You stay in charge.** It works only in the apps you add, at the level you choose for each,
> L196: The phone talks directly to the model provider you chose. The model never controls the phone:
> L219: |Needs your OK|The step sends, deletes, posts, installs or calls; or the app is set to ask every step; or text rea

## 星数曲线

```mermaid
xychart-beta
    title "GulshanArora7/kindly-app 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `4608b47edc2e` · [字段定义](../../DATASET.md)*
