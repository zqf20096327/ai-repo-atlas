# tetherto/qvac

⭐ 940 · TypeScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/tetherto/qvac) · [官网](https://qvac.tether.io) · 组织维护

**本地 AI SDK：让开发者在设备端离线运行多种 AI 模型**

由 Tether 开发的开源本地 AI SDK，提供 JavaScript/TypeScript 与 Python 客户端及 npm 发布的 CLI，用于在 Linux、macOS、Windows、Android、iOS 上本地运行 LLM、语音识别、图像/视频/音乐生成、翻译、OCR 等任务。内置 HTTP 服务器暴露 OpenAI 兼容 API，可作为本地模型提供方接入 OpenCode、OpenClaw 等工具。支持 GGUF 模型、LoRA 微调、RAG 工作流，并通过分布式模型注册表与中继节点实现点对点获取模型。按任务拆分为多个后端包（llamacpp、diffusion-cpp、asr-ggml 等）。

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

- JS/TS 与 Python 双 SDK，Python 包自包含运行时无需 Node.js
- HTTP 服务器提供 OpenAI 兼容 API，可作本地模型提供方
- 覆盖文本生成、嵌入、RAG、LoRA 微调、图像/视频/音乐生成、转录、TTS、翻译、OCR、BCI、VLA 等任务包
- P2P 模型获取与盲中继，不依赖中心化模型托管

## 适用场景

- 在无网络环境下让移动或桌面应用离线运行本地模型
- 把本机模型作为 OpenAI 兼容后端接入现有 AI 工具
- 通过 LoRA 在本地把 LLM 适配到领域任务
- 跨设备点对点分发与获取 AI 模型

## 场景标签

`RAG` `微调` `图像生成` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L31: - **SDK** for building local-first AI applications and systems in JavaScript/TypeScript and Python.
> L32: - **HTTP server** for using QVAC as a local model provider. Its OpenAI-compatible API lets you connect AI tools suc

## 星数曲线

```mermaid
xychart-beta
    title "tetherto/qvac 星数(近 25 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 753 --> 957
    line [770, 773, 780, 786, 795, 808, 818, 823, 826, 830, 829, 830, 841, 847, 850, 857, 860, 864, 869, 897, 909, 921, 923, 927, 940]
```

2026-11-17 770 → 2026-12-16 940（+170）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `f3129b996910` · [字段定义](../../DATASET.md)*
