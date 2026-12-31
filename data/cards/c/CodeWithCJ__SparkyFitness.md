# CodeWithCJ/SparkyFitness

⭐ 7,679 · TypeScript · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/CodeWithCJ/SparkyFitness) · [官网](https://codewithcj.github.io/SparkyFitness/) · 个人维护

**自托管家庭健康追踪平台，可选 AI 聊天记录饮食运动**

自托管的健康追踪平台，由后端服务器、Web 前端、iOS/Android 原生应用及 Apple Watch/Wear OS 伴侣应用组成，数据存储在用户自有基础设施上。功能覆盖营养、运动、水分、睡眠、 fasting、身体指标追踪，多用户档案与家庭共享权限，并与 20+ 可穿戴平台、16 个食物营养数据库对接。可选 SparkyAI 聊天功能支持通过对话记录饮食、上传食物图片自动记录（Beta）。许可证为 source-available，非商业用途需授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自托管架构：后端 API + Web 前端 + 移动应用 + 手表伴侣应用
- 集成 Apple Health、Garmin、Fitbit、Oura 等 20+ 健康平台与 16 个食物数据库
- 可选 SparkyAI：聊天记录数据、食物图片自动记录、支持本地 Ollama/vLLM
- 家庭共享与 7 级细粒度权限，OIDC/TOTP/Passkey/MFA 认证

## 适用场景

- 家庭共同追踪饮食、运动与健康数据
- 在自有服务器上替代订阅制健身追踪应用管理数据
- 通过手环/手表自动同步步数、睡眠、体重等指标
- 用聊天或拍照方式快速记录一餐饮食

## 场景标签

 · 领域:健康/健身追踪

## 证据(README 行号)

> L24: A self-hosted, privacy-first alternative to MyFitnessPal, Flo, Hevy, Shotsy & more. Track nutrition, exercise, body
> L146: ## Optional AI Features (Beta)
> L159: Note: AI features are completely optional.

## 星数曲线

```mermaid
xychart-beta
    title "CodeWithCJ/SparkyFitness 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 6823 --> 7756
    line [6900, 6917, 6925, 6942, 6961, 6978, 6997, 7036, 7048, 7096, 7152, 7176, 7194, 7213, 7412, 7454, 7483, 7507, 7534, 7547, 7567, 7579, 7593, 7605, 7631, 7661, 7679]
```

2026-12-02 6,900 → 2026-12-31 7,679（+779）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `79d0d8a57df7` · [字段定义](../../DATASET.md)*
