# MurthiNext/ScriptDirector

⭐ 55 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/MurthiNext/ScriptDirector) · [官网](https://www.bilibili.com/video/BV1mzXVBmE9J) · 个人维护 · 中文 README

**给需要台本校正 ASR 字幕的创作者：用参考台本生成带时间轴字幕**

Script Director 以参考台本校正 ASR 转录结果：台本提供正确文案，ASR 提供分段与时间轴。程序先清洗台本中的标题、场外提示、括号注音等非朗读内容，再做字符级对齐（基于 rapidfuzz Levenshtein opcodes），按 ASR 分段输出校正后的字幕。提供 lite（仅校正已有 SRT/LRC/词级 JSON）与 full（内置 faster-whisper，可转录音视频）两种发布包，带 GUI 与 config.ini 配置，支持 ja/zh/en 等语言。已知限制：不做声学强制对齐，时间轴完全来自 ASR 分段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 台本清洗 + 字符级对齐 + 按 ASR 分段输出字幕的完整流程
- lite/full 双版本发布包，full 内置 faster-whisper 可转录音视频
- 对 ASR 同音错误、日语汉字/假名混写有容忍度的对齐机制
- 无法匹配的 ASR 段保留原文并标记 unmatched，不做强行替换

## 适用场景

- 已有视频台本，需要生成带时间轴的校正字幕
- ASR 断句或同音字错误较多，用台本修正字幕文本
- 处理日语等语言的字幕并保留 ASR 时间轴

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: Script Director 用一份参考台本校正 ASR 结果：台本负责给出正确文案，ASR 负责给出分段与时间轴。程序会先清洗台本中的标题、场外提示、括号注音等非朗读内容，再把台本与 ASR 文本做字符级对齐，最后按 ASR 分
> L11: |`lite`|已有 ASR 文件（SRT / LRC / 词级 JSON），只做台本校正|约 100 MB|
> L12: |`full-cuXXX`|需要内置 Whisper 转录音频/视频（CPU 或 NVIDIA GPU）|约 2 GB，7z 分卷|

## 星数曲线

```mermaid
xychart-beta
    title "MurthiNext/ScriptDirector 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 54 --> 56
    line [55, 55]
```

2026-11-20 55 → 2026-12-19 55（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `458c93bd05e2` · [字段定义](../../DATASET.md)*
