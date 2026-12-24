# apoorvdarshan/fud-ai

⭐ 614 · Kotlin · MIT · 推送 2026-12-24 · [GitHub](https://github.com/apoorvdarshan/fud-ai) · [官网](https://fud-ai.app) · 个人维护

**开源本地优先的 AI 卡路里与锻炼追踪 App（iOS/Android）**

面向 iPhone、iPad 与 Android 的开源卡路里与营养追踪应用：支持拍照/扫码/语音/文本/手动五种记录方式，保存前可人工核对 AI 估算值；提供宏量营养素、水分、体重、 fasting 与锻炼记录，双端分别以 Swift 与 Kotlin 实现，支持 Apple Health 与 Health Connect 同步。AI 访问采用自带密钥（BYOK）方式在设备端配置，可选设备端本地方案或订阅托管服务；核心追踪无强制账号、无云同步、无分析或广告。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 拍照、条码、语音、文本、手动五种食物记录方式，保存前可审核估算值
- 自带密钥（BYOK）在设备端选择 AI 提供商、模型与回退项
- AI Coach 多轮对话可查询体重、营养、锻炼等应用内数据
- 与 Apple Health / Health Connect 双向同步，支持多品牌蓝牙体脂秤读取

## 适用场景

- 用照片或语音快速记录每日饮食并核对 AI 估算的热量
- 追踪宏量营养素、水分、体重与锻炼进度并同步到系统健康平台
- 通过与 AI 教练对话查询饮食质量与训练情况
- 在无账号、数据仅存本地的前提下做隐私优先的热量管理

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L22: Open-source calorie and nutrition tracker for iPhone, iPad, and Android. Log food by voice, photo, barcode, text, o
> L58: - **AI Access** — free Bring Your Own Key: pick provider, model, fallback, custom instructions, and speech language
> L59: - **Apple Intelligence fallback** — on supported iPhones, food-description analysis for text, voice-transcribed, an

## 星数曲线

```mermaid
xychart-beta
    title "apoorvdarshan/fud-ai 星数(近 22 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 550 --> 618
    line [555, 560, 563, 564, 566, 567, 572, 576, 582, 585, 588, 591, 592, 593, 594, 595, 597, 600, 605, 607, 611, 613]
```

2026-11-25 555 → 2026-12-24 613（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `3e0aa02f91ba` · [字段定义](../../DATASET.md)*
