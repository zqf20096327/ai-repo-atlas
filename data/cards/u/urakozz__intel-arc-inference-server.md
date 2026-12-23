# urakozz/intel-arc-inference-server

⭐ 68 · C++ · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/urakozz/intel-arc-inference-server) · 个人维护

**面向 Intel Arc Pro B70 显卡的 LLM 推理服务器**

从零编写的 LLM 推理服务器，针对 Intel Arc Pro B70（Battlemage）显卡，模型内核为手写 Level Zero 实现，不依赖 PyTorch 或 vLLM。对外提供 OpenAI 兼容 API 与 Anthropic Messages API，支持 MTP/DFlash 2 等草稿加速、int8 KV 缓存扩长上下文、多请求并发与视觉输入。仅支持带 xe 驱动的 Linux，经 Docker 镜像、离线 tar 包或源码构建分发；AGPL-3.0 许可并提供商业许可选项。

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

- 手写 Level Zero 内核，无 PyTorch/vLLM 底层
- OpenAI 兼容 API 及 Anthropic Messages API
- 支持 MTP/DFlash 2 草稿器与 int8 KV 缓存扩展上下文
- 镜像经 cosign 签名并附 SBOM 与构建来源

## 适用场景

- 在 Arc Pro B70 卡上本地运行 Qwen 系列 MoE 模型
- 为编码 agent 会话提供长上下文推理服务
- 在离线机器上通过 U 盘部署推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **A fast LLM server for Intel Arc Pro B70 cards, written from scratch.**
> L5: Hand-written Level Zero kernels for every model it runs, no PyTorch or vLLM underneath, and an OpenAI-compatible
> L208: That serves an OpenAI-compatible API on port 8000, and Anthropic's Messages API for Claude Code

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `88d123566f95` · [字段定义](../../DATASET.md)*
