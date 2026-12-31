# urakozz/intel-arc-inference-server

⭐ 85 · C++ · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/urakozz/intel-arc-inference-server) · 个人维护

**为 Intel Arc Pro B 系列显卡提供本地 LLM 推理服务**

从零编写的 LLM 推理服务器，面向 Intel Arc Pro B70/B65/B60 与 D270 显卡，使用手写 Level Zero 内核，底层不依赖 PyTorch 或 vLLM。提供 OpenAI 兼容 API 与 Anthropic Messages API，内置 MTP/DFlash 2 等投机解码 drafter、prefix 缓存、并发请求调度与 int8 prefill 后端。要求 Linux 与 xe 内核驱动，双卡需 P2P 与较新 GuC 固件；引擎不自动下载模型，需预先经 hf 命令拉取。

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

- 手写 Level Zero 内核，无 PyTorch/vLLM 依赖
- 默认启用投机解码（MTP head 或 DFlash 2 drafter）
- 提供 OpenAI 兼容 API 与 Anthropic Messages API
- 支持 docker 镜像、离线 tarball、源码构建三种部署方式，镜像带 cosign 签名与 SBOM

## 适用场景

- 在 Arc Pro B 系列显卡上本地部署大模型推理服务
- 为 Claude Code、opencode 等编码 agent 提供后端 API
- 单卡或双卡环境运行长上下文对话与代码生成

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **A fast LLM server for Intel Arc Pro B70, B65 and B60 cards, written from scratch.**
> L5: Hand-written Level Zero kernels for every model it runs, no PyTorch or vLLM underneath, and an OpenAI-compatible
> L246: That serves an OpenAI-compatible API on port 8000, and Anthropic's Messages API for

## 星数曲线

```mermaid
xychart-beta
    title "urakozz/intel-arc-inference-server 星数(近 24 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 21 --> 90
    line [26, 31, 33, 34, 38, 44, 46, 49, 51, 53, 55, 57, 59, 62, 64, 65, 67, 68, 70, 72, 73, 75, 82, 85]
```

2026-12-02 26 → 2026-12-31 85（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `eb29a86bb191` · [字段定义](../../DATASET.md)*
