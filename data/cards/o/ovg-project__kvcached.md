# ovg-project/kvcached

⭐ 2,064 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/ovg-project/kvcached) · 组织维护

**面向 LLM 推理引擎的共享 GPU 弹性 KV cache 库**

为 LLM 推理/训练提供 KV cache 管理库，将操作系统的虚拟内存抽象引入 GPU：先预留虚拟地址、按需映射物理显存，实现 KV cache 的弹性分配与回收。以插件形式集成到 SGLang 与 vLLM 环境，提供 kvcached CLI 与生产控制 API 做内存限额，附带前端路由、空闲休眠、自动前缀缓存与流水线并行支持。支持 NVIDIA 与 AMD/ROCm GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GPU 虚拟内存抽象：逻辑 KV 与物理显存解耦，按需分配回收
- 以插件方式集成 SGLang 与 vLLM，无需改动引擎
- kvcached CLI 与带版本的生产控制 API 做内存限额
- 支持自动前缀缓存（APC/RadixCache）与 AMD ROCm

## 适用场景

- 在单张 GPU 上弹性并行部署多个 LLM 而不硬分区显存
- 模型按需启停的 serverless LLM 部署
- 推理与训练/微调等 GPU 负载共存
- 检索/推理/摘要等多模型流水线在有限显存上运行

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L18: kvcached (KV cache daemon) is a KV cache library for LLM serving/training on **shared GPUs**. By bringing OS-style 
> L29: - **Support mainstream serving engines**: integrate with SGLang and vLLM.
> L98: kvcached can be installed as a plugin with existing SGLang or vLLM environment.

## 星数曲线

```mermaid
xychart-beta
    title "ovg-project/kvcached 星数(近 18 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 2035 --> 2066
    line [2037, 2040, 2041, 2045, 2049, 2050, 2051, 2052, 2054, 2055, 2056, 2058, 2060, 2059, 2061, 2062, 2064, 2064]
```

2026-11-12 2,037 → 2026-12-11 2,064（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `3fb15f3e9b96` · [字段定义](../../DATASET.md)*
