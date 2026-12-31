# Joakimpalm-Zen/xyntetik-runner

⭐ 34 · C · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/Joakimpalm-Zen/xyntetik-runner) · [官网](https://xyntetik.com) · 个人维护

**单二进制 C 语言本地 GGUF 推理引擎，提供可验证运行凭证**

用纯 C 从零编写的自包含本地推理引擎：加载标准 GGUF 模型文件，通过 OpenAI 与 Anthropic HTTP API 提供服务，覆盖 CPU、NVIDIA GPU 与 Apple Silicon。提供下载前的显存/内存放置预测（--info fit）、1M token 上下文、纯 C 多模态视觉、量化文件评分（runner derive）、4-bit LoRA 训练、截断工具调用自动闭合 JSON，以及密码学签名的可重放运行凭证。无需 Python、CUDA toolkit 或后台守护进程，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制覆盖推理、量化、视觉与 LoRA 训练，无 Python 运行时
- 读取 GGUF 前 16 MB 预测 GPU/CPU 放置与剩余内存
- 截断工具调用自动按 schema 闭合，运行可签名记录并重放
- 兼容 OpenAI 与 Anthropic HTTP API，1M token 上下文

## 适用场景

- 本地为编码 agent 提供带工具调用的模型推理服务
- 下载大模型前先判断本机显存是否放得下
- 量化和训练自己部署的 GGUF 文件并核对保真度
- 需要可审计、可重放运行记录的推理场景

## 场景标签

`多模态` `微调` `推理引擎` `模型量化` · 领域:感知与多模态

## 证据(README 行号)

> L25: Runner is one self-contained program, written from scratch in plain C, for
> L27: standard GGUF model files, speaks the OpenAI and Anthropic HTTP APIs out of
> L159: 4. **One zero-Python binary from quantization to vision to receipts.** The same

## 星数曲线

```mermaid
xychart-beta
    title "Joakimpalm-Zen/xyntetik-runner 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-19", "2026-12-22", "2026-12-28", "2026-12-31"]
    y-axis "stars" 29 --> 36
    line [30, 31, 32, 33, 34, 35, 34, 34]
```

2026-12-02 30 → 2026-12-31 34（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `01208ff44713` · [字段定义](../../DATASET.md)*
