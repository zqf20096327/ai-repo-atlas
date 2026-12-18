# urakozz/intel-arc-inference-server

⭐ 62 · C++ · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/urakozz/intel-arc-inference-server) · 个人维护

**面向 Intel Arc Pro B70 的本地 LLM 推理服务器**

为一张或两张 Intel Arc Pro B70 卡编写的 LLM 推理服务器，从零实现，使用手写 Level Zero/OpenCL 内核，不依赖 PyTorch 与 vLLM。提供 OpenAI 兼容 API，支持投机解码、前缀缓存、int8 KV 缓存、单卡/双卡 tp/pp/replica 并行与多并发请求。运行 Qwen4-35B-A3B、Qwen3.8-Flash-Next、Inkling 2 Mini、Qwen3.8-27B 等模型。通过 Docker 镜像或 tarball 分发，也可源码编译。AGPL-3.0 许可，另提供商业许可。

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

- 手写 Level Zero/OpenCL 内核，不依赖 PyTorch 与 vLLM
- 默认开启投机解码与前缀缓存，支持热切换（/v1/control/reconfigure）
- OpenAI 兼容 API，支持 tp/pp/replica 并行与最多 8 并发请求
- 支持最长 1M token 上下文（模型与配置相关）

## 适用场景

- 为 coding agent（如 opencode）提供本地 OpenAI 兼容推理后端
- 在 Intel Arc Pro B70 上本地运行 Qwen 系列与 Inkling 模型
- 单卡 32GB 环境下运行长上下文模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **A fast LLM server for one or two Intel Arc Pro B70 cards, written from scratch.** Hand-written Level Zero / OpenCL
> L4: kernels tuned for each model it runs - no PyTorch, no vLLM underneath - and an OpenAI-compatible API built for long
> L115: # an OpenAI-compatible server on port 8000 (built from source: ./build/src/cli/b70-serve in place of $B70);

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `c94c317d3057` · [字段定义](../../DATASET.md)*
