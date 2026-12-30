# off-grid-ai/OGAD

⭐ 229 · TypeScript · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/off-grid-ai/OGAD) · [官网](getoffgridai.co/pro) · 个人维护

**macOS/Windows/Linux 本地运行的私人 AI 助手，无云无账号**

本地优先的桌面 AI 运行时与工作室，内置模型目录（支持任意 GGUF），推理全部在本机经自研引擎 OGAI-E 完成（聚合 llama.cpp、stable-diffusion.cpp、whisper.cpp、sherpa-onnx、Kokoro）。应用含三部分：聊天/图像生成/语音/RAG 项目的 studio、本地 OpenAI 兼容 API 网关（127.0.0.1:7878，可 headless 运行），以及付费 Pro 的屏幕感知、记忆、复盘与经审批执行层。Pro 为闭源私有包，需购买许可激活，一许可覆盖 5 台设备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 OpenAI 兼容网关，覆盖 chat/图像/语音/embeddings 端点，支持 headless 运行
- OGAI-E 引擎（MIT）聚合 llama.cpp/stable-diffusion.cpp/whisper.cpp/sherpa-onnx/Kokoro
- Pro 层：屏幕 OCR→本地蒸馏记忆、本地转写会议与听写、审批队列执行
- MCP 连接器可在聊天中调用，含预设目录

## 适用场景

- 在无网络/无云环境下本地使用文本、视觉、图像、语音模型
- 给本机或局域网内其他应用提供 OpenAI 兼容的本地模型 API
- 把日常屏幕活动转为可检索的本地记忆与会议纪要

## 场景标签

`AI 助手` `模型网关` `图像生成` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L36: Off Grid AI is a **local-first AI runtime** for your desktop. Download open models from the
> L49: 1. **A studio** — chat (text + vision + reasoning), on-device image generation, voice
> L52: 2. **A gateway** — one local OpenAI-compatible API (`http://127.0.0.1:7878/v1`, no key)

## 星数曲线

```mermaid
xychart-beta
    title "off-grid-ai/OGAD 星数(近 24 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30"]
    y-axis "stars" 176 --> 233
    line [180, 183, 188, 189, 191, 194, 199, 201, 203, 205, 208, 210, 214, 213, 216, 217, 218, 219, 220, 221, 224, 226, 227, 229]
```

2026-12-01 180 → 2026-12-30 229（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `3f72ff3ceb18` · [字段定义](../../DATASET.md)*
