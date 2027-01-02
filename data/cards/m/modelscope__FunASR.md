# modelscope/FunASR

⭐ 21,547 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/modelscope/FunASR) · [官网](https://www.funasr.com/) · 组织维护 · 中文 README

**开源语音识别工具包：转写、流式 ASR、说话人分离与服务部署**

FunASR 提供离线与流式语音识别的完整工具链：任务（转写/VAD/标点/说话人/情感/音频事件）、checkpoint 与运行时可分别选择，通过 AutoModel 或 CLI 调用，并支持 OpenAI 兼容 API、MCP Server 与浏览器端离线转写页面。面向需要语音转文字的开发者与终端用户；模型 checkpoint 许可与工具包 MIT 许可相互独立，部分模型为第三方（如 OpenMOSS）。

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

- 统一 AutoModel/CLI 入口，覆盖 ASR、VAD、标点、说话人分离、情感识别
- SenseVoiceSmall 可在浏览器或 Windows 免 Python 环境离线转写并导出 SRT/VTT
- 支持 vLLM 批量推理与 OpenAI 兼容 HTTP 服务（funasr-server）
- Model Zoo 收录自研及第三方模型，GGUF 格式可经 llama.cpp 边缘运行

## 适用场景

- 把录音/视频批量转成带时间戳的字幕文件
- 在 CPU 本地离线转写中文会议或访谈并分说话人
- 部署 OpenAI 兼容接口给 Dify/Agent 等应用调用

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L5:  Open-source speech recognition toolkit for offline, streaming and edge deployment.
> L130: FunASR is a toolkit: choose the task, checkpoint, and runtime separately.
> L236: funasr-server --host 127.0.0.1 --port 8000 --model sensevoice --device cpu

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/FunASR 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 21166 --> 21571
    line [21199, 21210, 21221, 21224, 21228, 21243, 21270, 21281, 21284, 21290, 21295, 21320, 21322, 21335, 21345, 21344, 21350, 21365, 21370, 21383, 21392, 21413, 21471, 21483, 21522, 21538, 21538]
```

2026-12-03 21,199 → 2027-01-02 21,538（+339）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `a60413f3d447` · [字段定义](../../DATASET.md)*
