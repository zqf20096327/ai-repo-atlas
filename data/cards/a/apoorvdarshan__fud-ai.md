# apoorvdarshan/fud-ai

⭐ 617 · Kotlin · MIT · 推送 2026-12-25 · [GitHub](https://github.com/apoorvdarshan/fud-ai) · [官网](https://fud-ai.app) · 组织维护

**iOS/Android 开源卡路里追踪 App：拍照/语音记录饮食与运动**

面向 iPhone、iPad 与 Android 用户的开源卡路里与营养追踪应用，支持语音、拍照、条码扫描、文本或手动录入饮食，保存前可人工核对 AI 估算值，并追踪宏量营养素、水分、体重与训练。AI 访问采用 Bring Your Own Key 模式：在设备上配置 18 家服务商的密钥或本机模型，可设备用模型，也可订阅可选的 Hosted Plus/Pro。核心追踪无需账号、无云同步、无广告；饮食质量评分与健康年龄在手机本地计算。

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

- 语音/拍照/条码/文本多方式记录饮食，保存前人工核对
- BYOK 接入 18 家服务商或本机模型，支持多个备用模型自动切换
- AI Coach 多轮对话查询个人饮食、体重、训练与饮水数据
- 与 Apple Health / Health Connect 同步，支持 Siri 快捷指令

## 适用场景

- 拍照或说话记录每餐并核对卡路里后写入日记
- 用自己的 API 密钥让 AI 估算营养而非手动查表
- 追踪体重趋势、宏量营养素与 877 个动作库的训练记录

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L22: Open-source calorie and nutrition tracker for iPhone, iPad, and Android. Log food by voice, photo, barcode, text, o
> L44:  Talk to log meals, scan food and ask about your day, with an Undo for every change. Runs on Plus or Pro, or your o
> L98:  Use any of 18 providers with your own key, or a model on your phone. Add backups, and see the free options.

## 星数曲线

```mermaid
xychart-beta
    title "apoorvdarshan/fud-ai 星数(近 22 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 558 --> 622
    line [563, 564, 566, 567, 572, 576, 582, 585, 588, 591, 592, 593, 594, 595, 597, 600, 605, 607, 611, 613, 614, 617]
```

2026-11-27 563 → 2026-12-26 617（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `17679f2c9d2c` · [字段定义](../../DATASET.md)*
