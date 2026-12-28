# ahtx/kindi

⭐ 262 · Python · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/ahtx/kindi) · [官网](https://amirhusain.com/software/kindi/) · 个人维护

**面向低端 GPU 的本地 LLM 软件推理引擎，提供 OpenAI 兼容 API**

在现有 NVIDIA/AMD/Intel Arc 显卡及纯 x86-64 CPU 上运行语言模型的推理引擎，从 1 GB 显存的 Kepler 卡到 RTX 50 系列均可运行。提供 OpenAI 兼容 API，支持工具调用、思考模式、prompt 缓存、图像输入、4-bit KV 缓存与自适应专家缓存。通过一键脚本安装，自动检测显卡并选择模型，在 localhost 启动服务；README 大量给出与 llama.cpp 的同卡对比测速表。AGPL-3.0 许可，另提供商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API，支持工具调用、思考模式与 prompt 缓存
- 支持从 1 GB 显存 Kepler 卡到 RTX 50 系列、AMD 集成显卡及无 GPU 的 x86-64 CPU
- 4-bit KV 缓存与自适应专家缓存扩展同卡可用上下文
- Qwen、DeepSeek、Llama、Gemma 等模型 + 图像输入（1.3 新增）

## 适用场景

- 在低端或旧款 GPU 上本地运行大模型推理服务
- 为 Open WebUI、Jan 或编码 agent 提供本地 API 后端
- 在无 GPU 的 CPU 环境下运行量化模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: Kindi runs language models on the GPU you already have, from a 1 GB Quadro K420 to the RTX 50 series,
> L11: It serves an OpenAI-compatible API with tool calls, a thinking mode, a prompt cache and, new in 1.3, image input.
> L28: The installer finds your card, picks a model that fits, checks the download, runs `kindi verify` and starts the

## 星数曲线

```mermaid
xychart-beta
    title "ahtx/kindi 星数(近 22 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 206 --> 267
    line [211, 213, 216, 218, 228, 230, 232, 235, 241, 243, 247, 248, 251, 252, 253, 254, 255, 257, 258, 260, 262, 262]
```

2026-11-29 211 → 2026-12-28 262（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `546bcd64ac02` · [字段定义](../../DATASET.md)*
