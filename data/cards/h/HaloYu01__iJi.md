# HaloYu01/iJi

⭐ 10 · Kotlin · 推送 2026-12-15 · [GitHub](https://github.com/HaloYu01/iJi) · 个人维护 · 中文 README

**MIUI/HyperOS 本地优先记账 App，AI 可关闭**

Android 11+ 的个人记账应用，四 tab（账本/资产/日历/统计）加记一笔面板，覆盖多账本、多币种符号、预算与周期账单、应收垫付、应用锁等。自动化路径包括支付通知解析、AI 识票（自填 API Key，支持智谱 GLM/OpenAI/DeepSeek 等预设）、截图批量导入、Shizuku/无障碍识屏。数据本地优先、无账号体系，支持 CSV/JSON 导入导出、AES-GCM 加密备份与 WebDAV；AI 总开关关闭后全部走本机规则与 ML Kit 本地 OCR。README 未声明开源许可证，需自备签名材料构建 release。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支付通知自动记账（通知使用权+无障碍节点解析）
- AI 识票支持多提供商预设、自填 API Key，可一键关闭回落本地 OCR
- AES-GCM 加密备份，密钥存 Android Keystore
- CSV/JSON 导入导出与 WebDAV 自动备份

## 适用场景

- 在小米手机上低成本记一笔并自动抓取支付通知
- 对小票截图批量识别导入账单
- 无账号、数据不出本机的记账与加密备份

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: 为 MIUI / HyperOS 打造的本地优先个人记账 App。Kotlin + Jetpack Compose，界面按 Miuix（HyperOS）规范重做：胶囊底栏、AGSL 渐进模糊、可折叠顶栏、玻璃质感浮层，主色 `#21
> L10: i记想把「记一笔」的成本压到最低：可以手记，可以从支付通知里自动抓，也可以对着小票截图批量识别。账单默认只留在本机，备份可选加密；AI 能力自带 Key、可随时关掉，关掉后全程本机规则 + 本地 OCR。
> L123: 2. AI 记账开启后，待解析的账单文本 / 图片会发送到你所选的服务商；关闭总开关后，解析全部走本机规则与本地 OCR。

## 星数曲线

```mermaid
xychart-beta
    title "HaloYu01/iJi 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-19"]
    y-axis "stars" 2 --> 6
    line [3, 5]
```

2026-12-16 3 → 2026-12-19 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `18018352f39f` · [字段定义](../../DATASET.md)*
