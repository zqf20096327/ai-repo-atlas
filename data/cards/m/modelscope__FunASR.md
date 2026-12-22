# modelscope/FunASR

⭐ 21,365 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/modelscope/FunASR) · [官网](www.funasr.com) · 组织维护 · 中文 README

**面向开发者的开源语音识别工具包：训练、推理与流式部署**

FunASR 是一个工业级语音识别工具包，将任务、checkpoint 与运行时解耦组织：提供离线与流式 ASR、VAD、标点、说话人分离、情感与音频事件识别等 pipeline，模型通过 AutoModel 加载。支持 PyPI 安装、源码安装、Docker 流式服务镜像与 llama.cpp/GGUF 单二进制的 CPU/边缘部署，并可经 vLLM 做批量 GPU 加速；同时提供 OpenAI 兼容 API 服务与 MCP Server，供 Claude/Cursor/LangChain/Dify/AutoGen 等接入。工具包为 MIT 许可，Model Zoo 中第三方模型许可单独管理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.2 天,年发版 61,202 位贡献者
- 涨星:近 1 天 **+12**(自 20261016 起算)
- 安装:pypi 包 `funasr` 月下载 272,534
- 平台:— · 协议:OPENAI-API / MCP

## 能力要点

- AutoModel 一行加载 ASR/VAD/标点/说话人 pipeline
- OpenAI 兼容 transcription API 与 MCP Server 部署
- GGUF/llama.cpp 单二进制 CPU/边缘运行时（含 Vulkan、CUDA Windows 包）
- vLLM 批量加速与 Paraformer 流式 WebSocket 服务

## 适用场景

- 把中文/多语言录音批量转写成带时间戳文本
- 为语音助手提供流式实时识别服务
- 通过 OpenAI 兼容接口或 MCP 让 AI Agent 调用语音识别
- 在无 GPU 的边缘设备上跑单二进制 ASR

## 场景标签

`语音识别` `推理引擎` · 领域:感知与多模态

## 证据(README 行号)

> L5:  Industrial speech recognition toolkit for offline, streaming, and edge deployment.
> L6:  ASR · VAD · punctuation · speaker pipelines · emotion and audio-event models · OpenAI-compatible serving
> L116: FunASR is a toolkit: choose the task, checkpoint, and runtime separately.

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/FunASR 星数(近 26 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 21074 --> 21391
    line [21100, 21108, 21128, 21139, 21152, 21158, 21165, 21181, 21199, 21210, 21221, 21224, 21228, 21243, 21270, 21281, 21284, 21290, 21295, 21320, 21322, 21335, 21345, 21344, 21350, 21365]
```

2026-11-23 21,100 → 2026-12-22 21,365（+265）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `cb531b95da0f` · [字段定义](../../DATASET.md)*
