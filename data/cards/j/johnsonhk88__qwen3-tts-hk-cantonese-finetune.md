# johnsonhk88/qwen3-tts-hk-cantonese-finetune

⭐ 37 · Jupyter Notebook · 推送 2026-11-19 · [GitHub](https://github.com/johnsonhk88/qwen3-tts-hk-cantonese-finetune) · 个人维护 · 中文 README

**为香港粤语微调 Qwen3-TTS 的训练与语音克隆流水线**

面向 Qwen3-TTS（0.6B/1.7B Base）的香港粤语微调工程：提供 cluster→prepare→train→evaluate→serve 五阶段流水线，统一由 scripts/run.sh 调度，支持 LoRA（8–12 GB VRAM）与全量微调（16–24+ GB）、单/多说话人训练。评估用 Whisper ASR 计算粤语-英文混读 WER/CER、ECAPA 说话人相似度与 UTMOS；serve 阶段提供 Gradio 语音克隆 UI 与 CLI。附 MLflow 实验跟踪与 Prometheus+Grafana GPU 监控。要求 NVIDIA GPU、CUDA 12.x、Python 3.11/3.12、FFmpeg、约 25 GB 磁盘。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LoRA/全量微调，单/多说话人导出（final_merged 与多说话人 slot embedding）
- 评估含粤语+英文混读 WER/CER、ECAPA 相似度、UTMOS 音质指标
- Gradio 语音克隆 UI（ASR→TTS）与无 UI 的 CLI 克隆命令
- MLflow 实验跟踪与 Prometheus/Grafana GPU 监控栈

## 适用场景

- 用自己录制的粤语语料定制 TTS 音色
- 对微调前后的模型做 WER/相似度/音质对比评估
- 通过参考录音做任意文本的粤语语音克隆
- 本地单卡环境管理 TTS 训练实验与 GPU 监控

## 场景标签

`语音合成` `微调` · 领域:内容生成

## 证据(README 行号)

> L3: Fine-tune **Qwen3-TTS** (0.6B or 1.7B Base) for Hong Kong Cantonese speech: LoRA or full FT, single- or multi-speake
> L50: |`eval/`|Whisper ASR, mixed Canto–English WER/CER, ECAPA similarity, UTMOS|
> L209: Gradio clones **any reference recording** (ASR → TTS). Separate from `generate_custom_voice`.

## 星数曲线

```mermaid
xychart-beta
    title "johnsonhk88/qwen3-tts-hk-cantonese-finetune 星数(近 8 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-14", "2026-11-18", "2026-11-21", "2026-12-03", "2026-12-04", "2026-12-07"]
    y-axis "stars" 31 --> 39
    line [32, 34, 35, 36, 37, 38, 37, 37]
```

2026-11-07 32 → 2026-12-07 37（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `462fce6f5513` · [字段定义](../../DATASET.md)*
