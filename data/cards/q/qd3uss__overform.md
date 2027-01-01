# qd3uss/overform

⭐ 14 · Kotlin · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/qd3uss/overform) · 个人维护

**操作安卓手机上既有应用的 AI agent，自然语言下达任务**

由安卓端无障碍服务与自托管服务器组成的手机操作 agent：模型读取当前屏幕并决定下一步动作，无需脚本或按应用的集成，可在无 API 的应用中工作。用户可随时触摸屏幕介入或停止；发送、支付、删除等操作需人工批准；读取的事实需经引文核对与第二模型检查。需要 Android 14+ 手机、一台服务器和 OpenRouter key，任务期间屏幕内容经用户服务器发送给模型提供方。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 模型按屏幕内容决定动作，无需脚本或按应用集成
- 用户可触摸介入，agent 让位观察后续续执行
- 事实保存引文并经屏幕文本核对，第二模型检查证据
- 发送/支付/删除等操作在手机与服务端双重确认后才执行

## 适用场景

- 跨应用查询信息（订单日期、哪个邮箱收到邀请）
- 整理火车时刻表等需要翻页读取列表的任务
- 用自然语言设置闹钟等系统操作
- 替代无 API 应用的手动操作流程

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **An AI agent that operates your Android phone, in the apps you already use.**
> L26: There are no scripts, recorded routes or per-app integrations. A model looks at the current screen and decides the 
> L64: You need an Android 14+ phone, a machine for the server (any small VPS or your own computer) and an OpenRouter key.

## 星数曲线

```mermaid
xychart-beta
    title "qd3uss/overform 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-30 13 → 2027-01-01 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `bc9b5cd12f34` · [字段定义](../../DATASET.md)*
