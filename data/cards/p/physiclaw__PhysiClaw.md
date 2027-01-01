# physiclaw/PhysiClaw

⭐ 526 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/physiclaw/PhysiClaw) · [官网](https://physiclaw.ai) · 个人维护 · 中文 README

**用机械臂实体操作手机的 AI 代理**

PhysiClaw 通过摄像头读取手机屏幕，用实体触控笔完成点击与滑动，无需在手机安装软件、无需 ADB 线缆或应用 OAuth 授权。用户通过 WhatsApp 向它发消息下达任务（点外卖、买菜、叫车、缴费、回消息），运行时在定时任务或新消息亮屏时唤醒代理，敏感操作前要求确认，完成后回复结果并保存记忆。需 PhysiClaw 机械臂、摄像头和一部 iPhone，CLI 支持 macOS/Windows/Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 摄像头观察屏幕+触控笔实体点击滑动，手机端零安装
- 经 WhatsApp 自然语言下达任务并接收结果
- 支付等敏感操作前请求确认，任务后保存记忆
- MIT 许可同时覆盖硬件 CAD 代码与代理软件

## 适用场景

- 代为完成无公开 API 的日常手机应用操作
- 定时或消息触发自动执行外卖、打车、缴费等任务
- 需要避开应用自动化检测的场景下用实体操作替代注入

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L3: **An AI agent that physically operates a phone the way you do.**
> L9: PhysiClaw watches the screen through a camera and uses a stylus to tap and
> L13: You can ask it to order takeout, shop for groceries, book a ride, pay a bill,

## 星数曲线

```mermaid
xychart-beta
    title "physiclaw/PhysiClaw 星数(近 20 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 426 --> 535
    line [435, 436, 437, 439, 440, 441, 442, 443, 460, 475, 478, 480, 483, 484, 486, 487, 488, 489, 526, 526]
```

2026-12-02 435 → 2027-01-01 526（+91）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `f749e02beff3` · [字段定义](../../DATASET.md)*
