# syed-imadulla/FLOVA

⭐ 4 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/syed-imadulla/FLOVA) · [官网](https://myflova.vercel.app) · 个人维护

**面向印度零工的语音记账与每日可支配金额规划应用**

一款面向印度零工与自由职业者的语音优先财务管理 Android 应用：语音/收据/UPI 截图录入流水，由 AI 生成结构化草稿、用户确认后保存；本地引擎区分本人与代管资金、预留账单与 EMI，输出每日可安全支出金额与现金续航天数。支持英地卡纳泰卢固等多语言语音，财务计算为整数 paise 确定性运算。以签名 APK 分发（不上架 Google Play），需自建 Supabase 后端与 Groq/Sarvam 密钥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音一天记录（最长 90 秒），多语言包括五种印度语言
- not_mine 代管资金独立核算，不计入可支配余额
- AI 仅生成草稿，用户确认后才保存，财务运算为确定性整数计算
- 现金续航引擎按日预测资金可持续天数

## 适用场景

- 收入不固定的自由职业者每天确认可安全花费金额
- 提前看到账单、EMI 与还款日期避免资金断裂
- 通过语音快速记账而不需打字填表

## 场景标签

`语音识别` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7:  The voice-first money companion for gig workers and everyone whose income changes every day:
> L57: FLOVA replaces the monthly budget with one daily answer: **what is safe to spend today**, after keeping aside bills
> L123: |**AI**|Groq (Whisper, gpt-oss, Qwen vision), Sarvam (Bulbul TTS)|Speech, understanding, receipts, voice replies|

## 星数曲线

```mermaid
xychart-beta
    title "syed-imadulla/FLOVA 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-23"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-18 3 → 2026-12-23 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `93bd49ceb2d0` · [字段定义](../../DATASET.md)*
