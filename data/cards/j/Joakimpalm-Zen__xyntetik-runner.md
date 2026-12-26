# Joakimpalm-Zen/xyntetik-runner

⭐ 35 · C · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/Joakimpalm-Zen/xyntetik-runner) · [官网](https://xyntetik.com) · 个人维护

**单二进制本地 GGUF 推理引擎：先验适配、可签名回放**

用纯 C 从零实现的单一程序，读取标准 GGUF 模型文件并在本机 CPU、NVIDIA GPU 与 Apple Silicon 上运行，提供 OpenAI/Anthropic 兼容 API 与各模型家族的工具调用格式。关键机制：下载前用文件头 16 MB 预测模型能否装下；一条命令量化并测量保真度、经 4-bit 文件训练 LoRA 适配器且字节可复现；运行可签名并由他人回放。无 Python 依赖，Apache 2.0 许可，提示词不出本机。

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

- --info fit 仅读取模型前几 MB 即判断能否装下当前机器并给出层分配
- 单二进制无 Python、无安装器，支持 Linux/macOS/Windows 与 CPU/CUDA/Metal
- runner derive 一条命令量化模型文件并写入保真度测量卡
- 运行结果可签名回放，工具调用在 token 耗尽时仍可解析

## 适用场景

- 本地部署 GGUF 模型并给编码 agent 提供 OpenAI/Anthropic 兼容端点
- 下载 20 GB 模型前先判断它能否装进我的显卡和内存
- 量化压缩模型文件并测量与原模型的偏差
- 在本机训练 LoRA 适配器且要求字节级可复现

## 场景标签

`推理引擎` `模型量化` `微调` · 领域:训练与推理

## 证据(README 行号)

> L22: Runner is one program, written from scratch in plain C, that runs AI models
> L25: speaks the OpenAI and Anthropic APIs, so your apps and coding agents connect
> L122: Chat Completions, Responses, Completions, Embeddings and Anthropic Messages,

## 星数曲线

```mermaid
xychart-beta
    title "Joakimpalm-Zen/xyntetik-runner 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-19", "2026-12-22", "2026-12-26"]
    y-axis "stars" 28 --> 36
    line [29, 30, 31, 32, 33, 34, 35, 35]
```

2026-11-27 29 → 2026-12-26 35（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `01d568694855` · [字段定义](../../DATASET.md)*
