# modelscope/FunASR

⭐ 21,210 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/modelscope/FunASR) · [官网](www.funasr.com) · 组织维护 · 中文 README

**语音识别工具包：为开发者提供训练、推理、流式 ASR 与部署**

FunASR 是一个语音识别工具包，覆盖离线/流式 ASR、VAD、标点、说话人分离、情感与音频事件识别等任务，通过 AutoModel 选择任务与 checkpoint，任务与运行时可分开选择。支持 PyPI 安装、源码安装、HTTP 服务（OpenAI 兼容接口）、Docker 流式服务以及 llama.cpp/GGUF 无 Python 的 CPU/边缘部署，并提供 MCP Server 与 vLLM 批量加速路径。模型许可证与工具包 MIT 许可证相互独立。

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

- AutoModel 一条流水线组合 VAD+ASR+标点+说话人嵌入聚类
- OpenAI 兼容 API 服务与 MCP Server（供 Claude/Cursor 等调用）
- llama.cpp/GGUF 单二进制 CPU/边缘部署，含 Vulkan 与 CUDA Windows 包
- Model Zoo 含 Paraformer、SenseVoiceSmall、Fun-ASR-Nano 等多语言 checkpoint

## 适用场景

- 为中文/多语种音频文件批量生成带时间戳的转录文本
- 部署流式实时语音识别 WebSocket 服务
- 在无 GPU 的边缘设备上以单二进制运行语音识别
- 为语音 agent 提供 OpenAI 兼容或 MCP 接入

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L5:  Industrial speech recognition toolkit for offline, streaming, and edge deployment.
> L114: FunASR is a toolkit: choose the task, checkpoint, and runtime separately.
> L242: Run **SenseVoice / Paraformer / Fun-ASR-Nano** as a **single self-contained binary** on CPU and edge devices — thi

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/FunASR 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 20764 --> 21250
    line [20895, 20902, 20804, 20964, 20993, 20999, 21008, 21018, 21025, 21033, 21050, 21061, 21065, 21074, 21084, 21093, 21100, 21108, 21128, 21139, 21152, 21158, 21165, 21181, 21199, 21210]
```

2026-11-01 20,895 → 2026-12-04 21,210（+315）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `9f773ec3b9bf` · [字段定义](../../DATASET.md)*
