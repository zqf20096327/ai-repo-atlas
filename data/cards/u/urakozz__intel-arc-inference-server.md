# urakozz/intel-arc-inference-server

⭐ 89 · C++ · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/urakozz/intel-arc-inference-server) · 个人维护

**为 Intel Arc Pro B70/B65/B60/D270 GPU 提供本地 LLM 推理服务**

从零编写的 Intel Arc 显卡 LLM 推理服务器：手写 Level Zero 内核，不依赖 PyTorch 或 vLLM，对外暴露 OpenAI 兼容 API 与 Anthropic Messages API，面向长时间编码 agent 会话。支持 MTP/DFlash 2 等 drafter 的推测解码、tensor 并行与副本模式、前缀缓存与视觉输入。模型不自动下载，需预先经 Hugging Face 缓存获取。需 Linux 及 xe 内核驱动，双卡需 P2P 与 GuC 固件更新。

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

- 手写 Level Zero 内核，不含 PyTorch 或 vLLM 依赖
- OpenAI 兼容 API 与 Anthropic Messages API（供 Claude Code 使用）
- 支持 MTP/DFlash 2/DSpine drafter 推测解码与多卡 tensor 并行
- 镜像带 cosign 签名、SBOM 与构建溯源

## 适用场景

- 在 Intel Arc Pro 显卡上本地部署 Qwen/Muse Glimmer 等模型的推理服务
- 为编码 agent（如 Claude Code、opencode）提供长会话本地后端
- 离线环境通过 U 盘迁移镜像与模型部署推理服务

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
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 26 --> 94
    line [31, 33, 34, 38, 44, 46, 49, 51, 53, 55, 57, 59, 62, 64, 65, 67, 68, 70, 72, 73, 75, 82, 85, 89]
```

2026-12-03 31 → 2027-01-01 89（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f5ccd2e776fc` · [字段定义](../../DATASET.md)*
