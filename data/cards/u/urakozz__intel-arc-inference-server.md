# urakozz/intel-arc-inference-server

⭐ 65 · C++ · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/urakozz/intel-arc-inference-server) · 个人维护

**面向 Intel Arc Pro B70 显卡的 LLM 推理服务器**

从零编写的 LLM 推理服务器，为 Intel Arc Pro B70 卡片提供手写 Level Zero 内核，底层不依赖 PyTorch 或 vLLM，暴露 OpenAI 兼容 API。支持 MTP/DFlash 2 等 draft 解码、int8 prefill、多卡 tp/replica、前缀缓存，最多每卡 4 个并发请求。仅支持 Linux（需 xe 内核驱动），通过 Docker 镜像、tarball 或源码构建运行；引擎不下载模型，需用户自行从 Hugging Face 缓存获取。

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
- OpenAI 兼容 API，面向 coding-agent 长会话
- MTP/DFlash 2 草稿解码与 int8 KV 缓存
- 支持 1-2 卡 tp/replica 部署，单卡最多 4 并发请求

## 适用场景

- 在 Intel Arc Pro B70 上本地运行 Qwen/Inkling 等模型
- 为 coding agent 提供长上下文推理后端
- 用兼容 OpenAI 的 API 接入本地推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **A fast LLM server for Intel Arc Pro B70 cards, written from scratch.**
> L5: Hand-written Level Zero kernels for every model it runs, no PyTorch or vLLM underneath, and an OpenAI-compatible

## 星数曲线

```mermaid
xychart-beta
    title "urakozz/intel-arc-inference-server 星数(近 22 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 7 --> 69
    line [12, 13, 15, 19, 22, 23, 24, 26, 31, 33, 34, 38, 44, 46, 49, 51, 53, 55, 57, 59, 62, 64]
```

2026-11-20 12 → 2026-12-19 64（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c57107291b63` · [字段定义](../../DATASET.md)*
