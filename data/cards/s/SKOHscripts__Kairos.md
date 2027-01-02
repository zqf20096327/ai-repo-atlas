# SKOHscripts/Kairos

⭐ 37 · Kotlin · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/SKOHscripts/Kairos) · [官网](https://skohscripts.github.io/Kairos/) · 个人维护

**离线优先的任务管理器：本机机器学习排序并预估任务耗时**

跨平台待办事项应用，结合 GTD、WSJF、时间块等方法，回答"现在该做什么、按什么顺序"：将任务排入日程空隙，并用本机机器学习从已完成任务中学习实际耗时以估算。数据留在设备上，无账号、无广告、默认离线，仅可选在线日历连接与桌面更新检查需网络。用 Kotlin Multiplatform + Compose 实现，覆盖 Android、Windows、Linux、macOS 与浏览器，界面支持 6 种语言。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- on-device 机器学习从已完成任务学习任务耗时估算
- 任务自动排序并填入日程空档的时间块机制
- 习惯锚定（固定时刻 + "After..." 短语 + 验证问题，附科学来源）
- Kotlin Multiplatform + Compose 单一代码库覆盖五平台，含 F-Droid 渠道与可复现构建

## 适用场景

- 离线管理每日待办并自动排出执行顺序
- 为习惯建立固定触发时刻与验证问题
- 在没有账号和追踪的前提下跨设备平台使用任务管理

## 场景标签

 · 领域:生产力/个人工具

## 证据(README 行号)

> L18: machine learning: on-device
> L31: order to do them, fits them into the gaps of your day, and uses **on-device
> L32: machine learning** to learn how long they really take. It also helps you

## 星数曲线

```mermaid
xychart-beta
    title "SKOHscripts/Kairos 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 23 --> 38
    line [24, 25, 26, 27, 29, 31, 32, 33, 35, 36, 37, 37]
```

2026-12-03 24 → 2027-01-02 37（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `9532ff2feb29` · [字段定义](../../DATASET.md)*
