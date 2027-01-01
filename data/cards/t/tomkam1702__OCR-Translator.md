# tomkam1702/OCR-Translator

⭐ 85 · Python · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/tomkam1702/OCR-Translator) · [官网](https://tomkam1702.github.io/OCR-Translator/) · 个人维护

**给玩家实时翻译游戏屏幕字幕并配音的桌面工具**

桌面应用，对屏幕指定区域做 OCR 识别并翻译，输出浮层字幕与本地神经语音配音，覆盖游戏、电影等屏幕内容。OCR 与翻译通过 Google（Gemini/Gemma）或 DeepInfra API 调用，TTS 由内置 Supertonic 3 引擎在本地 CPU 运行。带滑动上下文窗口、双层缓存与用量统计。免费版含每次启动 3 分钟 TTS 试用，无限配音、DeepL 及字幕定位等功能需购买 PRO 许可；源码仅以 EULA 提供用于评估。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多模型 AI OCR（Gemini/Gemma/Qwen）识别风格化字体与亚洲文字
- 内置 Supertonic 3 离线神经语音引擎，31 种语言本地配音
- 滑动上下文窗口保留前后 5 条字幕的叙事连贯
- LRU 内存加磁盘双层缓存降低重复短语成本

## 适用场景

- 玩外语游戏时实时翻译屏幕字幕并听配音
- 看外语电影或视频内容时获取屏幕文字翻译
- 通过娱乐内容辅助学习外语

## 场景标签

`语音合成` `OCR` · 领域:内容生成

## 证据(README 行号)

> L11: **Game-Changing Translator (GCT)** is a state-of-the-art desktop application designed for **real-time screen transl
> L13: Powered by multi-model AI vision recognition (**Gemini**, **Gemma**, and **Qwen**), context-aware translation engin

## 星数曲线

```mermaid
xychart-beta
    title "tomkam1702/OCR-Translator 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-14", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 81 --> 86
    line [82, 83, 84, 85, 85]
```

2026-12-03 82 → 2027-01-01 85（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `759a2f6bf5f4` · [字段定义](../../DATASET.md)*
