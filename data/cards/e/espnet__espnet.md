# espnet/espnet

⭐ 10,031 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/espnet/espnet) · [官网](https://espnet.github.io/espnet/) · 组织维护

**面向研究者的端到端语音处理工具包**

基于 PyTorch 的端到端语音处理工具包，覆盖语音识别、语音合成、语音翻译、语音增强、说话人日志、歌声合成、语音语言模型等任务。提供 Kaldi 风格的可复现 recipe（从数据准备到评分）、200+ 语料的任务模板，以及数百个发布在 Hugging Face 上的预训练模型。支持 CLI、Python、MCP server、Docker 容器与 Colab notebook 多种调用方式；训练侧支持 DDP、多节点、Slurm/MPI、DeepSpeed。ESPnet1 已不再支持，需使用 ESPnet2/3。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 ASR/TTS/ST/SE/SLU/Diarization 等 12+ 任务类别的统一 recipe 结构
- CLI 命令 espnet transcribe/synthesize/enhance/translate 直接调用预训练模型
- 提供 MCP server，使 Claude、Cursor 等 agent 可调用六项语音任务
- 每个语料一个 run.sh，从数据下载到评分全流程可复现

## 适用场景

- 用预训练模型转录、翻译或增强语音文件
- 在公开语料上训练并复现语音识别/合成基线
- 把训练好的模型打包为 Gradio 应用发布到 Hugging Face Spaces
- 让编程 agent 通过 MCP 调用语音任务工具

## 场景标签

`语音合成` `语音识别` `模型训练` · 领域:内容生成

## 证据(README 行号)

> L3: ### End-to-end speech processing toolkit
> L20: ESPnet is an end-to-end speech processing toolkit built on PyTorch. It covers speech recognition, text-to-speech, s
> L126: |🗣️|**ASR** — speech recognition|`asr1`, `asr2`|Hybrid CTC/attention, Transducer, streaming, Conformer / E-Branchf

## 星数曲线

```mermaid
xychart-beta
    title "espnet/espnet 星数(近 19 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 9990 --> 10034
    line [9999, 10001, 9993, 10010, 10011, 10013, 10016, 10017, 10019, 10020, 10022, 10020, 10022, 10023, 10024, 10026, 10027, 10030, 10031]
```

2026-10-31 9,999 → 2026-12-03 10,031（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `95645ab6a15c` · [字段定义](../../DATASET.md)*
