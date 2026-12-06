# vikonix/Mimora

⭐ 41 · Python · MIT · 推送 2026-11-26 · [GitHub](https://github.com/vikonix/Mimora) · [官网](https://github.com/vikonix/Mimora/releases/latest) · 个人维护

**本地离线的英语/西语发音训练器，录音即评分**

桌面端发音训练应用：本地 LLM 从用户自选文本生成练习短语，Kokoro/Supertonic TTS 合成参考语音，用户朗读后由 phoneme 或 acoustic 双引擎对比打分（0-5 级 + 词级反馈），并支持参考与本人录音回放对比。全流程在本机运行，无需云服务、账号或 API key。支持英语（美/英音）与西班牙语。提供 Windows 安装包与 macOS/Linux 一键脚本；需 16 GB 内存，GPU 可选加速；低配机器可关闭 LLM 与识别模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 LLM 从用户文本无限生成练习短语，支持无 LLM 模式
- phoneme（wav2vec2 音素对比）与 acoustic 双评分引擎，词级反馈与 0-5 评分
- 参考语音与用户录音背靠背回放对比
- 安装后 100% 离线，语音数据不出本机

## 适用场景

- 语言学习者练英语/西语发音并定位需改进的词
- 口音纠正与影子跟读练习
- 隐私敏感用户在离线环境下训练口语

## 场景标签

`语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L9: **Free, offline pronunciation trainer for English and Spanish.** Mimora says a
> L61: 1. **Prompt** - the local LLM writes a phrase from your *practice text*, and the TTS voice of the language speaks i
> L63: 3. **Analyze** - your recording is compared with the reference, and prosody (pitch and energy) is added to the resu

## 星数曲线

```mermaid
xychart-beta
    title "vikonix/Mimora 星数(近 13 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-04", "2026-12-06"]
    y-axis "stars" 24 --> 42
    line [25, 35, 36, 37, 38, 39, 40, 39, 38, 39, 40, 41, 41]
```

2026-11-06 25 → 2026-12-06 41（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `48471142d0a3` · [字段定义](../../DATASET.md)*
