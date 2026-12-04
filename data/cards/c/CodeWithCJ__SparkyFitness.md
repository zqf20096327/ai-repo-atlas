# CodeWithCJ/SparkyFitness

⭐ 6,925 · TypeScript · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/CodeWithCJ/SparkyFitness) · [官网](https://codewithcj.github.io/SparkyFitness/) · 个人维护

**自托管家庭健康追踪平台，AI 聊天记录饮食与运动**

自托管的健康追踪平台，由后端服务、Web 前端、iOS/Android 原生应用及 Apple Watch/Wear OS 伴侣应用组成，在用户自有基础设施上存储健康数据。核心覆盖营养、运动、饮水、睡眠、禁食、情绪与身体测量追踪，支持多用户档案与家庭共享、OIDC/TOTP/Passkey 登录，并与 Apple Health、Garmin、Fitbit 等 8+ 平台及 13 个食物数据库同步。SparkyAI 提供对话式记录与拍照识别餐食，属可选 Beta 功能，需自带 API key 或本地模型。许可为 source-available，非商业许可，商用需授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自托管架构：后端 API + Web 前端 + 移动端与手表伴侣应用
- 对接 Apple Health、Garmin、Fitbit、Oura 等 8+ 可穿戴与健康平台
- 接入 13 个食物营养数据库（Open Food Facts、USDA 等）
- SparkyAI 支持对话记录与食物图片自动记录（BYOK/本地模型，Beta）

## 适用场景

- 家庭多人共用一套系统追踪饮食、运动与健康指标
- 在没有第三方服务依赖的前提下管理自己的健康数据
- 通过聊天或拍照快速记录一餐的摄入情况

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L24: A self-hosted, privacy-first alternative to MyFitnessPal, Flo, Hevy, Shotsy & more. Track nutrition, exercise, body
> L137: SparkyAI provides a conversational interface for logging data and reviewing progress.
> L148: Note: AI features are completely optional.

## 星数曲线

```mermaid
xychart-beta
    title "CodeWithCJ/SparkyFitness 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 6415 --> 6971
    line [6626, 6647, 6461, 6734, 6753, 6766, 6772, 6781, 6787, 6796, 6804, 6816, 6822, 6831, 6841, 6849, 6853, 6858, 6872, 6876, 6878, 6890, 6892, 6900, 6917, 6925]
```

2026-11-01 6,626 → 2026-12-04 6,925（+299）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `53c8ceabf65a` · [字段定义](../../DATASET.md)*
