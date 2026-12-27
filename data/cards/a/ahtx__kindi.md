# ahtx/kindi

⭐ 262 · Python · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/ahtx/kindi) · [官网](https://amirhusain.com/software/kindi/) · 个人维护

**面向低端 GPU 的本地 LLM 推理引擎，提供 OpenAI 兼容 API**

Kindi 是一个软件推理引擎，在用户已有的 GPU（从 1 GB Quadro K420 到 RTX 50 系列）、AMD/Intel Arc 显卡及 x86-64 CPU 上运行多种开源语言模型。提供 OpenAI 兼容 API，支持工具调用、思考模式、prompt cache、图像输入（1.3 新增）、4-bit KV 缓存与自适应专家缓存。Linux/Windows 通过 curl/PowerShell 脚本安装，安装器自动检测显卡、下载模型并启动 localhost:8093 的服务；README 以同卡同文件同上下文的基准对比 llama.cpp 展示吞吐数据。License 为 AGPL-3.0，另有商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 NVIDIA/AMD/Intel 显卡及纯 CPU（AVX2）上运行语言模型
- OpenAI 兼容 API，含工具调用、思考模式与图像输入
- 4-bit KV 缓存与自适应专家缓存扩展低端显存可用上下文
- 提供同卡同文件同上下文的基准对比数据（对 llama.cpp 等）

## 适用场景

- 在没有高端显卡的旧 GPU 上本地运行 LLM
- 为 Open WebUI、Jan 或编码 agent 提供本地 OpenAI 兼容 API
- 在 CPU-only 机器上运行小型量化模型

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
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 206 --> 267
    line [212, 211, 213, 216, 218, 228, 230, 232, 235, 241, 243, 247, 248, 251, 252, 253, 254, 255, 257, 258, 260, 262]
```

2026-11-28 212 → 2026-12-27 262（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `794b1b21142d` · [字段定义](../../DATASET.md)*
