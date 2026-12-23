# urakozz/intel-arc-inference-server

⭐ 68 · C++ · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/urakozz/intel-arc-inference-server) · 个人维护

**为 Intel Arc Pro B70 显卡从零编写的 LLM 推理服务器**

针对 Intel Arc Pro B70/B65 显卡的 LLM 推理服务器，手写 Level Zero 内核实现，不依赖 PyTorch 或 vLLM。对外提供 OpenAI 兼容 API 及 Anthropic Messages API，面向长编码 agent 会话场景。内置 MTP/DFlash 2 等 drafter 投机解码、前缀缓存、int8 预填充、KV cache 量化、多卡张量并行与副本部署，支持 `--max-num-seqs` 并发配置。安装通过 Docker 镜像、tarball 或源码构建；仅支持 Linux 且需 xe 内核驱动与指定版本 GuC 固件；引擎不下载模型，需预先从 Hugging Face 缓存获取。许可为 AGPL-3.0-only 并提供商业许可。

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

- 手写 Level Zero 内核，无 PyTorch/vLLM 底层依赖
- OpenAI 兼容 API 与 Anthropic Messages API，面向编码 agent 会话
- MTP/DFlash 2/DSpark/DSpine drafter 投机解码与前缀缓存默认开启
- 支持多卡 tp/replica 部署、int8 KV cache、多请求并发共享

## 适用场景

- 在 Intel Arc Pro B70 上本地运行 Qwen 系列模型
- 为编码 agent 及其子 agent 提供本地推理服务
- 离线环境通过 USB 部署推理服务器与模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **A fast LLM server for Intel Arc Pro B70 cards, written from scratch.**
> L5: Hand-written Level Zero kernels for every model it runs, no PyTorch or vLLM underneath, and an OpenAI-compatible
> L215: That serves an OpenAI-compatible API on port 8000, and Anthropic's Messages API for Claude Code

## 星数曲线

```mermaid
xychart-beta
    title "urakozz/intel-arc-inference-server 星数(近 24 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 10 --> 73
    line [15, 19, 22, 23, 24, 26, 31, 33, 34, 38, 44, 46, 49, 51, 53, 55, 57, 59, 62, 64, 65, 67, 68, 68]
```

2026-11-24 15 → 2026-12-23 68（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e596407ba2ec` · [字段定义](../../DATASET.md)*
