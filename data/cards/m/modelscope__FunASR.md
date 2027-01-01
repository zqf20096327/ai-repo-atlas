# modelscope/FunASR

⭐ 21,538 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/modelscope/FunASR) · [官网](https://www.funasr.com/) · 组织维护 · 中文 README

**开源语音识别工具包：离线/流式/端侧 ASR 与说话人分馏管线**

FunASR 是一个开源语音识别工具包，支持任务、checkpoint 与运行时分离选择：覆盖离线/流式 ASR、VAD、标点、说话人分馏、情感与音频事件识别，模型来源包括 Fun-ASR-Nano、SenseVoiceSmall、Paraformer 及 Qwen3-ASR、Whisper 等第三方 checkpoint。提供 Python AutoModel、CLI、OpenAI 兼容 HTTP 服务、vLLM 批量推理与 GGUF/llama.cpp 端侧路径；Windows 提供免 Python 的 exe 应用，浏览器内可离线转录并导出 SRT/VTT。模型许可与工具包 MIT 许可相互独立。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.2 天,年发版 61,202 位贡献者
- 涨星:近 1 天 **+12**(自 20261016 起算)
- 安装:pypi 包 `funasr` 月下载 272,534
- 平台:— · 协议:OPENAI-API / MCP

## 能力要点

- 同一工具包覆盖 ASR/VAD/标点/说话人分馏/情感/音频事件任务
- OpenAI 兼容 API 服务（funasr-server）与 vLLM 批量推理路径
- GGUF 端侧 checkpoint 经 llama.cpp 运行，Windows exe 免 Python
- CLI 面向 Agent 设计，附 MCP Server 与 Open WebUI/Ollama 配合示例

## 适用场景

- 把中文/多语种录音批量转成带时间戳与说话人标签的 SRT 字幕
- 在 CPU 或端侧离线部署语音转写服务
- 为 voice agent / AI 客户端提供本地语音识别后端
- 训练或微调自有标签的音频识别模型

## 场景标签

`语音识别` `微调` `推理引擎` · 领域:感知与多模态

## 证据(README 行号)

> L5:  Open-source speech recognition toolkit for offline, streaming and edge deployment.
> L128: FunASR is a toolkit: choose the task, checkpoint, and runtime separately.
> L133: |Answer a predefined question about a clip|Qwen-Audio-Jev / Jev-Tiny|Local Python SDK (Tiny on CPU, either model o

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/FunASR 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 21146 --> 21573
    line [21181, 21199, 21210, 21221, 21224, 21228, 21243, 21270, 21281, 21284, 21290, 21295, 21320, 21322, 21335, 21345, 21344, 21350, 21365, 21370, 21383, 21392, 21413, 21471, 21483, 21522, 21538]
```

2026-12-02 21,181 → 2027-01-01 21,538（+357）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ea1531cefa35` · [字段定义](../../DATASET.md)*
