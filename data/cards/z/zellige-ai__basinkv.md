# zellige-ai/basinkv

⭐ 210 · Python · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/zellige-ai/basinkv) · [官网](https://zellige.ai) · 组织维护

**为 llama.cpp/SGLang/vLLM 提供有界显存的稀疏 KV 缓存卸载**

BasinKV 是 Zellige 的开源实现，扩展 OasisKV 前瞻预取架构：将长上下文 KV 缓存卸载到主机内存或 NVMe，GPU 上仅保留固定形状的常驻缓冲（默认 2048 token 工作集），在 GPU 上对被逐出的块打分并通过 PCIe 预取，无需重训练或新权重，引擎原生注意力内核与 CUDA 图不改即用。面向在有限显存下运行长上下文推理的开发者，通过接线补丁、安装器或插件三种方式接入三个推理引擎，Python 包与 CLI 保留 oasiskv 命名空间。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- KV 缓存稀疏卸载到 pinned 主机内存与 NVMe，GPU 工作集封顶（默认 2048 token）
- 三种引擎接入方式：llama.cpp 接线补丁、SGLang apply_wiring.py 安装器、vLLM V1 树外 KVConnector 插件
- 两级量化：Quest int8（alpha 0.25）与 Sphere WHT-int4（beta 0.10）主机 KV
- 支持 CUDA、ROCm/HIP、Apple Silicon Metal 后端，无需重训练

## 适用场景

- 在 24GB 显卡上运行 256K 长上下文推理
- 多用户并发场景下降低长上下文服务的显存占用
- 在未修改的 vllm serve 上启用 RAM/NVMe 前缀缓存

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: **Sparse KV offloading to host RAM and NVMe for `llama.cpp`, SGLang, and vLLM V1. No retraining, no new weights, and
> L5: Long-context serving hits a memory wall because the KV cache grows linearly with context. BasinKV caps each full-att
> L24: |**Local long context (64K to 256K+)** on 24 GB to 80 GB GPUs (`-np 1..256`)|`llama.cpp`|Pinned wiring patch (`15dd

## 星数曲线

```mermaid
xychart-beta
    title "zellige-ai/basinkv 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 164 --> 214
    line [168, 194, 204, 210]
```

2026-12-04 168 → 2026-12-07 210（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `00b02779ef51` · [字段定义](../../DATASET.md)*
