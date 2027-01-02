# Tiggy-Chan/bako

⭐ 100 · Kotlin · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/Tiggy-Chan/bako) · [官网](https://bako.run) · 个人维护 · 中文 README

**Android 端本地运行的 Agent-First 八模态 AI 工作台**

面向 Android（arm64-v8a）设备的本地多模态 AI 工作台：以本地 Agent 为中心，通过 17 个本地工具规划多步任务，编排聊天、决策、图像、音乐、视频、TTS、ASR、OCR 八种模态，全部推理在设备端完成。提供 Streamable HTTP MCP 服务器与 OpenAI/Anthropic 兼容本地 API、mDNS/NFC/QR 零配置设备间算力共享、沙盒工作区文件工具与离线 HTML/SVG 预览。需下载模型权重后方可完全离线使用；许可为 PolyForm-Noncommercial，另有 playStore 版本分支。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 Agent 编排 8 种模态（Chat/Decision/Image/Music/Video/TTS/ASR/OCR）
- Streamable HTTP MCP 服务器（POST /mcp）与 OpenAI/Anthropic 兼容 API
- mDNS/NFC/QR 零配置设备间算力共享，可撤销对等令牌
- Hexagon HTP NPU/Vulkan/OpenCL 加速，支持加载单文件 GGUF 模型

## 适用场景

- 在无网络环境下于手机上使用多模态 AI 功能
- 将手机端模型能力通过 MCP 暴露给外部客户端
- 多台设备之间通过局域网共享本地算力

## 场景标签

`语音合成` `语音识别` `多模态` `OCR` · 领域:内容生成

## 证据(README 行号)

> L6:  An Agent-First multimodal AI workbench running 100% on Android (<code>arm64-v8a</code>) — one autonomous Agent orch
> L21: **Bako** *(formerly Omni Pocket)* is an **Agent-First, 8-modality on-device AI studio** built for Android. Instead 

## 星数曲线

```mermaid
xychart-beta
    title "Tiggy-Chan/bako 星数(近 10 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 79 --> 100
    line [80, 83, 84, 85, 88, 89, 92, 96, 99, 99]
```

2026-12-18 80 → 2027-01-02 99（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `678ccef80d3b` · [字段定义](../../DATASET.md)*
