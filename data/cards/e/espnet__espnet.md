# espnet/espnet

⭐ 10,038 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/espnet/espnet) · [官网](https://espnet.github.io/espnet/) · 组织维护

**给语音研究者/开发者的端到端语音处理工具包**

基于 PyTorch 的端到端语音处理工具包，覆盖语音识别、TTS、语音翻译、语音增强、说话人日志、歌唱合成、口语理解等任务。提供 Kaldi 风格的可复现 recipe（数据准备到评分）、200+ 语料模板，以及 Hugging Face 上的数百个预训练模型。可通过 pip、CLI（espnet transcribe 等六类命令）、Python API、MCP server 或 Docker 镜像运行；训练支持 DDP、多节点、Slurm/MPI、DeepSpeed。ESPnet1 已不再支持。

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

- CLI 提供 transcribe/translate/synthesize/enhance/phonemize/align 六类命令
- MCP server 使 Claude、Cursor 等 agent 可调用同样六类任务
- 200+ 语料的 Kaldi 风格 run.sh 可复现 pipeline
- Docker 提供 CPU/GPU 推理镜像

## 适用场景

- 跑语音识别或翻译的预训练模型转写音频
- 用同一套 recipe 训练和评测不同语料的模型
- 把训练好的模型打包成 Gradio demo 发布到 Hugging Face Spaces

## 场景标签

`语音识别` `语音合成` `模型训练` · 领域:内容生成

## 证据(README 行号)

> L3: ### End-to-end speech processing toolkit
> L20: ESPnet is an end-to-end speech processing toolkit built on PyTorch. It covers speech recognition, text-to-speech, s

## 星数曲线

```mermaid
xychart-beta
    title "espnet/espnet 星数(近 23 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 10021 --> 10042
    line [10022, 10023, 10024, 10026, 10027, 10030, 10031, 10029, 10031, 10033, 10032, 10036, 10037, 10036, 10038, 10037, 10038, 10041, 10038, 10037, 10036, 10037, 10038]
```

2026-11-25 10,022 → 2026-12-24 10,038（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `671c3b8c82e4` · [字段定义](../../DATASET.md)*
