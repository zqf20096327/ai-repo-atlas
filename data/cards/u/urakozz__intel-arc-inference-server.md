# urakozz/intel-arc-inference-server

⭐ 75 · C++ · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/urakozz/intel-arc-inference-server) · 个人维护

**面向 Intel Arc Pro B 系列显卡的本地 LLM 推理服务器**

从零实现的 Intel Arc Pro B70/B65/B60（及实验性 D270）LLM 推理服务器：手写 Level Zero 内核，不依赖 PyTorch 或 vLLM，对外提供 OpenAI 兼容 API 及 Anthropic Messages API。支持 MTP/DFlash 2 等投机解码 drafter、int8 KV 缓存长上下文、多卡张量并行与副本、并发请求，部分模型支持图像输入。引擎不下载模型，需预先用 hf download 拉入 Hugging Face 缓存。仅支持 Linux + xe 内核驱动；提供 Docker 镜像、离线 tarball 与源码构建三种方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 手写 Level Zero 内核，底层不依赖 PyTorch 或 vLLM
- 提供 OpenAI 兼容 API 与 Anthropic Messages API（用于 Claude Code）
- 支持 DFlash 2/DSpark/DSpine 投机解码与 `--max-num-seqs` 并发配置
- 镜像带 cosign 签名、SBOM 与构建溯源，支持 USB 离线安装

## 适用场景

- 在 Arc Pro B70/B65/B60 显卡上本地部署 Qwen 等模型
- 为编码 agent 提供长上下文本地推理后端
- 无外网环境下通过 USB 安装镜像与模型并运行推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **A fast LLM server for Intel Arc Pro B70, B65 and B60 cards, written from scratch.**
> L5: Hand-written Level Zero kernels for every model it runs, no PyTorch or vLLM underneath, and an OpenAI-compatible
> L246: That serves an OpenAI-compatible API on port 8000, and Anthropic's Messages API for

## 星数曲线

```mermaid
xychart-beta
    title "urakozz/intel-arc-inference-server 星数(近 22 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 20 --> 77
    line [24, 26, 31, 33, 34, 38, 44, 46, 49, 51, 53, 55, 57, 59, 62, 64, 65, 67, 68, 70, 72, 73]
```

2026-11-28 24 → 2026-12-27 73（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `69502b6f2d5e` · [字段定义](../../DATASET.md)*
