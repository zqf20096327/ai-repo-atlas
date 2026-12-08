# apoorvdarshan/fud-ai

⭐ 591 · Kotlin · MIT · 推送 2026-12-07 · [GitHub](https://github.com/apoorvdarshan/fud-ai) · [官网](https://fud-ai.app) · 组织维护

**开源 AI 卡路里与健身追踪应用，服务 iOS/Android 减脂健身人群**

面向 iPhone/iPad/Android 的开源卡路里与营养追踪应用：支持拍照、语音、条码、文字与手动记录饮食，保存前可人工复核 AI 估算结果；追踪宏量营养素、水分、体重趋势与锻炼日志，接入 Apple Health/Health Connect 双向同步，并读取多品牌蓝牙体重秤。AI 部分采用自带密钥（BYOK）模式在设备端配置服务商与模型，可选用设备端方案，另提供可选托管订阅；核心追踪功能不强制账号、云同步或广告。提供 App Store 与 Google Play 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BYOK 模式在设备端自选 AI 服务商、模型与回退方案
- 拍照/语音/条码/文字多方式记录饮食并保存前复核
- 多品牌蓝牙体重秤读取与 Apple Health/Health Connect 双向同步
- AI Coach 多轮对话可检索用户档案、营养与锻炼上下文

## 适用场景

- 拍照或说话记录每餐并追踪热量与宏量营养素
- 配合蓝牙体重秤和健康平台同步追踪减重进度
- 向 AI Coach 询问体重预测与训练回顾

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L6:  Snap, speak, or type your food — AI handles the rest.
> L25: Open-source calorie and nutrition tracker for iPhone, iPad, and Android. Log food by voice, photo, barcode, text, o
> L59: - **AI Access** — free Bring Your Own Key: pick provider, model, fallback, custom instructions, and speech language

## 星数曲线

```mermaid
xychart-beta
    title "apoorvdarshan/fud-ai 星数(近 24 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 514 --> 594
    line [520, 524, 526, 529, 532, 533, 536, 540, 544, 547, 549, 551, 555, 560, 563, 564, 566, 567, 572, 576, 582, 585, 588, 588]
```

2026-11-08 520 → 2026-12-08 588（+68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `e2fd7c42c969` · [字段定义](../../DATASET.md)*
