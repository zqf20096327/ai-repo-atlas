# Quazmoz/InferBridge

⭐ 57 · Python · MIT · 推送 2026-11-16 · [GitHub](https://github.com/Quazmoz/InferBridge) · 个人维护

**面向 Intel 硬件的 OpenAI 兼容本地 LLM 服务器**

Windows 优先的本地推理服务器，基于 OpenVINO GenAI 运行时，将 Intel CPU/GPU/NPU 作为推理目标。提供流式聊天、本地视觉对话、文本 embeddings、模型下载/转换/编译/回滚的生命周期管理、System Doctor 诊断、硬件基准测试与浏览器 UI；暴露 /v1/chat/completions、/v1/responses、/v1/embeddings 等 OpenAI 兼容端点，可复制端点给其他客户端。支持 Microsoft Store、安装包、便携 ZIP 与源码四种安装方式；模型权重单独下载。1.0.0 为 browser-first 构建，1.1.0 起 native 优先，发布物尚未 Authenticode 签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- OpenAI 兼容端点：/v1/chat/completions、/v1/responses、/v1/embeddings，支持流式输出
- OpenVINO GenAI 推理，目标 CPU/GPU/NPU 及 AUTO/MULTI/HETERO 组合表达式
- 模型下载、转换、校验、编译、回滚的事务化生命周期管理
- System Doctor 诊断与硬件基准测试，给出保守的设备/模型建议

## 适用场景

- 在 Intel Windows 电脑上本地运行聊天与视觉模型
- 将本地端点接入 Open WebUI、n8n 或 OpenAI Python SDK
- 为 RAG 等应用生成本地文本 embeddings
- 在 CPU/GPU/NPU 之间测试与切换推理设备

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: InferBridge turns Intel Windows PCs into local AI workstations. It provides a Windows-first, OpenAI-compatible serve
> L7: OpenVINO GenAI remains the inference runtime. InferBridge does not replace OpenVINO, claim ownership of it, or imply
> L210: - `POST /v1/chat/completions` with streaming and non-streaming responses

## 星数曲线

```mermaid
xychart-beta
    title "Quazmoz/InferBridge 星数(近 8 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-26", "2026-12-01"]
    y-axis "stars" 50 --> 58
    line [51, 52, 53, 55, 51, 56, 57, 57]
```

2026-10-29 51 → 2026-12-01 57（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `0988105d6667` · [字段定义](../../DATASET.md)*
