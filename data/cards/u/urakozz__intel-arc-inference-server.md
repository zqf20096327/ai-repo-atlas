# urakozz/intel-arc-inference-server

⭐ 93 · C++ · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/urakozz/intel-arc-inference-server) · 个人维护

**面向 Intel Arc Pro B 系显卡的本地 LLM 推理服务器**

从零编写的 Intel Arc Pro B70/B65/B60/D270 GPU 推理服务器，内含手写 Level Zero 内核，不依赖 PyTorch 或 vLLM，对外提供 OpenAI 兼容 API 及 Anthropic Messages API，定位长编码 agent 会话场景。支持 MTP/DFlash 2 等投机解码、多卡张量并行或副本部署、并发请求调度，README 给出各模型在不同卡数下的逐项基准数据。仅支持 Linux + xe 内核驱动，通过 Docker 镜像、tarball 或源码构建分发，引擎自身不下载模型，需先用 hf 命令填充 Hugging Face 缓存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 手写 Level Zero 内核，无 PyTorch/vLLM 依赖，提供 OpenAI 兼容 API 与 Anthropic Messages API
- 支持 MTP 层、DFlash 2、DSpark/DSpine 等投机解码器，多卡 tp/replica 部署
- 支持 Mistral 5 Nano、Qwen 系列、Inkling 2 Mini 等模型，最长 1M 上下文，多模型支持图像输入
- 镜像带 cosign 签名、SBOM 与构建溯源，支持 USB 离线安装流程

## 适用场景

- 在 Intel Arc Pro B 系列 GPU 上本地部署 LLM 供编码 agent 长会话调用
- 以 OpenAI 兼容接口把本地模型接入现有工具链
- 在无外网环境中通过 USB 携带镜像与模型离线部署
- 按并发目标自动规划上下文、显存与缓存的多请求服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **A fast LLM server for Intel Arc Pro B70, B65 and B60 cards, written from scratch.**
> L5: Hand-written Level Zero kernels for every model it runs, no PyTorch or vLLM underneath, and an OpenAI-compatible
> L260: That serves an OpenAI-compatible API on port 8000, and Anthropic's Messages API for

## 星数曲线

```mermaid
xychart-beta
    title "urakozz/intel-arc-inference-server 星数(近 24 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 28 --> 94
    line [33, 34, 38, 44, 46, 49, 51, 53, 55, 57, 59, 62, 64, 65, 67, 68, 70, 72, 73, 75, 82, 85, 89, 89]
```

2026-12-04 33 → 2027-01-02 89（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `964890169cf2` · [字段定义](../../DATASET.md)*
