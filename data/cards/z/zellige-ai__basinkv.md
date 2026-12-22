# zellige-ai/basinkv

⭐ 244 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/zellige-ai/basinkv) · [官网](https://zellige.ai) · 组织维护

**面向 llama.cpp/SGLang/vLLM 的有界显存稀疏 KV cache 卸载服务**

将长上下文 KV cache 稀疏卸载到主机内存或 NVMe，把每个注意力头的 GPU 常驻工作集限制在默认 2,048 token，通过 GPU 评分被逐出块并经 PCIe 预取，保持静态缓冲形状以复用引擎原有注意力内核与 CUDA 图。无需重训练或新权重。以补丁或插件方式接入三个推理引擎，提供 pip 包与 CLI，按平台/后端给出支持矩阵与基准数据，命名空间沿用 oasiskv。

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

- KV 历史卸载到 pinned 主机内存或 NVMe，GPU 工作集上限默认 2,048 token
- 支持 int8 主机 KV（Quest 索引）与 wht_int4（SphereIndex）两种量化档位
- 以 wiring 补丁接入 llama.cpp/SGLang，以 KVConnector 插件接入 vLLM V1，无需修改模型权重
- 支持 CUDA、Metal 与 ROCm/HIP 后端，提供基准记录文档

## 适用场景

- 在 24 GB 显卡上运行 256K 长上下文模型推理
- 多用户高并发场景下为 SGLang 部署扩展 KV 容量
- 在未修改的 vllm serve 上启用 RAM/NVMe 前缀缓存

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Sparse KV offloading to host RAM and NVMe for `llama.cpp`, SGLang, and vLLM V1. No retraining, no new weights, and
> L5: Long-context serving hits a memory wall because the KV cache grows linearly with context. BasinKV caps each full-att
> L24: |**Local long context (64K to 256K+)** on 24 GB to 80 GB GPUs (`-np 1..256`)|`llama.cpp`|Pinned wiring patch (`15dd

## 星数曲线

```mermaid
xychart-beta
    title "zellige-ai/basinkv 星数(近 16 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 161 --> 251
    line [168, 194, 204, 210, 218, 221, 225, 229, 230, 231, 233, 236, 239, 241, 242, 244]
```

2026-12-04 168 → 2026-12-22 244（+76）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `c20c04295344` · [字段定义](../../DATASET.md)*
