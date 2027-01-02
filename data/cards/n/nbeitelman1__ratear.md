# nbeitelman1/ratear

⭐ 12 · Jupyter Notebook · MIT · 推送 2026-12-24 · [GitHub](https://github.com/nbeitelman1/ratear) · 个人维护

**在 Colab 上将长音频转为带说话人标注的精确转录**

RatEar 是一个运行于 Google Colab 的两遍语音转录流水线：第一遍用 WhisperX（Whisper large-v3）+pyannote 说话人分离+wav2vec2 字级时间戳+SpeechBrain ECAPA 声纹命名；第二遍用 Cohere Transcribe 独立听写；两者不一致处由 LLM judge 在'只重组、不造词'等硬规则下合成混合文本，否定词与人名分歧升级给人复核。提供 Large/Normal/Turbo 三档 notebook，输出 txt/json/srt、judge 日志与统计 sidecar，含背景音乐检测与静默漏听检查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两遍转录 + LLM judge 混合裁决，judge 受'只重组已听到的词'等硬规则约束
- 说话人分离与 ECAPA 声纹将真实姓名标注到说话人
- 否定词/人名分歧强制升级人工复核，全部裁决写入 judge 日志
- 静默漏听 tripwire 与可选盲评 packet 用于人工校验引擎

## 适用场景

- 把会议、通话、田野录音转成逐行带时间戳和说话人的文本
- 需要对转录中否定词和专有名词做人工把关的场景
- 在免费 Colab GPU 上分档（准确/均衡/速度）处理批量音频

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L11: RatEar turns long-form audio — meetings, calls, field recordings, voice memos — into accurate, speaker-labelled, li
> L15: 1. **Pass 1 — the champion.** Whisper **large-v3** (via WhisperX) for words, **pyannote** for speaker diarization, 
> L31: All three v7 tiers ship in this repo as preset notebooks (`notebooks/ratear-v7-large.ipynb`, `ratear-v7-normal.ipyn

## 星数曲线

```mermaid
xychart-beta
    title "nbeitelman1/ratear 星数(近 5 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 7 --> 13
    line [8, 9, 10, 12, 12]
```

2026-12-23 8 → 2027-01-02 12（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `c0b23c53a63f` · [字段定义](../../DATASET.md)*
