# bpwhelan/GameSentenceMiner

⭐ 1,017 · Rust · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/bpwhelan/GameSentenceMiner) · [官网](https://docs.gamesentenceminer.com) · 个人维护

**游戏玩家语言学习者的句子挖掘自动化工具**

GSM 是一款运行于游戏与 Anki 之间的桌面应用，自动完成闪卡制作流程：通过 VAD 录制并裁剪语音、截取游戏画面（支持 GIF 与去黑边）、使用 OwOCR 定制分支读取无文本钩子游戏的屏幕文字，配合 Yomitan 悬浮词典与游戏内透明覆盖层，并可从历史对白回溯制卡。提供统计面板跟踪汉字接触与阅读目标。可选接入用户自备 API key 的 AI 翻译。安装为下载托管安装包，无需操作终端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- VAD 语音录制 + 截图/GIF 自动生成 Anki 卡片
- 基于 OwOCR 定制分支的屏幕文字识别（两遍处理）
- 游戏内透明覆盖层支持 Yomitan 词典查询与振假名显示
- 提供 HTTP API（默认端口 7275）接收外部脚本文本

## 适用场景

- 游玩无文本钩子游戏时自动挖句制卡
- 游玩中悬浮查词并保留语音与截图到 Anki
- 用统计面板追踪汉字接触量和阅读目标

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L21: - OCR to get get text from a game that doesn't support text hooks.
> L27: GSM is an application designed to automate the process of creating flashcards while you play. It sits between your 
> L35: * **AI Translation:** Optional integration to provide sentence translations using your own API key.

## 星数曲线

```mermaid
xychart-beta
    title "bpwhelan/GameSentenceMiner 星数(近 25 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 927 --> 1025
    line [935, 937, 939, 940, 941, 943, 944, 947, 949, 951, 955, 960, 977, 987, 991, 995, 997, 1000, 1002, 1003, 1006, 1010, 1013, 1017, 1017]
```

2026-12-02 935 → 2026-12-31 1,017（+82）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `5bb446a24d32` · [字段定义](../../DATASET.md)*
