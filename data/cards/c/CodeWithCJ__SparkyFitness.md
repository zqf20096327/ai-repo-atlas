# CodeWithCJ/SparkyFitness

⭐ 7,567 · TypeScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/CodeWithCJ/SparkyFitness) · [官网](https://codewithcj.github.io/SparkyFitness/) · 个人维护

**家庭自托管健康追踪平台：记录饮食运动与身体数据**

自托管的健身与健康追踪平台，由后端服务、Web 前端、iOS/Android 原生应用及 Apple Watch/Wear OS 伴侣应用组成，数据存储在用户自控的基础设施上。功能覆盖营养、运动、饮水、睡眠、禁食、情绪与身体测量记录，支持多用户与家庭共享、OIDC/TOTP/Passkey 认证，并集成多种穿戴设备平台与食物营养数据库。AI 功能（对话式记录、拍照识别餐食）为可选 Beta，采用 BYOK 模式由用户自带 LLM。注意声明为 source-available 非商业许可，非开源。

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

- 自托管架构：后端 + Web 前端 + iOS/Android 原生应用 + 手表伴侣应用
- 集成 10+ 穿戴/健康平台（Garmin、Fitbit、Oura 等）与 13 个食物营养数据源
- SparkyAI 对话式记录与食物图片自动记录（Beta，BYOK，支持 Ollama/vLLM 等本地模型）
- 多用户家庭共享、OIDC/TOTP/Passkey/MFA 认证、Home Assistant 集成

## 适用场景

- 家庭共享的健康与营养追踪，数据留在自己的服务器上
- 用对话或拍照的方式快速记录每日饮食
- 汇总 Garmin/Fitbit/Oura 等多个穿戴设备数据到一处看报告

## 场景标签

 · 领域:健康健身/自托管应用

## 证据(README 行号)

> L24: A self-hosted, privacy-first alternative to MyFitnessPal, Flo, Hevy, Shotsy & more. Track nutrition, exercise, body
> L142: ## Optional AI Features (Beta)
> L155: Note: AI features are completely optional.

## 星数曲线

```mermaid
xychart-beta
    title "CodeWithCJ/SparkyFitness 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 6788 --> 7637
    line [6858, 6872, 6876, 6878, 6890, 6892, 6900, 6917, 6925, 6942, 6961, 6978, 6997, 7036, 7048, 7096, 7152, 7176, 7194, 7213, 7412, 7454, 7483, 7507, 7534, 7547, 7567]
```

2026-11-25 6,858 → 2026-12-24 7,567（+709）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `f8aa18cc7430` · [字段定义](../../DATASET.md)*
