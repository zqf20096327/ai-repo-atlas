# off-grid-ai/OGAD

⭐ 226 · TypeScript · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/off-grid-ai/OGAD) · [官网](getoffgridai.co/pro) · 个人维护

**本地运行的开源 AI 助手应用：聊天/图像/语音全在设备上**

面向 macOS/Windows/Linux 桌面用户的本地优先 AI 应用，包含三部分： studio（文本+视觉聊天、图像生成、语音输入输出、artifacts 画布、带引用的 RAG 项目、MCP 连接器）、本地 OpenAI 兼容 API 网关（127.0.0.1:7878，支持 chat/images/audio/embeddings，可 headless 运行）、以及付费的 Pro 层（屏幕 OCR 记忆、本地会议转录、听写、剪贴板历史、审批式动作）。推理通过捆绑的 llama.cpp/whisper.cpp 等在本地硬件运行，数据不离开设备。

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

- 单 app 提供聊天/图像生成/语音输入输出/RAG 项目/MCP 工具调用
- 本地 OpenAI 兼容网关可 headless 运行，支持 HTTP 管理模型
- 从内置目录或 Hugging Face 拉取 GGUF 模型，推理捆绑 llama.cpp 等完成
- Pro 层提供屏幕记忆、本地会议转录与审批式动作队列

## 适用场景

- 在无网络/无云依赖的环境下使用本地模型聊天和生成图像
- 用本地 API 网关把开源模型接入自己的应用
- 在文档上做带出处的本地 RAG 问答
- 本地转录会议与语音听写

## 场景标签

`AI 助手` `图像生成` `RAG` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L36: Off Grid AI is a **local-first AI runtime** for your desktop. Download open models from the
> L45: 1. **A studio** — chat (text + vision + reasoning), on-device image generation, voice
> L48: 2. **A gateway** — one local OpenAI-compatible API (`http://127.0.0.1:7878/v1`, no key)

## 星数曲线

```mermaid
xychart-beta
    title "off-grid-ai/OGAD 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 163 --> 231
    line [168, 173, 177, 180, 183, 188, 189, 191, 194, 199, 201, 203, 205, 208, 210, 214, 213, 216, 217, 218, 219, 220, 221, 224, 226, 226]
```

2026-11-27 168 → 2026-12-26 226（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `17b0b35a0ea3` · [字段定义](../../DATASET.md)*
