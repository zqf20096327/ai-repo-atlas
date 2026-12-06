# ReSerendipity/TTS-Turbo

⭐ 15 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/ReSerendipity/TTS-Turbo) · 组织维护 · 中文 README

**自托管多引擎 TTS 工作台：统一 Web UI 完成克隆、配音与音频编辑**

以 FastAPI + HTMX 构建的自托管语音合成平台，将 VoxCPM2、IndexTTS 2.5/2.0、OpenVoice、Step-Audio-EditX、Breeze TTS 2 六套本地引擎注册到同一界面，并提供 Edge-TTS 在线兜底（CPU 可用）。功能覆盖零样本/极致声音克隆、自然语言声音设计、多角色剧本配音、语音转换、音频编辑与 LoRA 微调（实验性）。代码以 Apache-2.0 发布但不打包模型权重，需另行下载并遵守各权重许可；CLI 输出结构化 JSON，提供 OpenAI 兼容 /v1/audio/speech 接口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六引擎统一注册表编排，Edge-TTS 在无 GPU 时自动兜底
- 零样本与极致克隆（参考音频+转写文本）、自然语言声音设计
- CLI 支持 --json 结构化输出与语义化退出码，常驻服务自动复用降低生成耗时
- 多后端自动适配 NVIDIA CUDA / Apple MPS / CPU，界面支持五种语言

## 适用场景

- 为有声内容批量生成多角色配音
- 用少量参考音频克隆特定音色并保存到音色库
- 在无 GPU 环境用 Edge-TTS 在线引擎合成语音
- 通过 OpenAI 兼容 API 或 CLI 把 TTS 接入脚本与 Agent 流程

## 场景标签

`语音合成` `微调` · 领域:内容生成

## 证据(README 行号)

> L23: **TTS MultiModel** 是一个自托管的多引擎语音合成（TTS）平台。它把 VoxCPM2、IndexTTS 2.5、IndexTTS 2.0、OpenVoice、Step-Audio-EditX、Breeze TTS
> L29: - **六引擎统一编排**：声明式引擎注册表，VoxCPM2 / IndexTTS 2.5 / IndexTTS 2.0 / OpenVoice / Step-Audio-EditX / Breeze TTS 2 灵活切换；Edg
> L66: **环境要求**：Windows 10/11 (64-bit) 或 Linux；Python 3.10+（推荐 3.12）；本地引擎建议 NVIDIA GPU（6.5 GB+ 显存），无 GPU 时可用 Edge-TTS 在线引擎

## 星数曲线

```mermaid
xychart-beta
    title "ReSerendipity/TTS-Turbo 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-06"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-04 15 → 2026-12-06 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `c2c89f654eae` · [字段定义](../../DATASET.md)*
