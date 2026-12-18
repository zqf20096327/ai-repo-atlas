# joyzhang14-14/STBLarge

⭐ 147 · Cuda · AGPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/joyzhang14-14/STBLarge) · 个人维护 · 中文 README

**小内存机器上高速运行大模型的 SSD 流式推理引擎**

面向 NVIDIA DGX Spark 的本地推理引擎，通过 SSD 流式与 I/O 调度在不量化官方权重的前提下运行数百 GB 的大模型，输出与官方实现逐位对齐。提供 stblarge run（下载、转换、终端聊天）、list、doctor 与 serve 等子命令；serve 暴露 /v1/chat/completions 等 OpenAI 风格 HTTP 端点，支持流式、工具调用与 --parallel 多槽位。当前仅支持 CUDA 13 的 DGX Spark，Python 3.12+，从源码安装。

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

- SSD 流式推理，131 GB 内存运行 510 GB 级模型，解码均值 28.1 tokens/s（双机）
- 不量化优先：保留权重原始比特，输出与官方实现逐位对比
- stblarge serve 提供 /v1/chat/completions 等端点，支持流式、工具与并行槽位
- run/convert/list/doctor 全流程命令与断点续传下载

## 适用场景

- 在 DGX Spark 上以全精度运行 DeepSeek、Qwen、GLM 等大模型
- 本地起一个 OpenAI 兼容的 HTTP 推理服务
- 终端内直接与本地大模型对话或管道式单轮问答

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  SSD-streaming inference engine that eliminates waiting on the disk and pushes the machine to its limit.
> L60: It needs an NVIDIA DGX Spark (CUDA 13) and Python 3.12 or later.
> L165: `stblarge serve MODEL` serves an HTTP API (`/v1/chat/completions`, `/v1/completions`, `/v1/responses`, `/v1/messag

## 星数曲线

```mermaid
xychart-beta
    title "joyzhang14-14/STBLarge 星数(近 9 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 0 --> 161
    line [6, 27, 29, 42, 47, 62, 90, 115, 147]
```

2026-12-09 6 → 2026-12-18 147（+141）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `51eefd0c55c3` · [字段定义](../../DATASET.md)*
