# modelscope/FunASR

⭐ 21,228 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/modelscope/FunASR) · [官网](www.funasr.com) · 组织维护 · 中文 README

**语音识别工具包：训练/推理/流式 ASR、VAD、标点与说话人分离**

FunASR 是工业级语音识别工具包，覆盖离线、流式与边缘部署。提供任务-模型-运行时可分离的组合方式：ASR 转写、VAD、标点、说话人分离、情感与音频事件识别，包含 SenseVoiceSmall、Paraformer、Fun-ASR-Nano 等模型清单。支持 Python AutoModel、CLI、OpenAI 兼容 HTTP 服务、MCP Server，以及 llama.cpp/GGUF 单二进制 CPU/边缘运行与 Docker 流式服务。Python ≥ 3.8，PyPI 安装；GPU 需自装匹配 CUDA 的 PyTorch wheel。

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

- 统一 AutoModel 接口组合 VAD、ASR、标点、说话人嵌入聚类管线
- OpenAI 兼容 API 服务与 MCP Server（面向 Claude/Cursor/LangChain/Dify/AutoGen）
- llama.cpp/GGUF 单二进制 CPU/边缘部署，内置 FSMN-VAD，无需 Python 运行时
- 支持 vLLM 批量推理加速与 Docker 流式服务

## 适用场景

- 为中文/多语种音频做离线文件转写与标点恢复
- 搭建实时流式语音识别 WebSocket 服务
- 部署 OpenAI 兼容接口给语音 agent 或应用调用
- 在无 GPU 的边缘设备上以 GGUF 二进制运行 ASR

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L5:  Industrial speech recognition toolkit for offline, streaming, and edge deployment.
> L114: FunASR is a toolkit: choose the task, checkpoint, and runtime separately.
> L121: |LLM-based file transcription|Fun-ASR-Nano|`AutoModel`; split-engine `AutoModelVLLM` for the documented GPU path|B

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/FunASR 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 20762 --> 21270
    line [20804, 20964, 20993, 20999, 21008, 21018, 21025, 21033, 21050, 21061, 21065, 21074, 21084, 21093, 21100, 21108, 21128, 21139, 21152, 21158, 21165, 21181, 21199, 21210, 21221, 21224, 21228]
```

2026-11-07 20,804 → 2026-12-07 21,228（+424）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `ee449130632e` · [字段定义](../../DATASET.md)*
