# modelscope/FunASR

⭐ 21,522 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/modelscope/FunASR) · [官网](https://www.funasr.com/) · 组织维护 · 中文 README

**语音识别工具包：训练、推理、流式 ASR 与 OpenAI 兼容服务**

覆盖离线、流式与边缘部署的开源语音识别工具包，提供 VAD、标点、说话人分离、情感与音频事件模型的 pipeline。模型、checkpoint 与运行时可分离选择：Python AutoModel、vLLM 批量推理、llama.cpp/GGUF 单二进制 CPU 路径、WebSocket 实时转写与 OpenAI 兼容/MCP 服务。模型许可与工具包 MIT 许可分离；不同 checkpoint 语言覆盖各异，需自行在目标音频与硬件上测试。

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

- 提供 ASR/VAD/标点/说话人分离等 pipeline 与训练支持
- OpenAI 兼容 API 服务与 MCP Server 部署方式
- llama.cpp/GGUF 路径支持 CPU 与边缘设备单二进制运行
- Model Zoo 含多语言 ASR、情感识别、音频事件等模型

## 适用场景

- 把录音或视频批量转写成文字并生成 SRT 字幕
- 部署本地流式实时转写 WebSocket 服务
- 在无 GPU 的边缘设备上运行语音识别
- 为语音 Agent 提供转写后端

## 场景标签

`语音识别` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L5:  Open-source speech recognition toolkit for offline, streaming and edge deployment.
> L122: FunASR is a toolkit: choose the task, checkpoint, and runtime separately.

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/FunASR 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 21130 --> 21557
    line [21165, 21181, 21199, 21210, 21221, 21224, 21228, 21243, 21270, 21281, 21284, 21290, 21295, 21320, 21322, 21335, 21345, 21344, 21350, 21365, 21370, 21383, 21392, 21413, 21471, 21483, 21522]
```

2026-12-01 21,165 → 2026-12-31 21,522（+357）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a10afe05f2e3` · [字段定义](../../DATASET.md)*
