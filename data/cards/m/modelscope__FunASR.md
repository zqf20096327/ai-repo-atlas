# modelscope/FunASR

⭐ 21,471 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/modelscope/FunASR) · [官网](https://www.funasr.com/) · 组织维护 · 中文 README

**面向开发者的开源语音识别工具包，覆盖训练、推理与流式部署**

FunASR 是一个语音识别工具包，支持离线、流式与边缘部署，任务覆盖 ASR、VAD、标点、说话人分离、情感与音频事件识别。采用「任务/检查点/运行时分离」的架构：通过 AutoModel 加载 Model Zoo 中的检查点（如 SenseVoiceSmall、Paraformer、Fun-ASR-Nano），并可经 vLLM 批量加速、GGUF 单二进制运行、Docker 流式服务或 OpenAI 兼容 API/MCP Server 对外提供。工具包为 MIT 许可，模型检查点许可各自独立。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.2 天,年发版 61,202 位贡献者
- 涨星:近 1 天 **+12**(自 20261016 起算)
- 安装:pypi 包 `funasr` 月下载 272,534
- 平台:— · 协议:OPENAI-API / MCP

## 能力要点

- Python AutoModel 一条管线组合 VAD+ASR+标点+说话人聚类
- vLLM 批量加速与 llama.cpp/GGUF 无 Python 边缘运行时
- OpenAI 兼容 API、MCP Server 及 Docker 流式服务多种部署形态
- Model Zoo 覆盖中/英/日等及 31 语种检查点与情感/事件模型

## 适用场景

- 把中文/多语种录音批量转写成带时间戳的文本
- 部署流式实时转写服务供业务调用
- 在 CPU/边缘设备上以单二进制离线跑语音识别
- 为 Claude/Cursor 等 agent 提供 MCP 语音识别工具

## 场景标签

`语音识别` `推理引擎` · 领域:感知与多模态

## 证据(README 行号)

> L5:  Open-source speech recognition toolkit for offline, streaming and edge deployment.
> L118: FunASR is a toolkit: choose the task, checkpoint, and runtime separately.
> L124: |File transcription with emotion/event tags|SenseVoiceSmall|Python `AutoModel`, CPU or GPU|Five-language checkpoin

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/FunASR 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 21112 --> 21440
    line [21139, 21152, 21158, 21165, 21181, 21199, 21210, 21221, 21224, 21228, 21243, 21270, 21281, 21284, 21290, 21295, 21320, 21322, 21335, 21345, 21344, 21350, 21365, 21370, 21383, 21392, 21413]
```

2026-11-27 21,139 → 2026-12-26 21,413（+274）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `77c7a17b1c4d` · [字段定义](../../DATASET.md)*
