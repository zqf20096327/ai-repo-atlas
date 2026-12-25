# modelscope/FunASR

⭐ 21,392 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/modelscope/FunASR) · [官网](https://www.funasr.com/) · 组织维护 · 中文 README

**面向开发者的开源语音识别工具包：训练、推理与流式部署**

FunASR 是一个语音识别工具包，覆盖离线与流式 ASR、VAD、标点、说话人分离、情感与音频事件识别等任务，通过 AutoModel 接口组合 checkpoint 与运行时。提供 PyPI 安装、CLI、OpenAI 兼容 HTTP 服务、MCP Server、vLLM 批量推理，以及 llama.cpp/GGUF 的 CPU/边缘单二进制运行方式。模型许可与工具包的 MIT 许可分离；语言覆盖因 checkpoint 而异。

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

- AutoModel 组合任务、checkpoint 与运行时（ASR/VAD/标点/说话人/情感）
- OpenAI 兼容 API 服务与 MCP Server（Claude/Cursor、LangChain/Dify/AutoGen）
- vLLM 批量推理与 GPU serving 路径
- llama.cpp/GGUF 单二进制 CPU/边缘运行，内置 FSMN-VAD

## 适用场景

- 批量转录中文或多语言音频文件
- 部署流式实时转写服务
- 在无 GPU 的边缘设备上离线运行语音识别
- 为语音 Agent 提供转录后端接口

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L5:  Open-source speech recognition toolkit for offline, streaming and edge deployment.
> L64: result = model.generate(input="https://isv-data.oss-cn-hangzhou.aliyuncs.com/ics/MaaS/ASR/test_audio/asr_example_zh

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/FunASR 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 21102 --> 21418
    line [21128, 21139, 21152, 21158, 21165, 21181, 21199, 21210, 21221, 21224, 21228, 21243, 21270, 21281, 21284, 21290, 21295, 21320, 21322, 21335, 21345, 21344, 21350, 21365, 21370, 21383, 21392]
```

2026-11-26 21,128 → 2026-12-25 21,392（+264）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `983de2e37f83` · [字段定义](../../DATASET.md)*
