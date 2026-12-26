# Joakimpalm-Zen/xyntetik-runner

⭐ 35 · C · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/Joakimpalm-Zen/xyntetik-runner) · [官网](https://xyntetik.com) · 个人维护

**单二进制 C 语言本地 GGUF 推理引擎：本地运行、量化与训练 LoRA**

Xyntetik Runner 是一个用纯 C 编写的单文件本地推理引擎，加载标准 GGUF 模型文件，在 CPU、NVIDIA GPU 与 Apple Silicon 上运行，支持 Linux/macOS/Windows。除推理外还提供下载前显存适配预测（--info fit）、量化派生（runner derive）、4-bit GGUF 上的 LoRA 训练、视觉多模态、截断工具调用自动补全 JSON，以及可加密签名并重放的运行回执。以 Apache 2.0 发布，无需 Python 运行时、CUDA toolkit 或后台守护进程。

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

- 单二进制纯 C 实现，无 Python 运行时、无 CUDA toolkit、无后台守护进程
- 下载前读取 GGUF 头部 16 MB 预测 GPU/CPU 层放置与剩余内存
- 同一可执行文件支持量化派生、4-bit LoRA 训练与视觉多模态
- 工具调用在 max_tokens 截断后仍可解析为合法 JSON，运行可签名记录并重放

## 适用场景

- 在自有硬件上以 OpenAI/Anthropic 兼容接口本地运行 GGUF 模型
- 下载大模型前预测其能否放进本机显存与内存
- 为编码 agent 提供不被截断破坏的工具调用后端
- 对自己部署的量化文件做评分与 LoRA 微调

## 场景标签

`推理引擎` `模型量化` `微调` · 领域:训练与推理

## 证据(README 行号)

> L25: Runner is one self-contained program, written from scratch in plain C, for
> L27: standard GGUF model files, speaks the OpenAI and Anthropic HTTP APIs out of
> L118: **4. Connect your coding agent or app.** The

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `c72beaf0efed` · [字段定义](../../DATASET.md)*
