# bpwhelan/GameSentenceMiner

⭐ 1,017 · Rust · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/bpwhelan/GameSentenceMiner) · [官网](https://docs.gamesentenceminer.com) · 个人维护

**边玩游戏边自动制卡的语言学习沉浸工具**

GSM 是一款游戏语言学习辅助应用，介于游戏与 Anki 之间自动化制卡流程：通过 VAD 录制并裁剪语音、截取游戏画面（支持 GIF 与去黑边）、对无文本钩子的游戏用 OwOCR 定制分支做屏幕识别，提供两轮识别与自定义截取区域；配合 Yomitan 悬浮字典覆盖层实现游戏内查词与自动振假名显示；可选接入用户自有 API key 进行 AI 翻译；附沉浸统计面板与 HTTP 文本接入接口（默认端口 7275）。需 Anki 工具、文本源与游戏配合使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- VAD 录音+自动截屏，自动生成含音频与截图的 Anki 卡片
- 无文本钩子的游戏可用内置 OCR 直接读屏，支持自定义截取区域
- 透明覆盖层：游戏内即时查词、制卡与自动振假名
- HTTP /api/text 接口接收本地脚本文本并做去重/背压处理

## 适用场景

- 玩日文/中文游戏时自动积累生词卡片到 Anki
- 对不支持文本钩子的游戏用 OCR 做句子挖掘
- 回溯过往对话（如过场动画）补制卡片
- 统计追踪每日沉浸学习量与汉字覆盖

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L27: GSM is an application designed to automate the process of creating flashcards while you play. It sits between your 
> L35: * **AI Translation:** Optional integration to provide sentence translations using your own API key.
> L40: For games that don't have a text hook (Agent/Textractor), GSM uses a custom fork of OwOCR to read text directly fro

## 星数曲线

```mermaid
xychart-beta
    title "bpwhelan/GameSentenceMiner 星数(近 25 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 926 --> 1025
    line [934, 935, 937, 939, 940, 941, 943, 944, 947, 949, 951, 955, 960, 977, 987, 991, 995, 997, 1000, 1002, 1003, 1006, 1010, 1013, 1017]
```

2026-12-01 934 → 2026-12-30 1,017（+83）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `27514d2b533e` · [字段定义](../../DATASET.md)*
