# tetherto/qvac

⭐ 947 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/tetherto/qvac) · [官网](https://qvac.tether.io) · 组织维护

**本地 AI SDK：让开发者在设备端离线运行多种 AI 模型**

QVAC 提供 JavaScript/TypeScript 与 Python 的 SDK，以及一个 OpenAI 兼容的 HTTP 服务器，可把本地模型作为模型提供者接入 OpenCode、OpenClaw 等 AI 工具。能力覆盖文本生成、嵌入、RAG、LoRA 微调、图像/视频/音乐生成、语音转写与说话人分离、TTS、翻译、OCR、图像分类、BCI 与 VLA，全部在本地运行，支持 Linux、macOS、Windows、Android、iOS。内置 P2P 能力可从分布式注册表直接向对等节点获取模型，并通过中继穿透 NAT。Python 包自包含运行时，无需 Node.js。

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

- 一个 SDK 覆盖文本生成、RAG、微调、图像/视频/音乐生成、ASR、TTS、翻译、OCR 等任务
- OpenAI 兼容本地服务器（默认 127.0.0.1:11435），可作为本地模型提供者接入其他 AI 工具
- 内置 P2P：分布式模型注册表与盲中继，无需中心化托管
- 跨 Linux/macOS/Windows/Android/iOS，JS/TS 与 Python 双客户端

## 适用场景

- 在移动或桌面应用中离线集成 LLM 推理与语音识别
- 把本地模型通过 OpenAI 兼容 API 接入现有 AI 工具链
- 在无中心化基础设施的场景下点对点分发与获取模型
- 为领域任务做 LoRA 本地微调

## 场景标签

`模型网关` `RAG` `微调` `语音识别` · 领域:Agent 开发

## 证据(README 行号)

> L35: - **SDK** for building local-first AI applications and systems in JavaScript/TypeScript and Python.
> L36: - **HTTP server** for using QVAC as a local model provider. Its OpenAI-compatible API lets you connect AI tools suc
> L32: **QVAC** lets you run a comprehensive range of AI workloads locally using open models across Linux, macOS, Windows,

## 星数曲线

```mermaid
xychart-beta
    title "tetherto/qvac 星数(近 25 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 757 --> 958
    line [773, 780, 786, 795, 808, 818, 823, 826, 830, 829, 830, 841, 847, 850, 857, 860, 864, 869, 897, 909, 921, 923, 927, 940, 942]
```

2026-11-18 773 → 2026-12-17 942（+169）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `f33ca5d6c062` · [字段定义](../../DATASET.md)*
