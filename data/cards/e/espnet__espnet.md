# espnet/espnet

⭐ 10,038 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/espnet/espnet) · [官网](https://espnet.github.io/espnet/) · 组织维护

**端到端语音处理工具包：识别/合成/翻译等任务的训练与推理**

基于 PyTorch 的端到端语音处理工具包，覆盖语音识别、TTS、语音翻译、增强、说话人日志、歌声合成、SpeechLM 等任务。提供三种调用方式：CLI 命令（transcribe/translate/synthesize/enhance 等）、Python API（预训练模型加载）、MCP server 供 agent 调用。Kaldi 风格 recipe 从数据准备到评分可复现，200+ 语料 recipe，数百个预训练模型发布在 Hugging Face。支持 DDP、多节点、Slurm/DeepSpeed 训练。ESPnet1 已不再支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI/Python/MCP/容器四种方式调用同一批预训练模型
- 覆盖 ASR、TTS、ST、SE/SS、SVS、SLU、SPK/DIAR、SSL、SpeechLM 等任务
- Kaldi 风格 run.sh recipe：数据→特征→训练→评分全流程
- 200+ 语料 recipe 与 Hugging Face 上的数百个预训练模型

## 适用场景

- 用一条命令转写音频或合成语音
- 在公开语料上训练并复现语音模型实验
- 为 agent 提供 MCP 形式的语音处理工具
- 训练好的模型打包为 Gradio 应用发布到 Hugging Face Spaces

## 场景标签

`语音合成` `语音识别` `模型训练` · 领域:内容生成

## 证据(README 行号)

> L20: ESPnet is an end-to-end speech processing toolkit built on PyTorch. It covers speech recognition, text-to-speech, s
> L73: espnet transcribe audio.wav                # detects the language
> L126: |🗣️|**ASR** — speech recognition|`asr1`, `asr2`|Hybrid CTC/attention, Transducer, streaming, Conformer / E-Branchf

## 星数曲线

```mermaid
xychart-beta
    title "espnet/espnet 星数(近 22 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 10028 --> 10042
    line [10030, 10031, 10029, 10031, 10033, 10032, 10036, 10037, 10036, 10038, 10037, 10038, 10041, 10038, 10037, 10036, 10037, 10038, 10039, 10040, 10038, 10038]
```

2026-12-02 10,030 → 2027-01-01 10,038（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `0eaf8986604a` · [字段定义](../../DATASET.md)*
