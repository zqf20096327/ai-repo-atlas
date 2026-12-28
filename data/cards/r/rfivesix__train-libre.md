# rfivesix/train-libre

⭐ 23 · Dart · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/rfivesix/train-libre) · [官网](https://trainlibre.com/) · 个人维护

**开源离线优先健身与营养追踪 App（Android/iOS），带 AI 餐食识别**

基于 Flutter 的开源、离线优先力量训练与营养追踪应用，覆盖训练与计划记录、卡路里与宏量营养、体重测量、恢复与睡眠分析；核心数据本地存储，无广告与强制账号。AI 部分作为附加功能：照片/语音/文本录入餐食，可选 Apple Foundation Models 或自备 API key 接入多家在线 provider，也支持 Ollama 与 OpenAI 兼容端点；内置 AI 助手可记录餐食、起草训练计划与食谱草案，变更需用户审阅。通过 App Store、Obtainium、F-Droid 分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 餐食录入：照片/语音/文本四种记录方式之一，多 provider 可选并支持 OpenAI 兼容端点
- 内置 AI 助手：记录餐食、起草训练计划与食谱，提议的变更需审阅后应用
- 离线优先：1,000+ 离线动作目录，支持从 Hevy、Strong、CSV、Excel 导入历史记录
- 含 Bayesian TDEE 估算器、Brzycki 1RM 曲线、肌肉恢复模型等算法功能

## 适用场景

- 记录训练组数并追踪个人记录与容量负荷趋势
- 拍照或语音录入餐食，核对卡路里与宏量估算后保存
- 在无广告、无强制账号的环境下本地管理健康数据
- 从 Hevy、Strong 或 CSV/Excel 迁移训练历史

## 场景标签

 · 领域:健康健身/移动应用

## 证据(README 行号)

> L5:  Private workout and nutrition tracking for Android and iOS.
> L117: - **On-Device AI with Apple Foundation Models:** On compatible iPhones with iOS 26 or later, use Apple's on-device
> L132: - **Privacy & Local-First:** Core data is stored locally. Optional health integrations, backups, AI providers, cat

## 星数曲线

```mermaid
xychart-beta
    title "rfivesix/train-libre 星数(近 6 点)"
    x-axis ["2026-11-29", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-27", "2026-12-28"]
    y-axis "stars" 18 --> 24
    line [19, 20, 21, 22, 23, 23]
```

2026-11-29 19 → 2026-12-28 23（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `cbbcb4e94b5f` · [字段定义](../../DATASET.md)*
