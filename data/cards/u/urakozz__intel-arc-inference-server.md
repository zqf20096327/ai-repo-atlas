# urakozz/intel-arc-inference-server

⭐ 70 · C++ · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/urakozz/intel-arc-inference-server) · 个人维护

**面向 Intel Arc Pro 显卡的本地 LLM 推理服务器**

从零编写的 LLM 推理服务器，为 Intel Arc Pro B70/B65/B60 及 D270 数据中心 GPU 提供推理服务；每个模型使用手写 Level Zero 内核，不依赖 PyTorch 或 vLLM。提供 OpenAI 兼容 API 与 Anthropic Messages API，内置 MTP/DFlash 2 草稿推测解码、前缀缓存、多请求并发、tp/replica 多卡策略，支持视觉输入与 262k–1M 长上下文。需 Linux 与 xe 内核驱动；模型需经 Hugging Face 缓存手动下载，引擎自身不下载任何内容。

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

- 手写 Level Zero 内核，无 PyTorch/vLLM 底层
- 提供 OpenAI 兼容 API 与 Anthropic Messages API（面向 Claude Code）
- MTP/DFlash 2 草稿推测解码与前缀缓存默认开启
- 支持 Docker、tarball 离线安装、源码构建与 Helm chart

## 适用场景

- 在 Intel Arc Pro B70/B65/B60 上本地部署 Qwen 等模型
- 为编程 agent 提供长会话本地推理 API
- 无网络环境通过 USB 离线安装推理服务
- 多卡环境运行大上下文或多并发请求

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **A fast LLM server for Intel Arc Pro B70, B65 and B60 cards, written from scratch.**
> L5: Hand-written Level Zero kernels for every model it runs, no PyTorch or vLLM underneath, and an OpenAI-compatible
> L235: That serves an OpenAI-compatible API on port 8000, and Anthropic's Messages API for

## 星数曲线

```mermaid
xychart-beta
    title "urakozz/intel-arc-inference-server 星数(近 23 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 18 --> 74
    line [22, 23, 24, 26, 31, 33, 34, 38, 44, 46, 49, 51, 53, 55, 57, 59, 62, 64, 65, 67, 68, 70, 70]
```

2026-11-26 22 → 2026-12-25 70（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `83c2e4a77b6d` · [字段定义](../../DATASET.md)*
