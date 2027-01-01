# zellige-ai/basinkv

⭐ 249 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/zellige-ai/basinkv) · [官网](https://zellige.ai) · 组织维护

**给 llama.cpp/SGLang/vLLM 提供有限显存下的稀疏 KV cache 卸载服务**

面向长上下文推理服务的 KV cache 卸载组件：将每个注意力头的 GPU 常驻工作集固定在 2048 tokens，完整 KV 历史放入 pinned 主机内存或 NVMe，在 GPU 上对被逐出的块评分并通过 PCIe 预取，常驻 GPU 缓冲为静态形状，使引擎自带的注意力内核与 CUDA 图无需修改即可运行。以补丁接入 llama.cpp、安装脚本接入 SGLang、插件方式接入 vLLM V1，提供 int8/wht_int4 量化档位与各引擎集成文档、基准记录。支持 CUDA、Metal、ROCm 后端，Vulkan/SYCL/CPU 不支持。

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

- KV 历史卸载到主机 RAM/NVMe，GPU 常驻工作集固定（默认 2048 tokens）
- 三种引擎接入方式：llama.cpp 补丁、SGLang 安装脚本、vLLM V1 零分叉插件
- int8 与 wht_int4 量化档位，支持 CUDA/Metal/ROCm 后端
- 保留 OasisKV 命名空间（--oasiskv 等 CLI 标志与配置键）

## 适用场景

- 在 24 GB 显存上跑 64K-256K 长上下文的本地推理
- SGLang 多用户高并发场景下缓存 KV 前缀
- 不修改 vllm serve 的前提下启用 RAM/NVMe 前缀缓存

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: **Sparse KV offloading to host RAM and NVMe for `llama.cpp`, SGLang, and vLLM V1. No retraining, no new weights, and
> L5: Long-context serving hits a memory wall because the KV cache grows linearly with context. BasinKV caps each full-att
> L20: ## Which engine should I use?

## 星数曲线

```mermaid
xychart-beta
    title "zellige-ai/basinkv 星数(近 21 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 160 --> 257
    line [168, 194, 204, 210, 218, 221, 225, 229, 230, 231, 233, 236, 239, 241, 242, 244, 245, 246, 248, 249, 249]
```

2026-12-04 168 → 2027-01-01 249（+81）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `c932bda91b3d` · [字段定义](../../DATASET.md)*
