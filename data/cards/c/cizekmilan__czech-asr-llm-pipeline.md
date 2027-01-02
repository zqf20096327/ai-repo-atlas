# cizekmilan/czech-asr-llm-pipeline

⭐ 4 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/cizekmilan/czech-asr-llm-pipeline) · 个人维护

**捷克语语音转文字：双 ASR 集成 + LLM 裁决的自托管服务**

自托管的捷克语语音识别服务与基准测试：同一音频由 Parakeet（NeMo 运行）与 Whisper large-v3（Faster Whisper 运行）并行转写，由语言模型逐段挑选更可信的转写并做最小修正，可选 pyannote 说话人分离。包含 my_asr 异步 REST 服务（任务队列、GPU worker）与 asr_eval 基准框架（对本地模型与云服务同数据评测）。源自俄斯特拉发大学硕士论文，主分支持续变更，论文对应状态保留在 thesis-submission 标签。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 假设级集成：LLM 逐段在双 ASR 转写间裁决并最小修正
- Common Voice 17 捷克语测试集 WER 4.43%，电话通话 25.93%
- 单 worker 含分离时峰值 10.7 GiB VRAM，RTFx 约 4
- asr_eval 框架在相同数据上评测本地模型与云服务

## 适用场景

- 在本地硬件上转写捷克语录音与客服电话，音频不出内网
- 用同一数据集对自托管与云端 ASR 服务做基准对比
- 对 Whisper 等模型做微调实验

## 场景标签

`语音识别` `模型评测` `微调` · 领域:评测与运维

## 证据(README 行号)

> L3: **Self-hosted Czech speech-to-text service and benchmark. Two open-weight ASR models transcribe the audio, a languag
> L10: No single ASR model gets Czech right everywhere: one is best on read speech, another on phone calls, and they make 
> L23: - **`my_asr`**: an asynchronous REST service with a job queue, GPU workers, LLM refinement and optional speaker dia
> L24: - **`asr_eval`**: a benchmark framework that evaluates local models, inference engines and cloud services on the sa

## 星数曲线

```mermaid
xychart-beta
    title "cizekmilan/czech-asr-llm-pipeline 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-31 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `5e05ba41e9bf` · [字段定义](../../DATASET.md)*
