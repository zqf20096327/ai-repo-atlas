# vikonix/Mimora

⭐ 50 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/vikonix/Mimora) · [官网](https://github.com/vikonix/Mimora/releases/latest) · 个人维护

**离线英语/西语发音训练桌面应用：跟读即打分并指出待改进词**

本地运行的发音训练器：本地 LLM 从用户自备文本生成练习短语，TTS（英语 Kokoro、西语 Supertonic）朗读作参考音，用户跟读后与参考比对打分（0-5 级），默认 phoneme 引擎用 espeak 参考音素对 wav2vec2 音素识别器，另有 acoustic 引擎按录音对比。语音合成、识别、生成与评分全部在本机进行，无需云服务、账号或 API key。提供 Windows Setup 文件、uv/pipx/pip 安装与源码克隆途径，安装预编译 wheel 无需编译工具链。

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

- 跟读后即时打分（0-5 级）并给出待改进词与参考/本人录音回放
- 本地 LLM 从自备文本生成练习短语，避免固定句库
- 两种评分引擎：phoneme（音素对比）与 acoustic（录音声学对比）
- LLM backend 设为 off 的无 LLM 模式，适配低配机器

## 适用场景

- 语言学习者日常跟读练习并查看逐词反馈
- 口音矫正与 shadowing 训练
- 隐私要求下离线练习，语音不上传
- 用自己素材（歌词、剧本）生成口语训练句

## 场景标签

`语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L9: **Free, offline pronunciation trainer for English and Spanish.** Mimora says a
> L62: 1. **Prompt** - the local LLM writes a phrase from your *practice text*, and the TTS voice of the language speaks i
> L64: 3. **Analyze** - your recording is compared with the reference, and prosody (pitch and energy) is added to the resu

## 星数曲线

```mermaid
xychart-beta
    title "vikonix/Mimora 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 39 --> 51
    line [40, 41, 42, 43, 44, 45, 48, 49, 50, 50]
```

2026-12-02 40 → 2027-01-01 50（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `a7228c20622b` · [字段定义](../../DATASET.md)*
