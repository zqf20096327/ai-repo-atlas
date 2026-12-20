# apoorvdarshan/fud-ai

⭐ 605 · Kotlin · MIT · 推送 2026-12-19 · [GitHub](https://github.com/apoorvdarshan/fud-ai) · [官网](https://fud-ai.app) · 个人维护

**开源 AI 卡路里与健身追踪应用，iOS/Android 本地优先**

面向 iPhone、iPad 和 Android 的开源卡路里与营养追踪应用：支持语音、拍照、条码、文本与手动录入食物，保存前可人工核验估算值；追踪宏量营养素、水分、体重与锻炼。AI 部分采用 BYOK 模式——用户自带 API key 在设备上配置提供商与模型，支持 Apple Intelligence 端侧回退，无强制账户、云同步或广告。数据本地优先，通过 Apple Health / Health Connect 双向同步；提供 AI Coach 多轮对话、体重预测与 877 项运动库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多模态食物录入：照片（可一次 10 张）、语音（6 种 STT）、条码、文本与手动录入
- BYOK 模式：在设备上选择 AI 提供商、模型与回退，Apple Intelligence 端侧兜底
- AI Coach 多轮对话，可检索个人档案、营养与锻炼上下文
- 本地优先隐私设计，无需账户，支持 HealthKit / Health Connect 同步与蓝牙体脂秤直读

## 适用场景

- 拍照或语音记录每日饮食并追踪热量与宏量营养素
- 让 AI 教练回答体重预测与训练进展问题
- 同步 Apple Health / Health Connect 与蓝牙体重秤数据
- 间歇断食计时与锻炼日记管理

## 场景标签

 · 领域:健康/健身移动应用

## 证据(README 行号)

> L22: Open-source calorie and nutrition tracker for iPhone, iPad, and Android. Log food by voice, photo, barcode, text, o
> L58: - **AI Access** — free Bring Your Own Key: pick provider, model, fallback, custom instructions, and speech language
> L59: - **Apple Intelligence fallback** — on supported iPhones, food-description analysis for text, voice-transcribed, an

## 星数曲线

```mermaid
xychart-beta
    title "apoorvdarshan/fud-ai 星数(近 22 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20"]
    y-axis "stars" 544 --> 610
    line [549, 551, 555, 560, 563, 564, 566, 567, 572, 576, 582, 585, 588, 591, 592, 593, 594, 595, 597, 600, 605, 605]
```

2026-11-21 549 → 2026-12-20 605（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `59cd9b6517d4` · [字段定义](../../DATASET.md)*
