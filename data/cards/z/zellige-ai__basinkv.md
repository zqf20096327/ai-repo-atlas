# zellige-ai/basinkv

⭐ 194 · Python · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/zellige-ai/basinkv) · [官网](https://zellige.ai) · 组织维护

**为三大推理引擎提供有界 VRAM 的稀疏 KV 缓存卸载服务**

面向 llama.cpp、SGLang 与 vLLM V1 的稀疏 KV 缓存卸载组件：将完整 KV 历史保存在锁定主机内存或 NVMe，每个注意力头在 GPU 上仅保留固定工作集（默认 2048 tokens），在 GPU 上对被驱逐块评分并通过 PCIe 预取。驻留 GPU 缓冲为静态形状，引擎原有注意力内核与 CUDA 图无需修改即可运行；无需重训练或新权重。Linux+CUDA 为主要验证目标，Apple Silicon Metal 已验证，Windows 为实验性，ROCm 编译通过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- KV 历史卸载到主机 RAM/NVMe，GPU 工作集固定（默认 W=2048 tokens）
- 静态形状驻留缓冲，兼容引擎原生注意力内核与 CUDA 图
- 提供 int8 与 wht_int4 两档主机 KV 量化方案
- 支持 llama.cpp、SGLang、vLLM V1 三种接入方式（补丁/安装器/插件）

## 适用场景

- 在 24GB-80GB GPU 上运行 64K-256K+ 长上下文推理
- 高并发多用户推理服务的 KV 内存优化
- 为 vLLM 服务添加 RAM/NVMe 前缀缓存

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Sparse KV offloading to host RAM and NVMe for `llama.cpp`, SGLang, and vLLM V1. No retraining, no new weights, and
> L5: Long-context serving hits a memory wall because the KV cache grows linearly with context. BasinKV caps each full-att
> L20: ## Which engine should I use?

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `5fa07abeb4f7` · [字段定义](../../DATASET.md)*
