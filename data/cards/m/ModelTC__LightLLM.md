# ModelTC/LightLLM

⭐ 4,398 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/ModelTC/LightLLM) · 组织维护 · 中文 README

**面向开发者的 Python LLM 推理与 serving 框架**

基于纯 Python 与 Triton 内核的 LLM 推理与 serving 框架，支持 DeepSeek、Qwen、Llama、Whisper 等主流开源模型及多模态、奖励模型。核心机制包括 TokenAttention 细粒度 KV 缓存管理、Prefill-Decode 分离部署、FP8/NVFP4 量化与投机解码。对外提供 OpenAI 兼容端点与实验性 Anthropic Messages API，支持函数调用与推理解析器。硬件后端模块化，覆盖 NVIDIA CUDA、Ascend、MUSA 及自定义插件。推荐通过 Docker 部署，亦可用于生产部署与系统研究。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容端点（/v1/chat/completions）与实验性 Anthropic Messages API
- TokenAttention 多级 KV 缓存管理与跨 DP 前缀缓存传输
- Prefill-Decode 分离部署与 FP8/NVFP4 量化、投机解码（MTP/EAGLE）
- 模块化硬件后端：CUDA、Ascend、MUSA 及自定义插件

## 适用场景

- 为内部应用部署 OpenAI 兼容的 LLM API 服务
- 高并发 SLA 敏感场景下做多节点模型 serving
- 开展 LLM serving 系统的学术研究

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L20: LightLLM is a Python-based LLM inference and serving framework designed for **lightweight architecture**, **easy ex
> L28: - **OpenAI & Anthropic Compatible APIs**: Drop-in OpenAI-compatible endpoints (`/v1/chat/completions`, `/v1/complet

## 星数曲线

```mermaid
xychart-beta
    title "ModelTC/LightLLM 星数(近 19 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 4378 --> 4399
    line [4379, 4382, 4383, 4384, 4385, 4386, 4387, 4386, 4385, 4386, 4387, 4389, 4392, 4393, 4395, 4397, 4398, 4397, 4398]
```

2026-12-03 4,379 → 2027-01-01 4,398（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `941e3151b761` · [字段定义](../../DATASET.md)*
