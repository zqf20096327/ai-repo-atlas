# tetherto/qvac

⭐ 869 · TypeScript · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/tetherto/qvac) · [官网](https://qvac.tether.io) · 组织维护

**本地端运行 AI 的开源 SDK：跨五平台离线推理**

QVAC 是在本地设备运行 AI 工作负载的 SDK，支持 Linux、macOS、Windows、Android、iOS，提供 JavaScript/TypeScript 与 Python 客户端以及一个 OpenAI 兼容的本地 HTTP 服务器。能力覆盖文本生成、嵌入、RAG、LoRA 微调、图像/视频/音乐生成、语音转写、说话人分离、TTS、翻译、OCR、BCI 与 VLA 等，通过模块化后端包（llamacpp、diffusion-cpp、asr-ggml 等）实现。内置 P2P 模型获取与盲中继，无需集中式模型托管。面向构建本地优先、离线可用的 AI 应用开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SDK 提供 JS/TS 与 Python 客户端，另有 OpenAI 兼容的本地 HTTP 服务器（默认 127.0.0.1:11435）
- 覆盖文本生成、RAG、图像/视频/音乐生成、转写、TTS、OCR、翻译等任务的能力表
- 内置 P2P：从对等节点分布式获取模型，NAT 场景下经盲中继路由
- 为 OpenCode、OpenClaw 等工具提供专用插件接入

## 适用场景

- 在手机和桌面应用中离线运行 LLM 推理
- 把本地模型作为 OpenAI 兼容 provider 接入现有 AI 工具
- 在无云依赖的前提下部署 RAG 与语音转写功能
- 通过 P2P 网络分发和获取模型权重

## 场景标签

`推理引擎` `RAG` `语音识别` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L31: - **SDK** for building local-first AI applications and systems in JavaScript/TypeScript and Python.
> L32: - **HTTP server** for using QVAC as a local model provider. Its OpenAI-compatible API lets you connect AI tools suc
> L28: **QVAC** lets you run a comprehensive range of AI workloads locally using open models across Linux, macOS, Windows,

## 星数曲线

```mermaid
xychart-beta
    title "tetherto/qvac 星数(近 24 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 742 --> 875
    line [753, 759, 762, 765, 766, 770, 773, 780, 786, 795, 808, 818, 823, 826, 830, 829, 830, 841, 847, 850, 857, 860, 864, 864]
```

2026-11-08 753 → 2026-12-08 864（+111）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `c762e585a9fe` · [字段定义](../../DATASET.md)*
