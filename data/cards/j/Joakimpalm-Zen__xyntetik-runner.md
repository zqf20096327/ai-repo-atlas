# Joakimpalm-Zen/xyntetik-runner

⭐ 34 · C · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Joakimpalm-Zen/xyntetik-runner) · [官网](https://xyntetik.com) · 个人维护

**单二进制本地 GGUF 推理引擎：提供者/研究者可验证地运行与训练**

用纯 C 编写的自包含本地推理程序，加载标准 GGUF 模型文件，内置 OpenAI 与 Anthropic 兼容 HTTP API，无需 Python 运行时、CUDA toolkit 或后台守护进程。功能覆盖量化、纯 C 多模态视觉、通过 4-bit GGUF 训练确定性 LoRA、下载前用文件头预测 GPU/CPU 层分配的 --info fit 检查，以及可加密记录并回放的运行收据。面向在自有硬件上运行、评分与微调模型并需要可验证结果的开发者与研究者。Apache 2.0 许可。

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

- 下载前读取 GGUF 头部 16 MB 预测 GPU/CPU 层分配与剩余内存
- 单二进制提供 OpenAI/Anthropic 兼容 API，无需 Python 与 CUDA toolkit
- runner train 直接通过 4-bit GGUF 训练确定性 LoRA，runner derive 量化并对照 float32 评分
- 工具调用截断仍解析为合法 JSON，运行可加密记录并回放

## 适用场景

- 在自有 GPU 或 Apple Silicon 上本地运行 GGUF 模型并接入 coding agent
- 下载大模型前先判断能否装进本机显存/内存
- 对已部署的量化文件直接训练 LoRA 适配器
- 为模型运行生成可验证的签名运行记录

## 场景标签

`推理引擎` `微调` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L25: Runner is one self-contained program, written from scratch in plain C, for
> L27: standard GGUF model files, speaks the OpenAI and Anthropic HTTP APIs out of
> L121: **4. Connect your coding agent or app.** The

## 星数曲线

```mermaid
xychart-beta
    title "Joakimpalm-Zen/xyntetik-runner 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-19", "2026-12-22", "2026-12-28", "2027-01-02"]
    y-axis "stars" 31 --> 36
    line [32, 33, 34, 35, 34, 34]
```

2026-12-04 32 → 2027-01-02 34（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `40b4df96fa4a` · [字段定义](../../DATASET.md)*
