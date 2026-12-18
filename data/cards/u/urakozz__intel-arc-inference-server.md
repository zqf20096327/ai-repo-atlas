# urakozz/intel-arc-inference-server

⭐ 64 · C++ · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/urakozz/intel-arc-inference-server) · 个人维护

**面向 Intel Arc Pro B70 的手写内核 LLM 推理服务器**

为 Intel Arc Pro B70 显卡从零编写的 LLM 推理服务器：每个模型配手写 Level Zero 内核，底层不使用 PyTorch 或 vLLM，对外提供 OpenAI 兼容 API。内置 MTP/DFlash 2/DSpark/DSpine 等草稿机制加速生成，支持多卡 tp/replica 部署、每卡最多 4 个并发请求、int8 KV cache 扩展上下文（最高两卡 1M tokens），通过 --max-num-seqs 一个参数推导其余配置。面向在 Linux 上使用 Intel Arc 显卡运行编码 agent 会话的开发者。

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

- 手写 Level Zero 内核，不依赖 PyTorch 或 vLLM
- OpenAI 兼容 API，运行中可热切换草稿器
- 多卡 tp/replica 部署，单卡最高 4 并发请求，int8 KV cache 扩展至 1M 上下文
- 提供 Docker 镜像、tarball 二进制与源码构建三种安装方式

## 适用场景

- 在 Intel Arc Pro B70 上本地部署 Qwen 系列模型服务编码 agent
- 多卡环境下高吞吐预填充与长上下文推理
- 为多 agent 会话共享单卡 KV cache 与前缀缓存

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **A fast LLM server for Intel Arc Pro B70 cards, written from scratch.**
> L5: Hand-written Level Zero kernels for every model it runs, no PyTorch or vLLM underneath, and an OpenAI-compatible
> L155: That serves an OpenAI-compatible API on port 8000. `GET /health` answers 503 while the model loads and 200 once it

## 星数曲线

```mermaid
xychart-beta
    title "urakozz/intel-arc-inference-server 星数(近 22 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 6 --> 67
    line [11, 12, 13, 15, 19, 22, 23, 24, 26, 31, 33, 34, 38, 44, 46, 49, 51, 53, 55, 57, 59, 62]
```

2026-11-19 11 → 2026-12-18 62（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `06286bb873cc` · [字段定义](../../DATASET.md)*
