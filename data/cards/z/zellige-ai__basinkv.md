# zellige-ai/basinkv

⭐ 194 · Python · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/zellige-ai/basinkv) · [官网](https://zellige.ai) · 组织维护

**为 llama.cpp/SGLang/vLLM 提供有界显存的稀疏 KV cache 卸载服务**

Zellige 开源的 KV cache 卸载引擎（OasisKV 架构的实现与扩展，v0.1 保留 oasiskv 命名空间）：将完整 KV 历史保存在 pinned 主存或 NVMe，GPU 上固定 W=2,048 token 工作集，在 GPU 上对逐出块打分并通过 PCIe 预取，驻留缓冲为静态形状，引擎的 FlashAttention/FlashInfer 内核与 CUDA 图无需修改即可运行。以 Python 包形式分发（pip install basinkv），通过补丁/插件分别接入三个推理引擎；MLA 架构（DeepSeek-V3/R1、GLM-5、Kimi K2）在初始化时被拒绝。README 的基准数字均来自其自测记录。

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

- KV 历史卸载到主机内存或 NVMe，GPU 工作集固定（默认 W=2,048 token/头）
- 以补丁或 KVConnectorBase_V1 插件方式接入 llama.cpp、SGLang、vLLM V1
- 提供 Quest int8 与 SphereIndex wht_int4 两级压缩档位
- 静态形状驻留缓冲，CUDA 图与原版注意力内核不改动

## 适用场景

- 在 24GB–80GB GPU 上本地跑 64K 到 256K+ 长上下文推理
- 高并发多用户场景下的长上下文 serving
- 未修改的 vllm serve 上启用 RAM/NVMe 前缀缓存

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Sparse KV offloading to host RAM and NVMe for `llama.cpp`, SGLang, and vLLM V1. No retraining, no new weights, and
> L23: |**Local long context (64K to 256K+)** on 24 GB to 80 GB GPUs (`-np 1..256`)|`llama.cpp`|Pinned wiring patch (`ca12
> L25: |**RAM/NVMe prefix caching** on unmodified `vllm serve`|vLLM V1|Out-of-tree `KVConnectorBase_V1` plugin (Mode 1)|`"

## 星数曲线

```mermaid
xychart-beta
    title "zellige-ai/basinkv 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-05"]
    y-axis "stars" 166 --> 196
    line [168, 194]
```

2026-12-04 168 → 2026-12-05 194（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `2afc2c9b7da6` · [字段定义](../../DATASET.md)*
