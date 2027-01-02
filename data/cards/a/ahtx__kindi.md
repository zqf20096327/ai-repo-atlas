# ahtx/kindi

⭐ 267 · Python · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/ahtx/kindi) · [官网](https://amirhusain.com/software/kindi/) · 个人维护

**低成本 GPU 上的 LLM 本地推理引擎，提供 OpenAI 兼容 API**

Kindi 是一个软件 LLM 推理引擎，在既有 GPU（从 1 GB Quadro K420 到 RTX 50 系列、Radeon 集显）及 x86-64 CPU 上运行 Qwen、DeepSeek、Llama、Gemma 等模型。提供 OpenAI 兼容 API（端口 8093），支持工具调用、思考模式、prompt cache、图像输入、4-bit KV cache 与自适应专家缓存。Linux/Windows 通过脚本一键安装，安装器自动检测显卡并下载匹配模型；面向想在现有硬件上本地部署 LLM 的用户。吞吐数字均与 llama.cpp 在同卡同文件同上下文条件下对比给出。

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

- 提供 OpenAI 兼容 API，支持工具调用、思考模式与图像输入
- 支持 NVIDIA、AMD（Vulkan）、Intel Arc 及无 GPU 的 x86-64 CPU 运行
- 4-bit KV cache 与自适应专家缓存扩展低显存卡上的可用上下文
- Linux/Windows 各提供一行命令安装脚本，自动选卡配模型

## 适用场景

- 在旧显卡或集显上本地运行大语言模型
- 把 Open WebUI、Jan 或编码 agent 指向本地 OpenAI 兼容端点
- 在 MoE 模型显存放不下时用系统内存放置专家权重

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: # Kindi 1.3.7: the world's fastest software inference engine for low-cost GPUs
> L11: It serves an OpenAI-compatible API with tool calls, a thinking mode, a prompt cache and, new in 1.3, image input.
> L28: The installer finds your card, picks a model that fits, checks the download, runs `kindi verify` and starts the

## 星数曲线

```mermaid
xychart-beta
    title "ahtx/kindi 星数(近 21 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 214 --> 271
    line [218, 228, 230, 232, 235, 241, 243, 247, 248, 251, 252, 253, 254, 255, 257, 258, 260, 262, 267, 266, 266]
```

2026-12-03 218 → 2027-01-02 266（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `029b28c05fd4` · [字段定义](../../DATASET.md)*
