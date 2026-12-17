# joyzhang14-14/STBLarge

⭐ 115 · Cuda · AGPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/joyzhang14-14/STBLarge) · 个人维护 · 中文 README

**面向 DGX Spark 的 SSD 流式本地大模型推理引擎**

针对 NVIDIA DGX Spark 单机环境的推理引擎，通过 SSD 流式读取消除磁盘等待：将模型权重重新打包（非量化）以减少 SSD 读取量并让更多专家驻留内存。支持三个大参数量模型（最大 510 GB 下载），提供 `stblarge run` 命令行聊天/单提示推理与 `stblarge serve` HTTP API 服务（兼容 /v1/chat/completions 等端点，支持流式与工具调用）。限制：仅贪心解码、单请求串行、仅支持三款模型且仅在 DGX Spark 上开发测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SSD 流式推理：权重重打包非量化，解码结果与原始权重完全一致
- 提供 run（交互聊天）与 serve（OpenAI 风格 HTTP API，支持流式与 tools）两种使用方式
- 专家缓存与前缀缓存机制（--cache-max-gib、--max-prefixes 等参数）
- 目前仅支持三款模型、仅贪心解码、单请求串行

## 适用场景

- 在 DGX Spark 上本地运行 300-500 GB 级大模型
- 通过 HTTP API 在本地提供 OpenAI 兼容的补全服务
- 单用户交互式对话与推理模式测试

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  SSD-streaming inference engine that eliminates waiting on the disk and pushes the machine to its limit.
> L13: It needs an NVIDIA DGX Spark (CUDA 13) and Python 3.12 or later.
> L57: `stblarge serve MODEL` serves an HTTP API (`/v1/chat/completions`, `/v1/completions`, `/v1/messages`), with streami

## 星数曲线

```mermaid
xychart-beta
    title "joyzhang14-14/STBLarge 星数(近 8 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 0 --> 125
    line [6, 27, 29, 42, 47, 62, 90, 115]
```

2026-12-09 6 → 2026-12-17 115（+109）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `8b88437aedaf` · [字段定义](../../DATASET.md)*
