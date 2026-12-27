# Joakimpalm-Zen/xyntetik-runner

⭐ 34 · C · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/Joakimpalm-Zen/xyntetik-runner) · [官网](https://xyntetik.com) · 个人维护

**单二进制 C 语言本地 GGUF 推理引擎，提供可验证的推理、量化与 LoRA 训练**

一个用纯 C 从零实现的自包含单二进制推理引擎：加载标准 GGUF 模型文件，直接提供 OpenAI 与 Anthropic 兼容的 HTTP API，无需 Python 运行时、CUDA toolkit 或后台守护进程。特色机制包括下载前读取 GGUF 头 16 MB 预测 GPU/CPU 放置（--info fit）、截断工具调用自动按 schema 补全 JSON、密码学签名可回放的运行回执，以及通过所部署的量化权重直接做 derive 评分与 4-bit LoRA 训练。通过 GitHub releases 二进制或 Homebrew 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制零 Python 依赖：推理、量化、视觉、LoRA 训练与回执签名同一可执行文件
- --info fit 下载前读取 GGUF 头 16 MB 预测 GPU/CPU 放置与剩余内存
- OpenAI 与 Anthropic 兼容 API，截断工具调用自动补全为合法 JSON
- 运行可密码学记录并按字节回放（signed receipts）

## 适用场景

- 在没有 Python 环境的机器上本地部署 GGUF 模型并提供 API 服务
- 为编码 agent 接入支持工具调用的本地推理后端
- 下载大模型前先判断显存/内存是否够放
- 量化权重并训练 LoRA 适配器

## 场景标签

`推理引擎` `模型量化` `微调` · 领域:训练与推理

## 证据(README 行号)

> L25: Runner is one self-contained program, written from scratch in plain C, for
> L27: standard GGUF model files, speaks the OpenAI and Anthropic HTTP APIs out of
> L122: server speaks OpenAI Chat Completions, Responses, Completions, Embeddings and

## 星数曲线

```mermaid
xychart-beta
    title "Joakimpalm-Zen/xyntetik-runner 星数(近 8 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-19", "2026-12-22", "2026-12-27"]
    y-axis "stars" 28 --> 36
    line [29, 30, 31, 32, 33, 34, 35, 35]
```

2026-11-28 29 → 2026-12-27 35（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f0268013d30b` · [字段定义](../../DATASET.md)*
